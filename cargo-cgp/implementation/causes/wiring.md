# Missing wiring

A context or a delegation table that lacks an entry is the cause, named by the component marker,
by the whole path of the key, or by the abstract type that the key binds. The fixtures cited here
are under [`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui).

## Leaves

[Provider problems](providers.md#leaves) gives the decision between these leaves and the others
behind an unmet `DelegateComponent`. A change is likely to break these corner cases:

- **The context's lookup is terminal even when an impl unifies.** A wired key would hold and never
  become a node, and the blanket a namespace join writes unifies with every key. The exception is a
  forwarding entry (`Key -> Bundle`). The context does carry that entry, so the walk descends into
  that table's lookup
  (`tests/ui/checks/check-trait-failure/missing-wiring/direct_delegation_missing_key.rs`).
- **A table is recognized in two ways.** [The lookup itself](providers.md#leaves) shows that a bound
  asks for the entry, which is the only sign of an *empty* table. A lookup that a provider trait
  makes for its component says nothing of the kind. There, an owner that wires some key and has no
  impl of the trait is an aggregate provider. Having wired keys is not enough on its own, as a
  `#[cgp_computer]` provider wires its promotions
  (`tests/ui/checks/check-trait-failure/handlers/cgp_computer_no_error_type_call.rs`).
- **A redirect path off the context is never "not a provider".** No provider trait has a path for
  its component, so the leaf is a missing dispatch entry.
- **A path recovered from a call with an inferred input ends in a placeholder.** On the context, the
  leaf drops that tail and names the path the programmer can wire. The shorter path claims that no
  entry exists for *any* value of the unknown. The leaf is therefore kept only when the solver finds
  that the lookup can hold for none
  (`tests/ui/hidden/unsatisfied-dependency/placeholder_error_route_leaf.rs`).

**A lookup in a namespace is a missing entry only where a table's own lookup leads to it.** A table
that joins a namespace, such as an aggregate provider, has no entry for the key, and one in the
table fixes the program
(`tests/ui/checks/unregistered-namespace-path/namespace_aggregate_missing_entry.rs`). The trait is a
namespace as [the recognizers](../typed-resolution/recognizers.md#namespaces) tell, and the key is a
path or a component's.

A provider can also bound a key by a namespace itself. The entry is then missing from the namespace,
and one in a table does not meet the bound, so the walk leaves it as an ordinary one:

- **How the two are told apart:** the requirement above the bound is a lookup only in the first
  case. On the context's own table, every such bound is the provider's, since the walk ends at that
  table's lookup, before the namespaces that it joins
  (`tests/ui/checks/unregistered-namespace-path/namespace_entry_required_by_provider.rs`,
  `tests/ui/checks/unregistered-namespace-path/namespace_lookup_in_another_table.rs`).
- **For an ordinary type:** a `for` loop makes such a bound for each key that it covers, as
  `Item: DefaultImpls1<ShowerComponent, Shows>` for `@ShowerComponent.Item`. The table's own lookup
  then stands directly above the bound, and the cause is the missing entry for the key of that
  lookup (`tests/ui/checks/unregistered-namespace-path/loop_type_unregistered.rs`). Below any other
  requirement, the bound is the provider's
  (`tests/ui/checks/unregistered-namespace-path/type_lookup_in_provider_bound.rs`).

**The key of an abstract type gives the type.** The leaf names the type with the arguments of its
key, as `Value<NameTag>`, and the trait with those that a path gives after the key, as
`HasLabelType<u64>` (`tests/ui/checks/check-trait-failure/types/abstract_type_unbound.rs`,
`tests/ui/checks/check-trait-failure/types/abstract_type_unbound_in_namespace.rs`). On a context,
it does so only where the wiring can write the [`type` statement](#helps). Otherwise it names the
key:

- **A key without a short name,** as each one of `cgp` 0.8.0, and the key of `HasType`.
- **A short name that the module of the wiring cannot import.**
- **A path that a type starts,** as `@MyApp.Error`, since the statement would take `MyApp` for its
  key.

In a provider's table the leaf proposes nothing, so it names the type for every key with a short
name (`tests/ui/checks/check-trait-failure/types/abstract_type_missing_in_bundle.rs`).

**The causes are named without the compiler.** `cargo-cgp-wiring` builds each cause of this
document. It asks its context for what it needs to know of the program, as [the compiler's
context](../architecture.md#the-compilers-context) describes. Its own questions are how a path is
spelled, which path a component registers, which key a bound looks up in a namespace or in a table,
and how the wiring of a table can write a short name.

## Leads

The leads read as follows:

| Leaf | Code | Reads as |
| --- | --- | --- |
| Missing wiring, by marker or path | `CGP-E113` | `` missing wiring for `BarProviderComponent` on `App` `` |
| Abstract type without an entry | `CGP-E113` | `` the abstract type `Error` of `HasErrorType` is not bound on `App` `` |
| Missing dispatch entry | `CGP-E114` | `` missing entry for `Tagged<Bytes>` in provider `SinkHandlers` `` |
| The same for an abstract type | `CGP-E114` | `` the abstract type `Scalar` of `HasScalarType` is not bound in provider `Types` `` |

A missing redirect reads the same whether it came from a namespace or from `open`. Its key is the
whole path rather than the flattened item name, and each `RedirectLookup` hop names its own table
(`tests/ui/checks/unregistered-namespace-path/multi_redirect_missing.rs`,
`tests/ui/checks/check-trait-failure/missing-wiring/open_aggregate_missing_entry.rs`).

**Several abstract types share one headline,** as
`` the abstract types `Scalar` and `Unit` are not bound on `TwoTypes` ``. Beside another component,
each type is stated by its key, as
`` missing wiring for `ErrorTypeProviderComponent` and `ErrorRaiserComponent` on `Loading` ``. That
sentence fits both kinds. Without it, the headline would only count the causes. The `root cause:`
lines still name the type (`tests/ui/checks/check-trait-failure/types/abstract_type_unbound.rs`).
The headline also states two abstract types of one name by their keys, which [print with their
private modules](../../issues/usability.md#types-in-a-message). No fixture shows that case.

## Helps

A key that the context does not wire gets a `help` that adds it, after any near miss, apart from
[the keys below](#keys-that-need-care). An entry that a provider's table lacks (`CGP-E114`) has
none, since its headline names the key and the table already:

| Case | `help` |
| --- | --- |
| Missing wiring (`CGP-E113`) | `` wire `ErrorRaiserComponent` to a provider in the wiring of `Loading` `` |
| An abstract type | `` import `cgp::core::error::error_type_provider::Error`, and write `type Error = ..;` in the wiring of `App`, before its entries `` |
| A near miss | `` a similar key exists in the wiring of `App`: `@app.GreeterComponent` `` |

**The `type` statement is one that the module of the wiring can write.** That module is the one of
the context's first entry in the crate, or else of its type
(`tests/ui/checks/check-trait-failure/types/abstract_type_unbound.rs`):

- **In scope:** the help has no import, and writes the name that the module has for the key, also
  a renamed one.
- **The name of another item there:** the import would clash, so the statement has the whole path,
  as `type crate::types::scalar_type_provider::Scalar = ..;`. This case follows each wrong import,
  such as `use std::fmt::Error;`.
- **The name of a type parameter of the table,** as in `<Scalar> App<Scalar>`: the bare name would
  mean the parameter, so the statement has the whole path here too. No fixture shows this.
- **A redirected key:** the statement has the path, as `type @app.types.Unit = ..;`.
- **Several types** share one help, with their imports in front. Two whose short names are equal
  cannot both be imported, so the help asks to import them under different names, and to write a
  statement for each type. No fixture shows this.

**The help says that the statement stands before the entries,** and so do those on `open` and on
the join below. The macro refuses a statement after an entry, and its parse error does not say why.

**Only the entries of the context's own instance count,** for a near miss and for the statements
below. An entry of `<T> Store<T>` is one of `Store<u8>`, and one of `Store<u16>` is not
(`tests/ui/checks/unregistered-namespace-path/near_miss_in_another_instance.rs`,
`tests/ui/checks/unregistered-namespace-path/near_miss_in_a_generic_table.rs`). The comparison runs
without the solver, so that it never leaves out an entry of the instance. It still counts one for
`Pair<T, T>` as one of `Pair<u8, u16>`
(`tests/ui/checks/unregistered-namespace-path/near_miss_in_a_table_of_one_argument.rs`).

A context may wire entries for a component that no lookup reaches. The missing-wiring leaf then
carries, for its `help`, the statement that the context's wiring lacks. The decision
`missing_route` reads the keys of the context's entries and what `DefaultNamespace` has for the
components. From these facts, `routing_hint` chooses the join
(`tests/ui/hidden/unsatisfied-dependency/log_paths_without_default_namespace.rs`) or the `open`
statement.

**An entry counts for `open` when its path starts with the component's key.** The tool compares the
two as types, because the compiler prints a key with its path after a glob import from another crate
(`tests/ui/checks/check-trait-failure/missing-wiring/entries_without_open_by_glob.rs`). An entry of
another component with the same name therefore does not count. The comparison also passes over two
kinds of entry that `open` would lead to:

- **An entry for every argument of the key,** as `@<Tag> KeyedComponent<Tag>.Text`.
- **An entry whose key has an argument with a lifetime,** since the compiler erases that lifetime in
  the lookup that failed.

`routing_hint` leaves out a statement that the facts show to conflict with the wiring:

- **Beside an entry for every key,** both are left out. The join of another namespace is such an
  entry, and a context can join only one
  (`tests/ui/checks/unregistered-namespace-path/namespace_not_inheriting_base.rs`). So is a
  bare-key `for` loop over `DefaultImpls1<Component>`
  (`tests/ui/hidden/unsatisfied-dependency/log_paths_beside_default_impls_loop.rs`).
- **Beside the key of a component that `DefaultNamespace` has an entry for,** the join is left out,
  since it would conflict with the context's own entry. The namespace has a redirect for a component
  that registers a path, and it can hold a default provider for another one. The context can wire
  the component by its key or open it
  (`tests/ui/checks/unregistered-namespace-path/path_entry_beside_registered_key.rs`,
  `tests/ui/checks/unregistered-namespace-path/path_entry_beside_opened_component.rs`,
  `tests/ui/checks/unregistered-namespace-path/path_entry_beside_default_provider.rs`).

The `help` on a missing statement stands alone. It replaces the one that proposes an entry or a
`type` statement for the key, because `open` and the join both redirect that key. Following both
`help`s would give an `E0119`. When two routes to the cause disagree on the statement, the `help` on
the key returns. The `help` has these forms:

- **The join:**
  `` add `namespace DefaultNamespace;` to the wiring of `App`, before its entries ``.
- **The `open` statement:**
  `` add `open ErrorRaiserComponent;` to the wiring of `App`, before its entries ``.

### Keys that need care

These keys take another `help`, or none:

- **A key holding a reference or a lifetime** gets no `help`, since the compiler erased the lifetime
  and the entry cannot be pasted as written
  (`tests/ui/checks/check-trait-failure/resolution/higher_ranked_descent.rs`).
- **An array or a slice as a whole key or a segment,** as `@Label.[u8; 2]`, gets none either, since
  the macros read its brackets as a list of keys
  (`tests/ui/checks/check-trait-failure/types/abstract_type_unbound_in_namespace.rs`). Inside
  another type, as `Vec<[u8; 2]>`, it has the `help`.
- **A key without the segment of one of its component's parameters,** as
  `@ComputerComponent.Shape` for a missing `@ComputerComponent.Area.Shape`, is named as an ordinary
  near miss. No `help` writes the key with a generic segment, since that key can overlap another
  entry (`tests/ui/checks/check-trait-failure/missing-wiring/short_key_beside_key_of_one_style.rs`).
- **A fieldless variant's missing `Nil` entry** (`CGP-E113`) gets
  ``the variant `Empty` has no fields, so it dispatches its payload as `Nil`, which `use cgp::core::field::types::Nil;` imports``,
  before the wiring `help`.
