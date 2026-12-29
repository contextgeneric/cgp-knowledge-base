# `UseContext`

`UseContext` is a provider that calls the context's own consumer trait. It stands for "what this
context already does".

## Purpose

A [higher-order provider](../../concepts/higher-order-providers.md) takes another provider as a
parameter. With `UseContext` there, the inner call goes back to the context, and so to whatever
the context wires. A struct that has `UseContext` as the default of its parameter therefore
follows the context's wiring, unless an entry names an inner provider.

It is the reverse of the impl that gives a context its consumer trait. That impl calls the
provider trait on the context, and `UseContext` implements the provider trait by a call of the
consumer trait.

## Definition

`UseContext` is a unit struct, imported from `cgp::core::component` and not in the prelude:

```rust
pub struct UseContext;
```

The alias `WithContext`, for `WithProvider<UseContext>`, is described under
[`WithProvider`](with_provider.md).

## Behavior

[`#[cgp_component]`](../macros/cgp_component.md#provider-impls) implements the provider trait of
each component for `UseContext`. For `CanGreet` with the provider trait `Greeter`, the impl is:

```rust
impl<__Context__> Greeter<__Context__> for UseContext
where
    __Context__: CanGreet,
{
    fn greet(__context__: &__Context__) {
        <__Context__ as CanGreet>::greet(__context__)
    }
}
```

An `IsProviderFor` impl with the same bound stands beside it, so a
[check](../../concepts/check-traits.md) names a consumer trait that the context lacks. One impl is
written by hand: as a `FieldGetter`, `UseContext` reads a field of the context. It is the default
inner getter of [`CopyField` and `CloneField`](../traits/value_getter.md).

**Never wire a component to `UseContext` for the instance that it answers.** The context would
then have `CanGreet` through `UseContext`, which asks for `CanGreet` again. rustc reports the
cycle as ``overflow evaluating the requirement `App: IsProviderFor<EncoderComponent, App, u32>` ``
(`E0275`), here for the entry `@EncoderComponent.u32: UseContext`. The same cycle arises when a
provider with `UseContext` inside asks for the instance that it serves itself. Another instance is
fine, such as the same component for another type. The class
[wiring cycle](../../errors/wiring/wiring-cycle.md) has the forms of the error.

## Examples

`ScaledArea` computes the area of a scaled shape from the area of the shape inside:

```rust
use cgp::core::component::UseContext;
use cgp::prelude::*;

#[cgp_component(AreaCalculator)]
pub trait CanCalculateArea<Shape> {
    fn area(&self, shape: &Shape) -> f64;
}

pub struct Rectangle {
    pub width: f64,
    pub height: f64,
}

pub struct Scaled<Shape> {
    pub shape: Shape,
    pub factor: f64,
}

#[cgp_impl(new RectangleArea)]
impl AreaCalculator<Rectangle> {
    fn area(&self, shape: &Rectangle) -> f64 {
        shape.width * shape.height
    }
}

pub struct ScaledArea<InnerCalculator = UseContext>(pub PhantomData<InnerCalculator>);

#[cgp_impl(ScaledArea<InnerCalculator>)]
#[use_provider(InnerCalculator: AreaCalculator<Shape>)]
impl<Shape, InnerCalculator> AreaCalculator<Scaled<Shape>> {
    fn area(&self, shape: &Scaled<Shape>) -> f64 {
        InnerCalculator::area(self, &shape.shape) * shape.factor * shape.factor
    }
}

pub struct App;

delegate_components! {
    App {
        open AreaCalculatorComponent;

        @AreaCalculatorComponent.Rectangle: RectangleArea,
        @AreaCalculatorComponent.<Shape> Scaled<Shape>: ScaledArea,
    }
}
```

For a `Scaled<Rectangle>`, the inner call asks `App` for `CanCalculateArea<Rectangle>`, which is
another instance, and `App` answers it with `RectangleArea`. A `Scaled<Scaled<Rectangle>>` works
as well, and scales twice. The entry `ScaledArea<RectangleArea>` would fix the inner provider, and
pass the context's wiring by.

The same form serves a container, whose provider encodes each element through its inner provider.
The dispatch combinators, such as [`MatchWithValueHandlers`](dispatch_combinators.md), also have
`UseContext` as the default provider for a variant.
