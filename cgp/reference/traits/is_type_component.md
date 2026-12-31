# `IsTypeComponent`

`IsTypeComponent` is the marker trait of the key of an abstract type. A
[`type` statement](../macros/delegate_components.md#binding-an-abstract-type-with-type) in a wiring
table accepts only a key that implements it.

## Purpose

A `type` statement binds its key to [`UseType`](../providers/use_type.md), which provides abstract
types alone. Its left side is a short name such as `Error`, and a module often has another type of
that name in scope. Without the marker, the wrong type would become a key of the table, and the
context would still lack its error type. The error would then appear at a use, far from the import.
With it, the compiler refuses the name in the statement.

## Definition

The trait is empty, and its attribute gives the text of the error. The type `TypeKey` requires the
trait of its parameter:

```rust
#[diagnostic::on_unimplemented(
    message = "`{Self}` is not the key of an abstract type",
    label = "expected a key that `#[cgp_type]` generates"
)]
pub trait IsTypeComponent {}

pub struct TypeKey<K: IsTypeComponent>(pub PhantomData<K>);
```

Both come from `cgp::core::component`, and are not in the prelude.

## Behavior

A key `K` that implements the trait promises that `UseType<T>` provides `K`, for every `T` that
meets the bound of the abstract type. Nothing checks the promise. These keys have the marker:

- **Each key of [`#[cgp_type]`](../macros/cgp_type.md),** for which the macro writes the impl.
- **`TypeProviderComponent`,** the key of [`HasType`](../components/has_type.md), for which
  `cgp-type` writes it by hand.
- **A key that you mark yourself,** as the example below does.

The statement requires the marker by [a bound on its first
impl](../macros/delegate_components.md#expansion), `TypeKey<K>: Sized`. A plain
`K: IsTypeComponent` would miss a wrong key that names a parameter of the impl, as `Other<T>` in
`type <T> Other<T> = Vec<T>;`, since Rust does not check such a bound. An entry with `:` does not
require the marker.

## Examples

A trait that `#[cgp_type]` does not take can still be a component whose provider trait has an impl
for `UseType`. With the marker, a `type` statement binds it, by its full key:

```rust
use cgp::core::component::IsTypeComponent;
use cgp::prelude::*;

#[cgp_component(TextTypeProvider)]
pub trait HasTextType {
    type Text;

    const NAME: &str = "text";
}

#[cgp_provider]
impl<Context, Type> TextTypeProvider<Context> for UseType<Type> {
    type Text = Type;
}

impl IsTypeComponent for TextTypeProviderComponent {}

pub struct App;

delegate_components! {
    App {
        type TextTypeProviderComponent = String;
    }
}
```
