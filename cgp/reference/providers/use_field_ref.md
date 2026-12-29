# `UseFieldRef`

`UseFieldRef<Tag, Value>` reads the field which `Tag` names, and lends it as a `&Value` through
`AsRef`.

## Purpose

The provider serves a getter that returns `&T` where the context stores something else that lends
a `T`, such as a wrapper:

```rust
use cgp::core::field::impls::WithFieldRef;
use cgp::prelude::*;

pub struct Config {
    pub port: u16,
}

pub struct StoredConfig(pub Config);

impl AsRef<Config> for StoredConfig {
    fn as_ref(&self) -> &Config {
        &self.0
    }
}

#[cgp_getter]
pub trait HasConfig {
    fn config(&self) -> &Config;
}

#[derive(HasField)]
pub struct App {
    pub config: StoredConfig,
}

delegate_components! {
    App {
        ConfigGetterComponent: WithFieldRef<Symbol!("config"), Config>,
    }
}
```

The getter macros convert the common borrows themselves, so a getter that returns `&str`, `&[T]`,
or `Option<&T>` takes [`UseField`](use_field.md).

## Definition

Both names come from `cgp::core::field::impls`:

```rust
pub struct UseFieldRef<Tag, Value>(pub PhantomData<(Tag, Value)>);

pub type WithFieldRef<Tag, Value> = WithProvider<UseFieldRef<Tag, Value>>;
```

## Behavior

The provider implements [`FieldGetter`](../traits/has_field.md), and `MutFieldGetter` for a field
that also has `AsMut<Value>`:

```rust
impl<Context, OutTag, Tag, Value> FieldGetter<Context, OutTag> for UseFieldRef<Tag, Value>
where
    Context: HasField<Tag, Value: AsRef<Value>>,
    Tag: 'static,
{
    type Value = Value;

    fn get_field(context: &Context, _tag: PhantomData<OutTag>) -> &Value {
        context.get_field(PhantomData).as_ref()
    }
}
```

- **Wire it as `WithFieldRef`.** [`#[cgp_getter]`](../macros/cgp_getter.md) generates no impl for
  the bare `UseFieldRef`, which fails at the check with an `E0277`. An
  [`#[implicit]`](../attributes/implicit.md#getters) argument and a step of
  [`ChainGetters`](chain_getters.md) take it bare.
- **The field may hold a borrow.** Only the tag has the bound `'static`, which every `Symbol!`
  meets. Code that is generic over the tag repeats it, or fails with an `E0310`.

## Known limitations

- **`Value` cannot be a `str` or another unsized type.** `WithFieldRef<Symbol!("name"), str>`
  fails with an `E0277`, since the `Value` of a `FieldGetter` is a field's type, which has a size.
  Use `UseField` over a `String`. A redesign would relax the bound on `HasField` and
  `FieldGetter`.
