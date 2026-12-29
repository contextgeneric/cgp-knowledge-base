# `ChainGetters`

`ChainGetters<Getters>` applies a list of field getters one after the other, and so reads a field
inside another field.

## Purpose

The provider lets a getter reach into a nested context. This one reads the `port` of the `config`
of an `App`:

```rust
use cgp::core::component::WithProvider;
use cgp::core::field::impls::{ChainGetters, UseField};
use cgp::prelude::*;

#[cgp_getter]
pub trait HasPort {
    fn port(&self) -> &u16;
}

#[derive(HasField)]
pub struct Config {
    pub port: u16,
}

#[derive(HasField)]
pub struct App {
    pub config: Config,
}

type ConfigPort = ChainGetters<Product![
    UseField<Symbol!("config")>,
    UseField<Symbol!("port")>,
]>;

delegate_components! {
    App {
        PortGetterComponent: WithProvider<ConfigPort>,
    }
}
```

An [`#[implicit]`](../attributes/implicit.md#getters) argument takes the chain bare for a borrow,
as `#[implicit(ConfigPort)] port: &u16`, and inside
[`CopyField` or `CloneField`](../traits/value_getter.md) for a value. When the body needs the
nested context too, implicit arguments that
[read from one another](../attributes/implicit.md#chains) reach the same field, and give each step
a name.

## Definition

The struct comes from `cgp::core::field::impls`:

```rust
pub struct ChainGetters<Getters>(pub PhantomData<Getters>);
```

`Getters` is a [`Product!`](../macros/product.md) list. Each getter reads from what the one before
it returned.

## Behavior

`ChainGetters` implements [`FieldGetter`](../traits/has_field.md), by recursion over the list:

```rust
impl<Context, Tag, Getter, RestGetters, ValueA, ValueB> FieldGetter<Context, Tag>
    for ChainGetters<Cons<Getter, RestGetters>>
where
    Getter: FieldMapper<Context, Tag, Value = ValueA>,
    ChainGetters<RestGetters>: FieldGetter<ValueA, Tag, Value = ValueB>,
{
    type Value = ValueB;

    fn get_field(context: &Context, tag: PhantomData<Tag>) -> &ValueB {
        Getter::map_field(context, tag, |value| {
            <ChainGetters<RestGetters>>::get_field(value, tag)
        })
    }
}
```

- **The steps** are any `FieldGetter`s, such as [`UseField`](use_field.md),
  [`UseFieldRef`](use_field_ref.md), or another chain. Every `'static` one has the `FieldMapper`
  that the impl asks for. An empty chain returns the context itself.
- **The wiring** needs [`WithProvider`](with_provider.md) around the chain. The bare chain fails
  at the check with an `E0277`, and `cargo cgp check` names the form to write.

## Known issues

- **A chain cannot write.** Severity: low. Confidence: confirmed. A `&mut self` getter that is
  wired to a chain fails with an `E0277` on `MutFieldGetter`, which `UseField` and `UseFieldRef`
  implement. The chain should implement it too. Write the getter by hand, as
  `&mut self.config.port`. A fix starts in `cgp-field/src/impls/chain.rs`, and has to find out
  whether `FieldMapper` needs a mutable counterpart.
