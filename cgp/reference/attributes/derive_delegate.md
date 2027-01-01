# `#[derive_delegate]`

`#[derive_delegate(UseDelegate<Shape>)]` on a component gives it a provider that reads the
provider for each `Shape` from a table of its own.

This is the older form of dispatch. Every component can be dispatched on its parameters without
the attribute, with the `open` statement of
[`delegate_components!`](../macros/delegate_components.md). It needs no second table, and a key
can name each parameter. Use `open` in new code, as
[dispatching per type](../../guides/dispatching-per-type.md) describes. The attribute stays for
existing code, and is expected to be deprecated. Removing it from a published component breaks each
crate that wires a `UseDelegate` table for the component.

## Purpose

A component such as `CanCalculateArea<Shape>` often needs another provider for each shape. The
attribute writes the provider that chooses among them: an impl for
[`UseDelegate<Components>`](../providers/use_delegate.md) that looks `Shape` up in the table
`Components`, and calls the provider that it finds.

## Syntax

The argument is a wrapper with the parameter to look up:

```rust
#[cgp_component(AreaCalculator)]
#[derive_delegate(UseDelegate<Shape>)]
pub trait CanCalculateArea<Shape> {
    fn area(&self, shape: &Shape) -> f64;
}
```

- **The key** is the parameter itself, so the table has entries such as
  `Rectangle: RectangleArea`. Several parameters in parentheses form a tuple, as
  `UseDelegate<(Code, Input)>`. A trailing comma makes a tuple of one, so `UseDelegate<(Shape,)>`
  needs the entry `(Rectangle,): RectangleArea`. Only type parameters can be keys.
- **The wrapper** is `UseDelegate`, or a struct of your own with one parameter for the table, such
  as `pub struct UseUnitTable<Components>(pub PhantomData<Components>);`. It is a single name, so
  import it.
- **Several attributes** give several providers, and each needs another wrapper. The handler
  components have `UseDelegate<Code>` and `UseInputDelegate<Input>`. Two attributes with one
  wrapper conflict (`E0119`).

A name that is no parameter of the trait fails with ``cannot find type `Shape` in this scope``
(`E0425`), or is taken as the type of that name.

## Syntax Grammar

The argument is a name with its key:

```ebnf
DeriveDelegateArgs -> Wrapper `<` KeyParams `>`

Wrapper            -> IDENTIFIER

KeyParams          -> IDENTIFIER
                    | `(` IDENTIFIER ( `,` IDENTIFIER )* `,`? `)`
```

## Expansion

Each attribute adds one impl of the provider trait. For `CanCalculateArea`, with readable names in
place of `__Context__`, `__Components__`, and `__Delegate__`:

```rust
impl<Context, Shape, Components, Delegate> AreaCalculator<Context, Shape>
    for UseDelegate<Components>
where
    Components: DelegateComponent<(Shape), Delegate = Delegate>,
    Delegate: AreaCalculator<Context, Shape>,
{
    fn area(context: &Context, shape: &Shape) -> f64 {
        <Delegate as AreaCalculator<Context, Shape>>::area(context, shape)
    }
}
```

`(Shape)` is `Shape` in parentheses, and no tuple. The component's supertraits become bounds on
the context here too. An [`IsProviderFor`](../traits/is_provider_for.md#behavior) impl stands
beside it and asks `Delegate` for its marker as well, so a dependency that the provider behind the
table lacks is still named.

## Examples

A context wires the component to `UseDelegate`, and defines the table in the same place:

```rust
use cgp::prelude::*;

#[cgp_component(AreaCalculator)]
#[derive_delegate(UseDelegate<Shape>)]
pub trait CanCalculateArea<Shape> {
    fn area(&self, shape: &Shape) -> f64;
}

pub struct Rectangle {
    pub width: f64,
    pub height: f64,
}

pub struct Circle {
    pub radius: f64,
}

#[cgp_impl(new RectangleArea)]
impl AreaCalculator<Rectangle> {
    fn area(&self, shape: &Rectangle) -> f64 {
        shape.width * shape.height
    }
}

#[cgp_impl(new CircleArea)]
impl AreaCalculator<Circle> {
    fn area(&self, shape: &Circle) -> f64 {
        core::f64::consts::PI * shape.radius * shape.radius
    }
}

pub struct MyApp;

delegate_components! {
    MyApp {
        AreaCalculatorComponent:
            UseDelegate<new AreaCalculatorComponents {
                Rectangle: RectangleArea,
                Circle: CircleArea,
            }>,
    }
}

check_components! {
    MyApp {
        AreaCalculatorComponent: [Rectangle, Circle],
    }
}
```

`MyApp` is an environmental context, and the shape is the target. With `open`, the same wiring
needs neither the attribute nor the second table:

```rust
delegate_components! {
    MyApp {
        open AreaCalculatorComponent;

        @AreaCalculatorComponent.Rectangle: RectangleArea,
        @AreaCalculatorComponent.Circle: CircleArea,
    }
}
```

A context wires a component in one of the two ways. Both together are two entries for one key,
which conflict (`E0119`).
