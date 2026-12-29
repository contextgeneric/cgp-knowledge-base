# Namespaces

A namespace is a wiring table that several crates fill in together and that any number of contexts
can join. Each entry is an impl for the key, so a component's crate can add its own component to a
namespace that it does not own. A context that joins takes every entry at once, and supplies the
providers that the namespace leaves open.

[`cgp_namespace!`](../reference/macros/cgp_namespace.md) defines a namespace.
[Organizing wiring with namespaces and prefixes](../guides/namespaces-and-prefixes.md) says when an
application needs one.

## A table written from the key's side

A context's table and a namespace differ in the type that has the impl. A
[`delegate_components!`](../reference/macros/delegate_components.md) entry is an impl for the table,
and a namespace's entry is an impl for the key:

```rust
// an entry in the table of `App`
impl DelegateComponent<GreeterComponent> for App {
    type Delegate = GreetHello;
}

// an entry in the namespace `AppNamespace`, for whichever table joins
impl<Table> AppNamespace<Table> for GreeterComponent {
    type Delegate = GreetHello;
}
```

The namespace itself is a trait, and nothing instantiates it. Two properties follow from the form of
its entries:

- **One entry serves every context,** since the entry leaves the table open.
- **A crate can add an entry for a key that it owns,** to a namespace of any crate, as Rust's orphan
  rule allows. A component's crate does so with [`#[prefix]`](../reference/attributes/prefix.md),
  which registers the component's marker. CGP's own components register into the built-in
  [`DefaultNamespace`](../reference/traits/default_namespace.md) in this way, and so can yours.

The orphan rule also sets the limit. A key that is a path, such as `@app.GreeterComponent`, belongs
to no crate but `cgp`, so only the namespace's own crate can add an entry for it. Another crate
defines a namespace that inherits the first one, and adds its entries there.

## How a component is found

An entry either binds its key to a provider, or redirects it to a **path**. A path is a list of
names and types, written as `@app.GreeterComponent`. `#[prefix]` writes a redirect: the component's
crate decides where the component is looked up, and leaves the provider to others.

```rust
#[cgp_component(Greeter)]
#[prefix(@app in DefaultNamespace)]
pub trait CanGreet {
    fn greet(&self) -> String;
}

delegate_components! {
    App {
        namespace DefaultNamespace;

        @app.GreeterComponent: GreetHello,
    }
}
```

The lookup of `GreeterComponent` on `App` then takes these steps:

1. The `namespace` line forwards each key that `DefaultNamespace` answers.
2. `DefaultNamespace` answers `GreeterComponent` with a redirect to `@app.GreeterComponent`.
3. [`RedirectLookup`](../reference/providers/redirect_lookup.md) looks this path up in the table of
   `App`, which has `GreetHello` there.

**The table is always the one of the context that joins.** A redirect that a parent namespace has
therefore reaches the context's entries too.

**A path is one key.** For a component with type parameters, the parameters are added to its end, so
the entry `@app.ShowerComponent.String` serves `CanShow<String>`. The lookup then asks for the whole
path at once. An entry also covers every longer path that begins with it, so `@app.ShowerComponent`
serves every type, and `@app` can forward all components below it to an
[aggregate provider](aggregate-providers.md#aggregate-providers-behind-namespace-paths).

## Bindings are final

**A context cannot replace what its namespace binds. It can only supply what the namespace leaves
open.** The same holds for a namespace that inherits from another. Here, `AppNamespace` binds the
greeter, and the entry of `App` fails with `E0119`:

```rust
cgp_namespace! {
    new AppNamespace: DefaultNamespace {
        @app.GreeterComponent: GreetHello,
    }
}

delegate_components! {
    App {
        namespace AppNamespace;

        @app.GreeterComponent: GreetBye, // conflicts with the binding in `AppNamespace`
    }
}
```

The reason is Rust's coherence. The `namespace` line is one impl for every key that the namespace
answers, and the entry is a second impl for one of these keys. Rust has no rule by which the more
specific impl wins. [Prototype chains](type-level-tables.md#prototype-chains) shows the same limit
without CGP.

These cases follow from the rule:

- **Paths of different lengths** conflict too, because an entry covers every longer path. A context
  cannot add `@app.ShowerComponent.u8` when the namespace binds `@app.ShowerComponent`, nor the
  reverse.
- **A component with a prefix** has a redirect in the namespace, and that redirect is final as well.
  The context writes its entry at the path, and an entry for the bare `GreeterComponent` conflicts.
- **A context joins one namespace,** since each `namespace` line is an impl for every key.

To let contexts differ in a provider, leave its path open. When several contexts share each choice,
leave the path open in a base namespace, and bind it in one inheriting namespace for each choice.
The [namespace override conflict](../errors/wiring/namespace-override-conflict.md) has the errors
and their fixes.

## Presets

A preset is a namespace: a library binds the defaults that suit every application, and documents the
paths that it leaves open. CGP has no separate construct for presets.

A namespace builds on another by inheriting it. It can bind a path that the parent leaves open, or
redirect a whole group of such paths:

```rust
cgp_namespace! {
    new ExtendedNamespace: DefaultNamespace {
        @cgp.core.error => @app,
    }
}
```

`DefaultNamespace` sends CGP's error components to paths below `@cgp.core.error`. A context that
joins `ExtendedNamespace` finds them below `@app` instead, such as the raiser at `@app.raiser`.

The whole lookup is resolved at compile time, so neither a namespace nor its inheritance has a cost
at runtime.

## Namespaces and `open`

The [`open` statement](../reference/macros/delegate_components.md) is the same redirect inside one
context's table. `open ShowerComponent;` sends the component to the path `@ShowerComponent`, where
the context has an entry for each type. It suits a component that one context wires for itself, as
[dispatching per type](../guides/dispatching-per-type.md) shows.

A component that the joined namespace already redirects cannot be opened, because it would have two
redirects, and the compiler rejects them with `E0119`. Write its entries at the full path, as
`@app.ShowerComponent.String: ShowWithDisplay`. A component that the namespace does not answer can
still be opened in the context.

## Checking the wiring

A route compiles without a provider at its end. The missing entry shows only when the component is
used or checked, so list the components in
[`check_components!`](../reference/macros/check_components.md).
[`delegate_and_check_components!`](../reference/macros/delegate_and_check_components.md) does not
check the entries of the namespace, nor those that the context writes at a path.
