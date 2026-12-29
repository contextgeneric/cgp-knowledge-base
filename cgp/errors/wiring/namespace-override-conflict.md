# Namespace override conflict

An entry names a key that a namespace already answers. A context wires a path that its joined
namespace binds, a child namespace defines a key of its parent again, or either of them names a
component with a prefix by its bare key. The entry overlaps the namespace's impl for every key
that it answers, and the compiler rejects it with `E0119`.

## What triggers it

A namespace answers a key by **binding** it to a provider, or by **redirecting** it to a path.
Neither can be replaced from below, since
[bindings are final](../../concepts/namespaces.md#bindings-are-final). A context or a child
namespace can only add what the namespace leaves open.

**A path that the joined namespace binds,** through an entry in its body, a
[`#[default_impl]`](../../reference/attributes/default_impl.md), or its parent:

```rust
#[cgp_impl(new GreetHello)]
#[default_impl(@app.GreeterComponent in AppNamespace)]
impl Greeter { /* … */ }

delegate_components! {
    App {
        namespace AppNamespace;

        @app.GreeterComponent: GreetBye,
    }
}
```

**A key that a child namespace takes from its parent:**

```rust
cgp_namespace! {
    new BaseNs {
        GreeterComponent: GreetHello,
    }
}

cgp_namespace! {
    new ChildNs: BaseNs {
        GreeterComponent: GreetBye,
    }
}
```

**The bare key of a component with a [prefix](../../reference/attributes/prefix.md).** The
namespace redirects it to its path, so nothing is overridden on purpose, and the key is only
written in the wrong form. An entry of a table, one in a child namespace, and a registration all
do it:

```rust
#[cgp_component(Greeter)]
#[prefix(@app in DefaultNamespace)] // redirects the key to `@app.GreeterComponent`
pub trait CanGreet {
    fn greet(&self) -> String;
}

cgp_namespace! {
    new AppNamespace: DefaultNamespace
}

#[cgp_impl(new GreetHello)]
#[default_impl(GreeterComponent in AppNamespace)] // should be `@app.GreeterComponent`
impl Greeter { /* … */ }
```

**An `open` of a component that the joined namespace answers,** by a redirect or by a provider.

**A `for` loop below a path,** when its table has a key that the namespace binds there:

```rust
cgp_namespace! {
    new ErrorHandlers {
        String: DisplayError,
    }
}

cgp_namespace! {
    new AppDefaults: DefaultNamespace {
        @cgp.core.error.raiser.ErrorRaiserComponent.String: DisplayError,
    }
}

delegate_components! {
    App {
        namespace AppDefaults;

        for <Key, Value> in ErrorHandlers {
            @cgp.core.error.raiser.ErrorRaiserComponent.Key: Value, // `.String` is one of them
        }
    }
}
```

On a context, a loop over other keys of that path does not conflict. In a child namespace it does,
whatever keys the two have, since the child leaves the joining table open.

## The raw diagnostic

The cause is **present and precise**: one caret is on the namespace's name, in the join or after
the `:` of the child, and the other on the entry. For a registration by a path, the other is on
the `#[cgp_impl]` attribute. The labels "first implementation here" and "conflicting
implementation" follow the order in the source. Nothing says that a binding is final, or how the
key should be written.

- **On a context,** stable Rust prints a pair of `E0119`, one on `DelegateComponent<…>` and one on
  `IsProviderFor<…, _, _>`, both for `App`. A path stands there as a long `PathCons<Symbol<…>>`,
  so read the caret. The error on `IsProviderFor` has a note that "downstream crates may
  implement" the trait, which is [no second mistake](conflicting-wiring.md#the-raw-diagnostic).
- **In a namespace,** it prints one `E0119`, as
  `` conflicting implementations of trait `ChildNs<_>` for type `GreeterComponent` ``. The type is
  the key, and not a context.
- **For a namespace of another crate,** a note adds that "upstream crates may add a new impl" of
  its trait. It is no second mistake either.

A concrete key in the headline tells this class from an
[overlapping forwarding](namespace-forwarding-conflict.md), which has `DelegateComponent<_>`.

## How cargo-cgp presents it

`cargo-cgp` gives one error for each conflict, writes a path as the program does, and keeps both
carets. The code says how the namespace answers the key:

| Code | The namespace | Message |
| --- | --- | --- |
| `[CGP-E011]` | binds the key | `` `App` wires `@app.GreeterComponent`, which `AppNamespace` already covers `` |
| `[CGP-E013]` | redirects the key that an entry wires | `` `AppNamespace` wires component `GreeterComponent` directly, but it is redirected to `@app.GreeterComponent` `` |
| `[CGP-E014]` | redirects the key that `open` redirects too | `` `App` redirects component `GreeterComponent` twice, to `@app.GreeterComponent` and to `@GreeterComponent` `` |

- **In a namespace,** its name stands in place of the context's, as
  `` `ChildNs` wires component `GreeterComponent`, which `BaseNs` already covers ``.
- **For a loop,** the message has the path with the loop's variable, as
  `@app.ShowerComponent.Key`, and not the key that both have. rustc's headline has that key.
- **An `open` of a component that the namespace binds** gives a `[CGP-E013]` too. The provider
  that it calls "directly" wired is then the namespace's, and the path is that of the `open`.
- **The order in the source** changes nothing: the namespace is still the one that covers.

A key that the program registers into a namespace of another crate and into the parent that it
inherits keeps rustc's `E0119`. A note names the other crate's impl, and one caret is on the
registration
([`upstream_namespace_inheritance_overlap`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/namespace-override-conflict/upstream_namespace_inheritance_overlap.rs)).

## Resolving it

- **The bare key of a component with a prefix:** write the path that the message names.
- **An `open` of a component that the namespace redirects:** leave it out, and write the entries
  at the namespace's path, as `@app.ShowerComponent.String`.
- **A path that the namespace binds:** change the binding there, or take it out, so that each
  context supplies its own provider. The
  [namespaces guide](../../guides/namespaces-and-prefixes.md) shows a base namespace that leaves
  such a path open.
- **A key of the parent:** leave it out of the parent, and bind it in each child. The parent then
  describes what all configurations share, and each child is one configuration.
- **A loop:** remove the key from the loop's table or from the namespace. In a child namespace,
  keep the loop off a path below which the parent binds anything.
