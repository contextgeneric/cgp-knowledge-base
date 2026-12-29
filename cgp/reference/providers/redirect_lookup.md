# `RedirectLookup<Components, Path>`

`RedirectLookup` is a zero-sized provider that implements a component's provider trait by looking a
type-level path up in a table, instead of looking the component up in the context directly. It is
the mechanism behind the `open` statement and namespaces.

## Purpose

`RedirectLookup` separates the key a component is looked up under from the table that answers it.
The ordinary provider blanket impl looks a component up in the context's own
[delegation table](../traits/delegate_component.md), keyed by the component's marker.
`RedirectLookup` consults a given table keyed by a given type-level path, and delegates to whatever
provider that entry holds.

This indirection lets wiring be organized by path:

- **The `open` statement** of [`delegate_components!`](../macros/delegate_components.md) wires a
  component to a `RedirectLookup` rooted at the component's own name in the context's table, so
  entries such as `@AreaCalculatorComponent.Rectangle` choose a provider per type argument.
- **A [namespace](../../concepts/namespaces.md)** routes a component to a `RedirectLookup` along the
  path the component was registered under with [`#[prefix]`](../attributes/prefix.md), so a context
  that joins the namespace binds the provider at that path.

`RedirectLookup` is never written by hand. Every `#[cgp_component]` generates its impl, and `open`,
`#[prefix]`, and the namespace machinery generate the entries that point to it.

## Definition

`RedirectLookup` is defined in `cgp-component` and imported from `cgp::core::component`; it is not
in the prelude:

```rust
pub struct RedirectLookup<Components, Path>(pub PhantomData<(Components, Path)>);
```

The table comes first and the path second. The path is a [`PathCons`](../types/path_cons.md) chain,
usually of [`Symbol!`](../macros/symbol.md) segments and a component marker, and the table is a
type implementing [`DelegateComponent`](../traits/delegate_component.md).

## Behavior

`#[cgp_component]` generates a `RedirectLookup` impl of the provider trait next to the
[`UseContext`](use_context.md) impl. For a trait with no type parameters:

```rust
#[cgp_component(Greeter)]
pub trait CanGreet {
    fn greet(&self) -> String;
}
```

the impl looks the path up once and forwards to the delegate found:

```rust
impl<__Context__, __Components__, __Path__> Greeter<__Context__>
    for RedirectLookup<__Components__, __Path__>
where
    __Components__: DelegateComponent<__Path__>,
    <__Components__ as DelegateComponent<__Path__>>::Delegate: Greeter<__Context__>,
{
    fn greet(__context__: &__Context__) -> String {
        <<__Components__ as DelegateComponent<__Path__>>::Delegate as Greeter<__Context__>>::greet(
            __context__,
        )
    }
}
```

When the consumer trait has type parameters, the impl first appends them to the path with
[`ConcatPath`](../types/path_cons.md). Every type parameter is appended, in declaration order;
lifetime and const parameters are skipped. For `CanCompute<Code, Input>` the bound is
`__Path__: ConcatPath<PathCons<Code, PathCons<Input, Nil>>>`, so a redirect rooted at
`@ComputerComponent` looks up `@ComputerComponent.Code.Input`:

```rust
impl<__Context__, Code, Input, __Components__, __Path__> Computer<__Context__, Code, Input>
    for RedirectLookup<__Components__, __Path__>
where
    __Path__: ConcatPath<PathCons<Code, PathCons<Input, Nil>>>,
    __Components__: DelegateComponent<<__Path__ as ConcatPath<PathCons<Code, PathCons<Input, Nil>>>>::Output>,
    /* … the delegate implements `Computer<__Context__, Code, Input>` */
{ /* … forwards to the delegate */ }
```

**The path is looked up once, as one key.** Nothing walks it segment by segment, and no table exists
for a prefix. A shorter key can still answer, because an `@` key of
[`delegate_components!`](../macros/delegate_components.md) ends in a generic parameter:
`@ComputerComponent.Eval` covers every `Input`.

**The longer of two keys does not win.** `@ComputerComponent.Eval` and `@ComputerComponent.Eval.u64`
in one table both cover the second path, and the compiler rejects them with `E0119`. Write the
shorter key when one provider serves all, and only longer ones otherwise.

The generated `IsProviderFor` impl does the same lookup, so a missing dependency of the provider
reaches the [check](../../concepts/check-traits.md).

## Examples

This component registers itself under `@app` in `DefaultNamespace`, and a context binds its provider
at that path:

```rust
use cgp::prelude::*;

#[cgp_component(Greeter)]
#[prefix(@app in DefaultNamespace)]
pub trait CanGreet {
    fn greet(&self) -> String;
}

#[cgp_impl(new GreetHello)]
impl Greeter {
    fn greet(&self) -> String {
        "hello".into()
    }
}

pub struct App;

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

`#[prefix]` makes `DefaultNamespace` route `GreeterComponent` to a `RedirectLookup` over the path
`@app.GreeterComponent`. The `namespace` statement makes `App` resolve its components through that
namespace, so `App.greet()` looks up `@app.GreeterComponent` in `App`'s own table and finds
`GreetHello`. The component marker is the last segment of the path.

`App` cannot also bind the component at its bare name, since the namespace
[already answers it](../../concepts/namespaces.md#bindings-are-final).
