# Abstract types

An abstract type is a type that generic code names and each context chooses. It is the associated
type of a trait, as `Scalar` in `trait HasScalarType { type Scalar; }`. One provider then works with
`f64` in one context and with a fixed-point type in another.

## A type that the context decides

**A function that does not use an abstract type does not mention it.** The context determines the
type, so only the code that needs it names it. A generic parameter is different, because the caller
supplies it. Every function that passes a value on then has to declare the parameter and repeat its
bounds. Operations over a scalar, an error, and a runtime show the difference. With parameters, each
layer declares `<Scalar, E, R>` with their bounds. With abstract types, a layer without a scalar
does not mention one. A context can therefore decide more types without a change to these
signatures.

An abstract type is [an impl-side dependency](impl-side-dependencies.md#type-dependencies) on a
type. A getter lets a context supply a value, and an abstract type lets it supply a type. [Naming a
type dependency](../guides/naming-a-type-dependency.md) compares it with a parameter and with a type
that is inferred from a field.

**An abstract type is an ordinary Rust trait with an associated type.** A context can write
`impl HasScalarType for App { type Scalar = f64; }`, and generic code can use
`Context: HasScalarType` and `Context::Scalar`. CGP adds a short form for each of the three steps
below.

## Declaring, binding, and importing

CGP has one construct for each step:

```rust
pub mod types {
    use cgp::prelude::*;

    #[cgp_type] // declares
    pub trait HasScalarType {
        type Scalar: Copy;
    }
}

pub mod shapes {
    use cgp::prelude::*;

    use super::types::HasScalarType;

    #[cgp_component(AreaOfShapeCalculator)]
    #[use_type(HasScalarType.Scalar)] // imports
    pub trait CanCalculateAreaOfShape<Shape> {
        fn area_of_shape(&self, shape: &Shape) -> Scalar;
    }
}

pub mod app {
    use cgp::prelude::*;

    use super::types::scalar_type_provider::Scalar;

    pub struct App;

    delegate_components! {
        App {
            type Scalar = f64; // binds
        }
    }
}
```

- **[`#[cgp_type]`](../reference/macros/cgp_type.md)** declares the type as a component. The wiring
  key is named after the type, as `ScalarTypeProviderComponent`.
- **[`type Scalar = f64;`](../reference/macros/delegate_components.md#binding-an-abstract-type-with-type)**
  binds it in a context's table. You do not write a provider, since the statement wires the key to
  the general [`UseType<f64>`](../reference/providers/use_type.md). Like all wiring, the binding is
  checked at a use of the type, or by a
  [`check_components!`](../reference/macros/check_components.md) block.
- **[`#[use_type]`](../reference/attributes/use_type.md)** imports it into a definition, which then
  writes the bare name.

## The type and its key

**One word names both the abstract type and its wiring key.** In a signature, `Scalar` under
`#[use_type]` is the type. In a table, `Scalar` from the module `scalar_type_provider` is the key.
Import the short name only where a context is wired, so that no module has both. In a module that
needs both, name the key by its path, as `type scalar_type_provider::Scalar = f64;`.

A signature that takes the key for the type compiles, because the key is a type too. [Leave the
short name of a key to the
wiring](../guides/importing-abstract-types.md#leave-the-short-name-of-a-key-to-the-wiring) shows the
error that follows.

## Sharing a type

**All code of one context agrees on the type,** since each trait that imports `Scalar` means the
context's own. In the example above, shapes such as `Rectangle` and `Circle` do not declare a scalar
type. The context that calculates their areas supplies it, and one changed line changes it for every
shape.

[`HasErrorType`](../reference/components/has_error_type.md) is the most used abstract type. Every
fallible trait imports the same `Error`, so errors pass between components without a conversion. A
context binds it once, as `type Error = anyhow::Error;`, and [modular error
handling](modular-error-handling.md) builds on it.

Several contexts can share one set of choices. Register the types under a common prefix, and
[forward the prefix](../guides/namespaces-and-prefixes.md#sharing-abstract-types-under-a-prefix) in
each context to one [aggregate provider](aggregate-providers.md) that binds them.

A context can also [name its own abstract type in a field](../guides/abstract-types-in-fields.md).
Two cases of it fail to compile.

## Types by a tag

[`HasType<Tag>`](../reference/components/has_type.md) is an abstract type that is chosen by a tag,
without a trait for each type. A named trait reads better, and most code uses one.
