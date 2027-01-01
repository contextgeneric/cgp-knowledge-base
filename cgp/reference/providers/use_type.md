# `UseType` (provider)

`UseType<Type>` is a zero-sized provider that supplies a concrete `Type` as the value of an abstract
CGP type, so a context fixes an abstract type through wiring alone.

This document covers the provider, the struct `UseType<Type>(PhantomData<Type>)`. The [`#[use_type]`
attribute](../attributes/use_type.md) is a different construct: it rewrites bare type names inside a
definition and adds the owning trait as a bound. The attribute refers to an abstract type; the
provider chooses the concrete type behind it.

## Purpose

`UseType` is the one provider behind every choice of a concrete type, so that no provider has to be
written for each. A table seldom names it, because the statement
[`type Scalar = f64;`](../macros/delegate_components.md#binding-an-abstract-type-with-type) wires a
key to `UseType<f64>`. The name appears in these places:

- **In error messages,** as `String: Copy` "required for `UseType<String>`", when a type misses the
  bound of the abstract type.
- **In an entry where a `type` statement cannot stand,** as in the body of a `for` loop.
- **In older code,** as the entry `ScalarTypeProviderComponent: UseType<f64>`.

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

The first impl ignores the tag, so one entry with `UseType<f64>` resolves `HasType<Tag>` to `f64`
for every `Tag`. The statement `type Scalar = f64;` expands to the entry
`ScalarTypeProviderComponent: UseType<f64>`, with [a bound on the
key](../macros/delegate_components.md#expansion).

A bound on the associated type, such as `type Scalar: Copy`, is copied into the generated impl's
`where` clause. Wiring is lazy, so an unsatisfied bound is not reported where the entry is
written: `type Scalar = String;` compiles until something requires the context's `HasScalarType`,
or until a [`check_components!`](../macros/check_components.md) block checks the component, which
reports ``error[E0277]: the trait bound `String: Copy` is not satisfied`` with the note
``required for `cgp::prelude::UseType<String>` to implement `IsProviderFor<ScalarTypeProviderComponent, App>` ``.

`WithType<T>` reaches the same result as `UseType<T>` by another route. The `WithProvider` impl that
`#[cgp_type]` generates accepts any `TypeProvider` for the component's key, and `UseType<T>` is one
through its built-in impl.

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
