# Overlapping namespace forwarding

One table forwards every key twice: it joins two namespaces, or it joins one beside a `for` loop
whose key is the bare variable. Each of the two statements is an impl for every key, and the
compiler rejects the overlap with `E0119`, also when no key is in both sources.

## What triggers it

`namespace N;` in [`delegate_components!`](../../reference/macros/delegate_components.md) becomes
one [`DelegateComponent`](../../reference/traits/delegate_component.md) impl for every key that
`N` answers, `impl<Key, Value> DelegateComponent<Key> for App where Key: N<App, …>`. A loop with a
bare key becomes the same. A key could satisfy both `where` clauses, so two such impls overlap:

```rust
// Two namespaces.
delegate_components! {
    App {
        namespace NamespaceA;
        namespace NamespaceB;
    }
}

// A namespace beside a loop with a bare key.
delegate_components! {
    App {
        namespace DefaultNamespace;

        for <Key, Value> in GreeterTable {
            Key: Value,
        }
    }
}
```

These forms fail in the same way:

- one namespace that two blocks of a context join
- two loops with a bare key, over one table or over two

These forms compile:

- **One loop with a bare key in a table that joins no namespace.** Entries for other keys and an
  `open` can stand beside it.
- **A loop whose key is inside a path,** as `@app.SomeComponent.Key: Value`, beside a join.

## The raw diagnostic

The cause is **present and precise**. Stable Rust prints a pair of `E0119`, one on
`DelegateComponent<_>` and one on
[`IsProviderFor<_, _, _>`](../../reference/traits/is_provider_for.md), both for the context. Each
has "first implementation here" on the first statement, and "conflicting implementation for `App`"
on the second. The marks are on the namespace's name, or on the loop's key.

**The open `_` in both headlines is the sign of this class.** A
[namespace override](namespace-override-conflict.md) names a key there. No note says that
"downstream crates may implement" a trait, since the two impls overlap already.

The error does not say that a context can join only one namespace.

## How cargo-cgp presents it

`cargo-cgp` reports the pair as one error and keeps both carets:

```text
error[E0119]: [CGP-E012] conflicting wiring: `App` joins both `NamespaceA` and `NamespaceB`, but a target type in `delegate_components!` can join only one namespace
```

- **A loop** counts as a join there: the message names its table, as `GreeterTable`, although the
  loop joins nothing. It leaves out the arguments of a source, so two loops over `DefaultImpls1`
  have one name.
- **A namespace that is joined in two blocks** stands in the headline twice
  ([`namespace_joined_twice`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/namespace-forwarding-conflict/namespace_joined_twice.rs)).

## Resolving it

- **For two namespaces,** join one, and let it inherit the other:
  `cgp_namespace! { new Combined: NamespaceA { … } }`, with the entries of `NamespaceB` in its
  body.
- **For a loop over types beside a join,** put its key into a path, as
  `@app.SomeComponent.Key: Value`. That loop is also the way to dispatch a component by its
  parameter. The namespace must not bind any of the loop's keys at that path, or the loop is a
  [namespace override](namespace-override-conflict.md).
- **For a loop over components beside a join,** write the entries into a namespace that inherits
  the joined one, and join that.

The [namespaces guide](../../guides/namespaces-and-prefixes.md) shows both.
