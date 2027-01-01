# Abstract types

An abstract type is a type that generic code names and each context chooses. It is the associated
type of a trait, as `Scalar` in `trait HasScalarType { type Scalar; }`. One provider then works with
`f64` in one context and with a fixed-point type in another.

## A type that the context decides

**An abstract type does not pass through signatures.** A generic parameter is an input that the
caller supplies, so every function that only passes a value on has to declare it and repeat its
bounds. An associated type is an output that the context determines, so code names it where it needs
it, and nowhere else. Operations over a scalar, an error, and a runtime would carry `<Scalar, E, R>`
with their bounds at every layer. With abstract types, a layer that does not use a scalar never
mentions one. The count of things that a context decides can grow, and the signatures stay.

This is [an impl-side dependency](impl-side-dependencies.md#type-dependencies) on a type. A getter
lets a context supply a value, and an abstract type lets it supply a type. [Naming a type
dependency](../guides/naming-a-type-dependency.md) compares it with a parameter and with a type that
is inferred from a field.

**It is plain Rust underneath.** A context can write `impl HasScalarType for App { type Scalar =
f64; }`, and generic code can use `Context: HasScalarType` and `Context::Scalar`. CGP adds short
forms for the three steps below.

## Declaring, binding, and importing

Each step has a construct of its own:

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
  binds it in a context's table. The statement needs no provider of yours, since it wires the key to
  the general [`UseType<f64>`](../reference/providers/use_type.md). Like all wiring, it is checked
  where the type is used, or by a [`check_components!`](../reference/macros/check_components.md)
  block.
- **[`#[use_type]`](../reference/attributes/use_type.md)** imports it into a definition, which then
  writes the bare name.

## The type and its key

**One word names two things.** `Scalar` under `#[use_type]` is the abstract type, in a signature.
`Scalar` from the module `scalar_type_provider` is the wiring key, in a table. They never meet when
the short name is imported only where a context is wired. In a module that has both, name the key by
its path, as `type scalar_type_provider::Scalar = f64;`.

The mix-up compiles at first: a trait whose signature takes the key for the type is a valid trait.
[Leave the short name of a key to the
wiring](../guides/importing-abstract-types.md#leave-the-short-name-of-a-key-to-the-wiring) shows how
the mistake comes out.

## Sharing a type

**All code of one context agrees on the type,** since each trait that imports `Scalar` means the
context's own. In the example above, `Rectangle` and `Circle` need no scalar type of their own, and
need not agree on one. The context that calculates their areas supplies it, and one changed line
changes it for every shape.

[`HasErrorType`](../reference/components/has_error_type.md) is the most used case. Every fallible
trait imports the same `Error`, so errors pass between components without a conversion. A context
binds it once, as `type Error = anyhow::Error;`, and [modular error
handling](modular-error-handling.md) builds on it.

Contexts that make the same choices share them too. The types are registered under a common prefix,
and each context [forwards the
prefix](../guides/namespaces-and-prefixes.md#sharing-abstract-types-under-a-prefix) to one bundle
that binds them.

A context can also [name its own abstract type in a field](../guides/abstract-types-in-fields.md),
where two cases overflow in the compiler.

## Types by a tag

[`HasType<Tag>`](../reference/components/has_type.md) is an abstract type that is chosen by a tag,
without a trait for each type. A named trait reads better, and most code uses one.
