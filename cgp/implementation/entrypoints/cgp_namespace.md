# Namespaces: implementation

`cgp_namespace!`, `#[prefix]`, and `#[default_impl]` write the same kind of impl: one entry of a
namespace, for its key. This document covers all three. The references on
[`cgp_namespace!`](../../reference/macros/cgp_namespace.md),
[`#[prefix]`](../../reference/attributes/prefix.md), and
[`#[default_impl]`](../../reference/attributes/default_impl.md) have the syntax, the expansion,
and the rules of use.

## One impl for each entry

Every entry is an `impl Namespace<Table> for Key` with one associated type, `Delegate`. The macros
differ in what they put into it:

| Written by | Key | `Delegate` | Table parameter |
| --- | --- | --- | --- |
| an entry of `cgp_namespace!` | as in a wiring table, where a path ends in `__Wildcard__` | the provider, or a `RedirectLookup` | `__Table__` |
| `: Parent` in the header | `__Key__`, bounded by the parent | the parent's answer | `__Table__` |
| `#[prefix]` | the component's marker | a `RedirectLookup` to the path with the marker behind it | `__Components__` |
| `#[default_impl]` | the type, or a path that ends in `Nil` | the provider | `__Components__` |

**The table is a parameter of every impl.** So one entry serves each context that joins, and a
redirect continues in the table of that context, also when a parent namespace has the entry.

[How a path ends](../asts/path.md#the-end-of-a-path) decides which longer paths a key covers.

## `cgp_namespace!`

The macro parses its input into a `NamespaceTable`, in `cgp-macro-core/src/types/namespace/`, and
evaluates it into the items. The entries are the `DelegateEntries` of
[`delegate_components!`](delegate_components.md). Both macros lower them to the same
`EvaluatedDelegateEntry`, and only the last step differs: `build_namespace_impl` writes the one
impl above in place of the two of a wiring table. It adds [the guard of a `type`
statement](delegate_components.md#one-flat-entry) to that impl.

These points follow from the shared body, or differ from it:

- **A nested table is lifted out in both macros.** `NamespaceTable::eval` repeats the loop of
  `DelegateTable::eval`. Without it, an entry with `UseDelegate<new Inner { .. }>` would name a
  struct that nothing declares.
- **Attributes parse, and are then refused.** The key parsers accept them for
  `delegate_and_check_components!`, so the entry point calls `validate_attributes`, which also
  looks into loops.
- **The table can be missing.** The parser takes an input that ends after the header as an empty
  table. The braces of `delegate_components!` are always required.

**Inheritance is a loop over the parent.** `InheritNamespaceStatement` builds the same
`EvaluatedForEntry` as a `for` loop and a `namespace` statement, with `__Key__` as the key and one
more bound, which the next section explains.

**A namespace that inherits itself is refused by name.** `reject_self_inheritance` compares the
parent with the name in the header, bare or behind `self::`. The arguments do not count, because
every instance has the same parent: `<T> new A<T>: A<u32>` would ask `A<u32>` again. Any other
path may lead to another item, so `crate::A` is left to the compiler, which reports an
unconstrained `__Value__` (`E0207`).

No test has a `namespace` statement in the body of a namespace. A `for` loop there is covered by
the fixtures of `cargo-cgp` alone.

## The marker struct

`new Ns` declares the struct `__NsComponents`, which holds no table. Its one use is the first
bound of the inheritance impl, `__Key__: Parent<__NsComponents>`. **Without this bound, a
namespace that inherits could have no entry of its own.**

An entry and the inheritance impl can stand side by side only when the compiler knows that the
parent does not answer the entry's key. The second bound, `__Key__: Parent<__Table__, ..>`, cannot
show this. It is open in the table, and another crate may implement the parent for the key with a
table of that crate, as Rust's orphan rule allows. So each entry would conflict with the
inheritance impl (`E0119`).

The marker struct belongs to the crate of the inheriting namespace, and so does the entry. For the
entry's key, no later crate can implement the parent with this struct as the table, since neither
type is its own. An impl for every table would have to be in a crate that the compiler already
sees. When it finds none for the key, the entry is accepted:

```rust
// accepted beside the entry, only because of the first bound
impl<__Table__, __Key__, __Value__> Child<__Table__> for __Key__
where
    __Key__: DefaultNamespace<__ChildComponents>,
    __Key__: DefaultNamespace<__Table__, Delegate = __Value__>,
{ .. }

impl<__Table__, __Wildcard__> Child<__Table__> for PathCons<Symbol!("app"), __Wildcard__> { .. }
```

The reason holds for both trait solvers. On stable Rust, the bound also makes a
[cycle of parents](../../errors/wiring/namespace-inheritance-cycle.md) fail at the definitions.
The newer solver accepts the definitions, so do not take the cycle as the reason for the bound.

## `#[prefix]`

`PrefixAttribute::to_namespace_impl` runs in the pipeline of
[`#[cgp_component]`](cgp_component.md), which knows the marker. It adds the marker to the path,
and the marker's own parameters to the impl.

**A path that already ends in the marker is refused,** by `check_last_segment`. The route would
hold the marker twice. For a component with type parameters, no entry at the author's path would
then match. Without them, the entry matches the longer route by chance. The check compares names,
since a macro cannot resolve a path. It therefore reads only a segment that is a plain name, and
leaves `other::GreeterComponent` alone. `@app.Self` gives the same doubled route, and is accepted.

## `#[default_impl]`

`DefaultImplAttribute::to_item_impl` runs in the pipeline of
[`#[cgp_impl]`](cgp_impl.md#pipeline), and takes the parameters of the provider's impl over.

**It drops the `where` clause.** By then, the companion attributes have added their bounds there,
such as `Self: HasErrorType` for `#[use_type]`. In the provider's impl, `Self` is the context. In
the registration it is the key, so the bound would ask whether a path has an error type. The
registration would never hold, and every context that joins would lack the entry.
[`default_impl_use_type.rs`](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/namespaces/default_impl_use_type.rs)
has the case.

**It copies every parameter,** with the bounds beside it. A parameter that the key does not name
is an error of the compiler. The
[limitations of the reference](../../reference/attributes/default_impl.md#known-limitations)
follow from this, and from the order in `#[cgp_impl]`: a named context is still a parameter of the
block when the registration is built, and `Self` as the provider is not looked at.

## Error spans

Each impl consists of generated tokens, whose place is the whole macro call.
[`override_item_span`](delegate_components.md#error-spans) moves the first and the last token of
the impl to one place, and the compiler reports a conflict (`E0119`) there. The tokens between
keep their own places, so the error on an unconstrained parameter still stands at the parameter:

| Impl | Place |
| --- | --- |
| an entry | its key. For a path, the segments that the author wrote |
| the inheritance | the name of the parent |
| `#[prefix]` | the path. Two prefixes for one namespace then have a caret each |
| `#[default_impl]` | the key |

On stable Rust, the last segment stands for a path, since
[joining spans](../asts/path.md#segments) needs a nightly.

The error on a namespace that inherits itself stands on the path of the parent without its
arguments. The parser rebuilds the brackets around them with the macro's span, so an error on all
of it would mark the whole call.

## Errors left to the compiler

The macros see one invocation, and these mistakes need more. The classes of the error catalog have
the messages:

| Mistake | Class |
| --- | --- |
| one key twice in a namespace | [conflicting wiring](../../errors/wiring/conflicting-wiring.md) |
| an entry for a key that the namespace or its parent answers | [namespace override conflict](../../errors/wiring/namespace-override-conflict.md) |
| two namespaces joined, or a loop with a bare key beside one | [overlapping namespace forwarding](../../errors/wiring/namespace-forwarding-conflict.md) |
| an entry in another crate's namespace for a key that is not local | [orphan rule](../../errors/wiring/orphan-rule.md) |
| a route without a provider at its end | [unregistered namespace path](../../errors/checks/unregistered-namespace-path.md) |
| a parameter that the key does not name | [unconstrained generic](../../errors/wiring/unconstrained-generic.md) |
| namespaces that inherit from each other | [namespace inheritance cycle](../../errors/wiring/namespace-inheritance-cycle.md) |

The reference has the [known issues](../../reference/macros/cgp_namespace.md#known-issues) of the
macro, with the function where each fix starts.
