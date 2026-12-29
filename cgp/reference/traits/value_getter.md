# `ValueGetter`, `CopyField`, `CloneField`

`ValueGetter<Context, Tag>` reads a field by value. An owned
[`#[implicit]`](../attributes/implicit.md) argument reads its field through it: with the provider
`CopyField` by default, and with `CloneField` where the argument names it.

## Purpose

A [`FieldGetter`](has_field.md) borrows a field, which serves an argument such as `&T`. An owned
argument needs a value, and the way it is made should be visible at the argument. A bare
`#[implicit] width: f64` therefore copies the field, and does not compile for a type that is not
`Copy`. A clone has to be named, as in `#[implicit(CloneField)] name: String`. Where the body only
reads the field, a borrow such as `&str` or `&[T]` needs neither.

`ValueGetter` is a plain trait, and not a component. The argument names its getter itself, so the
wiring of the context has no part in the choice.

## Definition

The trait has one method, and each provider implements it on top of an inner `Getter`:

```rust
pub trait ValueGetter<Context, Tag> {
    type Value;

    fn get_value(context: &Context, _tag: PhantomData<Tag>) -> Self::Value;
}

pub struct CopyField<Getter = UseContext>(pub PhantomData<Getter>);

impl<Context, Tag, Getter, Value> ValueGetter<Context, Tag> for CopyField<Getter>
where
    Getter: FieldGetter<Context, Tag, Value = Value>,
    Value: Copy,
{ /* copies the field */ }

pub struct CloneField<Getter = UseContext>(pub PhantomData<Getter>);

impl<Context, Tag, Getter, Value> ValueGetter<Context, Tag> for CloneField<Getter>
where
    Getter: FieldGetter<Context, Tag, Value = Value>,
    Value: Clone,
{ /* clones the field */ }
```

None of the three is in the prelude. The trait comes from `cgp::core::field::traits`, and the
providers from `cgp::core::field::impls`. A bare argument needs no import.

## Behavior

The macro removes the argument from the signature, and puts a bound on the getter into the impl:

| Argument | Bound |
| --- | --- |
| `#[implicit] x: T` | `CopyField: ValueGetter<Self, Symbol!("x"), Value = T>` |
| `#[implicit(CloneField)] x: T` | `CloneField: ValueGetter<Self, Symbol!("x"), Value = T>` |
| `#[implicit(CloneField in request)] x: T`, after `request: &Request` | `CloneField: ValueGetter<Request, Symbol!("x"), Value = T>` |

The getter returns the declared type of the argument, without a conversion. A `&T` argument with a
getter uses [`FieldGetter`](has_field.md) instead. The reference on `#[implicit]` has
[every form](../attributes/implicit.md#getters).

**The inner getter decides which field is read.** The default,
[`UseContext`](../providers/use_context.md), reads the field with the name of the argument.
[`UseField`](../providers/use_field.md) reads one of another name, and
[`ChainGetters`](../providers/chain_getters.md) one inside another field, as the
[examples](#examples) show.

**`Copy` and `Clone` are checked where the function is used,** on the type that the field has in the
context. An abstract type that is declared only `Clone` can therefore be copied in a context that
sets it to `f64`. For a field that is not `Copy`, a call of the function fails with an `E0599` that
lists the bound on `ValueGetter`, and a check with an `E0277`,
``the trait bound `String: Copy` is not satisfied``. `cargo cgp check` reports both at the field, as
``[CGP-E131] the field `name` of `Person` is read by value, and `String` is not `Copy` ``.

A getter of your own implements `ValueGetter`, and can also compute its value. The owned return of a
[getter trait](../macros/cgp_auto_getter.md) does not use the trait: it copies the field.

## Examples

The three functions copy a field, clone one, and copy a field inside another:

```rust
use cgp::core::field::impls::{ChainGetters, CloneField, CopyField, UseField};
use cgp::prelude::*;

#[cgp_fn]
pub fn rectangle_area(&self, #[implicit] width: f64, #[implicit] height: f64) -> f64 {
    width * height
}

#[cgp_fn]
pub fn title(&self, #[implicit(CloneField<UseField<Symbol!("name")>>)] title: String) -> String {
    title
}

type ConfigScale = ChainGetters<Product![
    UseField<Symbol!("config")>,
    UseField<Symbol!("scale_factor")>,
]>;

#[cgp_fn]
pub fn scale_factor(&self, #[implicit(CopyField<ConfigScale>)] scale_factor: f64) -> f64 {
    scale_factor
}

#[derive(HasField)]
pub struct Config {
    pub scale_factor: f64,
}

#[derive(HasField)]
pub struct Rectangle {
    pub name: String,
    pub width: f64,
    pub height: f64,
    pub config: Config,
}
```

A `Rectangle` has all three methods, as `rectangle.title()`.

## Known limitations

- **A value cannot borrow from the context.** A getter cannot return a `Cow<'a, str>` or an
  `Option<&'a T>` over a field, since `get_value` takes `&Context` without a lifetime that `Value`
  could name. Take a borrowed argument, as `&str` or `Option<&T>`, which the macro converts itself,
  or a `&T` through a [`FieldGetter`](has_field.md). A lifetime on the trait would allow such
  values, and each bound on `ValueGetter` would then have to name it.
