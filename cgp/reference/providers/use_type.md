# `UseType` (provider)

`UseType<Type>` is a zero-sized provider that supplies a concrete `Type` as the value of an abstract
CGP type, so a context fixes an abstract type through wiring alone.

This document covers the provider, the struct `UseType<Type>(PhantomData<Type>)`. The [`#[use_type]`
attribute](../attributes/use_type.md) is a different construct: it rewrites bare type names inside a
definition and adds the owning trait as a bound. The attribute refers to an abstract type; the
provider chooses the concrete type behind it.

## Purpose

`UseType` spares a context from writing a provider every time it fixes an abstract type. An abstract
type is a trait with one associated type, such as
`#[cgp_type] trait HasScalarType { type Scalar; }`. Without `UseType`, choosing `f64` for `Scalar`
would take a bespoke provider whose only content is `type Scalar = f64;`, repeated for every
abstract type and every choice.

`UseType<T>` captures that shape once. Wiring a context's type component to `UseType<f64>` sets
the abstract type to `f64` with no custom impl. A table writes this wiring as
[`type Scalar = f64;`](../macros/delegate_components.md#binding-an-abstract-type-with-type), and
seldom names the provider itself. It plays the role for types that [`UseField`](use_field.md)
plays for getters: a general provider parameterized by exactly what the context wants to supply.
Like every provider it holds no runtime data and exists only to be named in a delegation table.

## Definition

`UseType` is defined in `cgp-type`, with an alias for use through
[`WithProvider`](with_provider.md):

```rust
pub struct UseType<Type>(pub PhantomData<Type>);

pub type WithType<Type> = WithProvider<UseType<Type>>;
```

`UseType` is in the prelude. `WithType` is not, and is imported from `cgp::core::types`.

## Behavior

`UseType` answers two kinds of type component, through two impls of the same struct:

- **The built-in [`HasType`](../components/has_type.md) component.** `cgp-type` implements the
  provider trait `TypeProvider` for every context and every tag, with the struct's parameter as the
  type:

```rust
#[cgp_provider(TypeProviderComponent)]
impl<Context, Tag, Type> TypeProvider<Context, Tag> for UseType<Type> {
    type Type = Type;
}
```

- **Every [`#[cgp_type]`](../macros/cgp_type.md) component.** The macro generates [an impl of the
  component's own provider trait](../macros/cgp_type.md#expansion) for `UseType`.

The first impl ignores the tag, so a single `TypeProviderComponent: UseType<f64>` entry resolves
`HasType<Tag>` to `f64` for every `Tag`. The second makes
`ScalarTypeProviderComponent: UseType<f64>` set `Scalar = f64`. The statement `type Scalar = f64;`
expands to that entry, with [a bound on the key](../macros/delegate_components.md#expansion).

A bound on the associated type, such as `type Scalar: Copy`, is copied into the generated impl's
`where` clause. Wiring is lazy, so an unsatisfied bound is not reported where the entry is
written: `type Scalar = String;` compiles until something requires the context's `HasScalarType`,
or until a [`check_components!`](../macros/check_components.md) block checks the component, which
reports ``error[E0277]: the trait bound `String: Copy` is not satisfied`` with the note
``required for `cgp::prelude::UseType<String>` to implement `IsProviderFor<ScalarTypeProviderComponent, App>` ``.

[`UseDelegatedType`](use_delegated_type.md) looks the type up in a table instead, which serves
several components with one entry. `WithType<T>` reaches the same result as `UseType<T>` by another
route. The `WithProvider` impl that `#[cgp_type]` generates accepts any `TypeProvider` for the
component's key, and `UseType<T>` is one through its built-in impl.

## Examples

The [examples of `#[cgp_type]`](../macros/cgp_type.md#examples) bind a type with a `type`
statement and check it. The alias `WithType` gives the same binding in an entry, after
`use cgp::core::types::WithType;`:

```rust
#[cgp_type]
pub trait HasScalarType {
    type Scalar: Copy;
}

pub struct App;

delegate_components! {
    App {
        ScalarTypeProviderComponent: WithType<f64>,
    }
}
```
