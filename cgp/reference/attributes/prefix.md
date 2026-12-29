# `#[prefix]`

`#[prefix(@app in DefaultNamespace)]` on a component's trait gives the component a path in a
[namespace](../../concepts/namespaces.md). Every context that joins the namespace then wires the
component at that path.

## Purpose

The attribute registers a **route**: asked for the component, the namespace answers with a redirect
to `@app.GreeterComponent`. It does not choose a provider. That comes from an entry at the path, in
the context or in a namespace, or from [`#[default_impl]`](default_impl.md) on a provider. So the
crate of a component can publish the route, and each application chooses the provider.

The attribute works in any crate and for any namespace, since the registration is an impl for the
component's own marker.

Paths group the entries of a table, and one entry can serve a whole path.
[Organizing wiring with namespaces and prefixes](../../guides/namespaces-and-prefixes.md) shows
this, and how to choose a prefix. CGP registers its own components in `DefaultNamespace` at these
paths:

| Path | Components |
| --- | --- |
| `@cgp.core.error` | the [error type](../components/has_error_type.md) |
| `@cgp.core.error.raiser`, `.wrapper` | those that [raise and wrap errors](../components/can_raise_error.md) |
| `@cgp.core.log.logger`, `.filter`, `.fields` | those for [logging](../components/can_log.md) |
| `@cgp.extra.handler` | the [handler family](../components/handler.md) |
| `@cgp.extra.run` | the [runners](../components/runner.md) |
| `@cgp.extra.runtime` | the [runtime](../components/has_runtime.md) and its type |

## Syntax

The argument is a path, the keyword `in`, and a namespace. The attribute stands on a trait with
[`#[cgp_component]`](../macros/cgp_component.md), [`#[cgp_type]`](../macros/cgp_type.md), or
[`#[cgp_getter]`](../macros/cgp_getter.md):

```rust
#[cgp_component(Greeter)]
#[prefix(@app in DefaultNamespace)]
pub trait CanGreet {
    fn greet(&self) -> String;
}
```

**The macro adds the component's marker to the path.** This component is therefore at
`@app.GreeterComponent`. A path that already ends in the marker's name is rejected, with the error
at that segment. If the last segment is another type of the same name, write it by a path, as
`@app.other::GreeterComponent`.

**Type parameters follow the marker** in an entry. A `CanShow<T>` with the prefix `@app` is wired as
`@app.ShowerComponent.String: ShowWithDisplay`. Lifetime parameters do not appear.

These rules hold for the two parts of the argument:

- **The path** has the segments of [`Path!`](../macros/path.md), where a lowercase name is a string
  and other segments are types. It takes neither a group, as `@app.[a, b]`, nor a generic parameter
  of its own.
- **The namespace** is `DefaultNamespace` or one that [`cgp_namespace!`](../macros/cgp_namespace.md)
  defines. It can be written by a path, and with generic arguments. The macro adds the argument for
  the table.

Write one attribute for each namespace. Two for the same namespace conflict (`E0119`), since a
component has one route in a namespace.

Other hosts have no component to register.
[`#[cgp_auto_getter]`](../macros/cgp_auto_getter.md#known-limitations) drops the attribute without
an error, and `#[cgp_impl]` and `#[cgp_fn]` leave it to the compiler, which does not know it.

## Syntax Grammar

The argument has one pair of a path and a namespace:

```ebnf
PrefixArgs    -> Path `in` NamespacePath

Path          -> `@` PathSegment ( `.` PathSegment )*
PathSegment   -> Type

NamespacePath -> TypePath GenericArgs?
```

`Path` is the production of [`Path!`](../macros/path.md).

## Expansion

The attribute adds one impl to the output of the component macro:

```rust
impl<__Components__> DefaultNamespace<__Components__> for GreeterComponent {
    type Delegate = RedirectLookup<
        __Components__,
        PathCons<Symbol!("app"), PathCons<GreeterComponent, Nil>>,
    >;
}
```

The parameter `__Components__` stands for the table of the context that joins, so one impl serves
all of them. The entry `GreeterComponent => @app.GreeterComponent` in the body of a `cgp_namespace!`
gives the same impl.
[How a component is found](../../concepts/namespaces.md#how-a-component-is-found) follows a lookup
through it.

A marker with generic parameters, which the `name:` key of `#[cgp_component]` declares, brings them
into this impl.

## Examples

A context joins the namespace, binds a provider at the path, and checks the component:

```rust
use cgp::prelude::*;

#[cgp_component(Greeter)]
#[prefix(@app in DefaultNamespace)]
pub trait CanGreet {
    fn greet(&self) -> String;
}

#[cgp_impl(new GreetHello)]
impl Greeter {
    fn greet(&self, #[implicit] name: &str) -> String {
        format!("Hello, {name}!")
    }
}

#[derive(HasField)]
pub struct App {
    pub name: String,
}

delegate_components! {
    App {
        namespace DefaultNamespace;

        @app.GreeterComponent: GreetHello,
    }
}

check_components! {
    App {
        GreeterComponent,
    }
}
```

`App` is an environmental context, and the component is self-targeted. The check matters here,
because a route without a provider compiles. Only a check or a use reports the
[missing entry](../../errors/checks/unregistered-namespace-path.md).

In a context that joins the namespace, a component with a prefix is wired at its path alone. Its
bare marker and an `open` statement
[conflict with the route](../../concepts/namespaces.md#namespaces-and-open).
