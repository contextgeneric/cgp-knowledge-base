# `UseField`

`UseField<Tag>` is the provider that reads the field which `Tag` names. The name of the field is
then a choice of the wiring, and not of the getter.

## Purpose

A getter such as `fn name(&self) -> &str` says what a context supplies, and `UseField` says where
the context keeps it:

```rust
use cgp::core::field::impls::UseField;
use cgp::prelude::*;

#[cgp_getter]
pub trait HasName {
    fn name(&self) -> &str;
}

#[derive(HasField)]
pub struct Person {
    pub first_name: String,
}

delegate_components! {
    Person {
        NameGetterComponent: UseField<Symbol!("first_name")>,
    }
}
```

An [`#[implicit]`](../attributes/implicit.md#getters) argument can name it too, and then reads a
field with another name than its own. A borrow takes `UseField` itself, and an owned value takes
it inside [`CopyField` or `CloneField`](../traits/value_getter.md):

```rust
#[cgp_fn]
pub fn greeting(
    &self,
    #[implicit(UseField<Symbol!("first_name")>)] name: &String,
) -> String {
    format!("Hello, {name}!")
}
```

## Definition

Both names come from `cgp::core::field::impls`:

```rust
pub struct UseField<Tag>(pub PhantomData<Tag>);

pub type WithField<Tag> = WithProvider<UseField<Tag>>;
```

`Tag` is a [`Symbol!`](../macros/symbol.md) for a named field, or an
[`Index<N>`](../types/index.md) for one of a tuple struct. A type of your own works for which the
context implements [`HasField`](../traits/has_field.md) by hand.

## Behavior

`UseField<Tag>` implements these traits, each through the context's `HasField<Tag>`:

- **The provider trait of a getter with one method,** which
  [`#[cgp_getter]`](../macros/cgp_getter.md#expansion) generates, with the conversion for the
  return type. A getter with several methods takes [`UseFields`](use_fields.md).
- **[`FieldGetter` and `MutFieldGetter`](../traits/has_field.md),** which lend the field as it is.
  Through them, it serves an implicit argument, a step of [`ChainGetters`](chain_getters.md), and
  [`WithProvider`](with_provider.md). They are asked under a tag of their own, which `UseField`
  ignores.
- **[`TypeProvider`](../components/has_type.md),** with the type of the field. A
  [`#[cgp_type]`](../macros/cgp_type.md) component takes it as `WithField<Symbol!("width")>`, and
  the bare `UseField` fails there with an `E0277`.
- **[`Computer`](../components/computer.md) and `AsyncComputer`,** which pass the call to the
  value in the field.

`UseField` chooses the field and not its type. A `&str` getter needs a `String` there, and a check
reports a field of another type with an `E0271`.
