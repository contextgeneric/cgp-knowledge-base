# Conflicting wiring

One component, path, or name is wired or declared twice. The macros write two impls or two types
for it, which the compiler refuses as an overlap (`E0119`) or as a second definition (`E0428`).

These neighbors have classes of their own:

- **An `E0119` on a check trait,** as `__CheckApp`:
  [checks that conflict](../checks/check-tables.md#checks-that-conflict).
- **Two joined namespaces, or a join beside a loop,** whose headline has `DelegateComponent<_>`:
  [overlapping namespace forwarding](namespace-forwarding-conflict.md).
- **An entry for a key that a joined namespace binds:**
  [namespace override](namespace-override-conflict.md).
- **An impl of a trait beside a dispatch macro's:** [dispatch overlap](dispatch-overlap.md).

## What triggers it

Each macro call sees its own input alone, so a second entry for a key can stand in another block
or another file:

```rust
// One key twice (E0119).
delegate_components! { Person { GreeterComponent: GreetHello } }
delegate_components! { Person { GreeterComponent: GreetGoodbye } }

// A generic table and a specific one (E0119).
delegate_components! { <T> Wrapper<T> { GreeterComponent: GreetHello } }
delegate_components! { Wrapper<u64> { GreeterComponent: GreetHello } }

// One path that begins another (E0119).
delegate_components! {
    App {
        namespace DefaultNamespace;

        @cgp.core.error.raiser.ErrorRaiserComponent: RaiseFrom,
        @cgp.core.error.raiser.ErrorRaiserComponent.String: ReturnError,
    }
}

// One name twice (E0428, and E0119 on its impls).
#[cgp_impl(new GreetHello)] impl Greeter { /* … */ }
#[cgp_impl(new GreetHello)] impl Greeter { /* … */ }
```

**A path key covers every longer key below it,** and a generic segment matches every value. So
`@ComputerComponent.<Code> Code.u64` overlaps `@ComputerComponent.Eval` too, at `Code = Eval`.
Both forms are easy to write while
[nested `UseDelegate` tables become `open` entries](../../reference/macros/delegate_components.md#dispatching-per-type-with-open).

The same happens with these pairs:

- an `open` statement and an entry for the bare key of the component
- a `type` statement and an entry, another `type` statement, or an `open` statement for the same
  key. `type Error = String;` and `ErrorTypeProviderComponent: UseType<String>` name one key, by its
  short name and by its full one
- two entries of a `cgp_namespace!`, two `#[prefix]` attributes for one namespace, or two
  `#[default_impl]` for one type
- a consumer trait that a context implements by hand and also wires
- a type of the program with the name of a generated one, such as `GreeterComponent`
- a derived `HasField` impl and the one through the context's `Deref`, when the target has the
  field too or
  [is a type of another crate](../../reference/traits/has_field.md#reading-through-a-pointer)

## The raw diagnostic

This section describes plain `cargo check` on stable Rust. The cause is **present and precise**:
the two carets of an `E0119` or an `E0428` stand on the two entries or definitions.

**One repeated entry gives a pair of `E0119`.** An entry of a table writes a `DelegateComponent`
impl and an [`IsProviderFor`](../../reference/traits/is_provider_for.md) impl, and both overlap at
the same carets. An entry of a `cgp_namespace!` and a `#[default_impl]` write one impl, and give
one error. A provider that is declared twice gives the `E0428` and a pair for its two impls. The
nightly that `cargo-cgp` pins stops at the `E0428`.

**For a path, read the carets.** The trait in the headline is a long `PathCons<Symbol<…>>`. When
one path is written twice, both carets underline the same one. When one covers another, each caret
is on one of the two, and the headline has the longer path, with an open end that prints as `_`.

**A note that "downstream crates may implement" a trait** is no second mistake. It gives the
reason why the compiler cannot rule the overlap out, as
[RFC 2451](https://rust-lang.github.io/rfcs/2451-re-rebalancing-coherence.html) sets it.

**A path that lacks a segment** can overlap another entry, as `@ComputerComponent.Shape` without
its `Code`. It also leaves the key that it was meant for without an entry. A check then adds an
`E0277` whose `help:` has the full path.

## How cargo-cgp presents it

`cargo-cgp` reports the pair as one error, writes each key as its entry does, and keeps both
carets. The code says which kind of conflict it is:

| Code | Conflict | Message |
| --- | --- | --- |
| `[CGP-E010]` | one key twice | `` `Person` wires component `GreeterComponent` twice `` |
| `[CGP-E011]` | a key that covers another, or two that share some keys | `` `App` wires `@app.FooComponent.String`, which `@app.FooComponent` already covers `` |
| `[CGP-E013]` | an entry for a key that `open` or a `#[prefix]` redirects | `` `Person` wires component `GreeterComponent` directly, but it is redirected to `@GreeterComponent` `` |
| `[CGP-E014]` | one key redirected twice | `` `App` redirects component `FooComponent` twice, to `@app.foo` and to `@app.bar` `` |

- **Two keys that share only some values** give a `[CGP-E011]` on the shared key, as
  `@ComputerComponent.Eval.u64` for `@ComputerComponent.<Code> Code.u64` beside
  `@ComputerComponent.Eval`. A part that both leave open reads as `_`.
- **A `[CGP-E013]`** names the path that the redirect looks up, with a segment for each parameter
  of the component. Another entry can hold that path already, so the message does not advise to
  move the provider there.
- **A `type` statement** counts as an entry in each message, which names the full key, as
  `` `App` wires component `ScalarTypeProviderComponent` twice `` for two bindings of `Scalar`.
- **Inside a namespace,** the message names its lookup trait in place of a context, as
  `` `DefaultImpls1<ShowImplComponent>` wires type `String` twice ``.
- **Two tables that overlap,** as `Wrapper<u64>` and `<T> Wrapper<T>`, read as one key that the
  later table wires twice, although each table has it once.
- **For a path that lacks a segment,** the error at the check names the path that the lookup
  reads, and the short key as a similar one. Comparing the two shows the parameter whose segment
  is missing.

These conflicts keep rustc's error:

- **A name that is defined twice** (`E0428`), and two `#[cgp_impl(P)]` blocks for one provider
  `P`, whose carets are on the two definitions.
- **A consumer trait that is implemented by hand and wired.** One caret is on `#[cgp_component]`
  and the other on the impl, and nothing names the entry
  ([`consumer_impl_and_wired`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/consumer_impl_and_wired.rs)).
- **A provider that implements a component and also delegates it.** Its two errors, on the
  provider trait and on `IsProviderFor`, both stay.
- **An impl beside one that a derive writes,** as that of `HasField` or
  [`FromVariant`](../../reference/traits/from_variant.md).
- **An `impl<Key> DelegateComponent<Key>`** that a program writes by hand for every key, beside an
  entry for a provider.
- **Two paths that share some keys, with the longer one first.** The shared key has no wording
  there.
- **An entry on a context of another crate that joins a namespace,** for a key that the program
  registers in it
  ([`upstream_namespace_join_overlap`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/upstream_namespace_join_overlap.rs)).

## Resolving it

Remove one of the two entries or definitions. The rest depends on the pair:

- **A path that covers another:** keep the shorter one when a single provider serves every value
  below it, and the longer ones when the providers differ. A table that keys a later parameter
  behind a generic segment, as `@C.<Code> Code.u64`, cannot also key a value of the first one by
  itself.
- **An entry beside `open` or a `#[prefix]`:** write the entry at the path that the message names,
  or remove the `open`. In a context that joins `DefaultNamespace`, `type Error = String;` becomes
  `type @cgp.core.error.Error = String;`.
- **A context that implements the trait and wires it:** keep one of the two.
