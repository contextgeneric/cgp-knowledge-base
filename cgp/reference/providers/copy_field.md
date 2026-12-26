# `CopyField`

`CopyField<Getter = UseContext>` is a zero-sized provider that implements
[`ValueGetter`](../traits/value_getter.md) by copying a field through an inner
[`FieldGetter`](../traits/has_field.md). It is the default getter for a bare owned `#[implicit]`
argument.

## Purpose

An owned `#[implicit] width: f64` argument must produce an owned value without calling a hidden
`Clone::clone`. `CopyField` states the copy instead: its impl requires `Value: Copy` and calls the
`copy_value` helper, which dereferences the borrowed field without calling `Clone` or `Deref`.

Because `CopyField` checks `Copy` on the context's concrete field type at the use, an abstract type
declared only `Clone` still works when a context wires it to a `Copy` type such as `f64`. The
provider also wraps another getter when the field must be renamed or nested, as in
`CopyField<ChainGetters<Product![UseField<Symbol!("config")>, UseField<Symbol!("port")>]>>`.

## Definition

`CopyField` is defined in `cgp-field`, beside `CloneField` and the other field providers:

```rust
pub struct CopyField<Getter = UseContext>(pub PhantomData<Getter>);

impl<Context, Tag, Getter, Value> ValueGetter<Context, Tag> for CopyField<Getter>
where
    Getter: FieldGetter<Context, Tag, Value = Value>,
    Value: Copy,
{
    type Value = Value;

    fn get_value(context: &Context, tag: PhantomData<Tag>) -> Value {
        copy_value(Getter::get_field(context, tag))
    }
}
```

The inner getter defaults to [`UseContext`](use_context.md), which reads the field named by the
argument's tag. Neither `CopyField` nor its default is in `cgp::prelude`; import `CopyField` from
`cgp::core::field::impls` to name it in a getter argument. Generated code reaches it through
`cgp::macro_prelude`.

## Behavior

A bare owned `#[implicit] x: T` argument uses `CopyField` automatically and generates a
`CopyField: ValueGetter<Self, Symbol!("x"), Value = T>` predicate. Writing
`#[implicit(CopyField)] x: T` names the same provider explicitly, and
`#[implicit(CopyField<Getter>)]` names another inner getter. `#[implicit(in config)] x: T` copies
the field from the argument `config` in the same way, with the type of `config` in place of `Self`.

The `Copy` requirement is reported at the use rather than at the function's definition. A call to a
`#[cgp_fn]` reading a non-`Copy` field fails with `E0599` listing the unmet `ValueGetter` bound. A
checked provider's check reports the chain ending at `Copy`, with rustc's suggestion to derive it.
`cargo cgp check` states the cause at the read, as
``[CGP-E131] the field `name` of `App` is read by value, and `String` is not `Copy` ``, with a help
that borrows the field or, for a `Clone` type, clones it through `CloneField`. For a field of
another argument, the help keeps the attribute's `in`. A bare owned argument under `&mut self`
works, since `get_value(self, ...)` coerces `&mut Self` to `&Self`.

## Examples

A bare owned argument copies its `f64` fields through the default `CopyField`:

```rust
use cgp::prelude::*;

#[cgp_fn]
pub fn rectangle_area(&self, #[implicit] width: f64, #[implicit] height: f64) -> f64 {
    width * height
}

#[derive(HasField)]
pub struct Rectangle {
    pub width: f64,
    pub height: f64,
}

fn call(rect: &Rectangle) -> f64 {
    rect.rectangle_area()
}
```

A nested field uses `CopyField` around `ChainGetters`:

```rust
use cgp::core::field::impls::{ChainGetters, CopyField, UseField};
use cgp::prelude::*;

type ConfigPort = ChainGetters<Product![
    UseField<Symbol!("config")>,
    UseField<Symbol!("port")>,
]>;

#[cgp_fn]
pub fn port_of(&self, #[implicit(CopyField<ConfigPort>)] port: u16) -> u16 {
    port
}
```

For a non-`Copy` owned value, name [`CloneField`](clone_field.md) or take a borrow such as `&String`
or `&str`.

## Related constructs

- [`ValueGetter`](../traits/value_getter.md): the trait `CopyField` implements.
- [`CloneField`](clone_field.md): the sibling provider that clones a `Clone` value.
- [`UseContext`](use_context.md), [`UseField`](use_field.md), and [`ChainGetters`](chain_getters.md):
  inner field getters that supply the borrowed field.
- [`HasField` and `FieldGetter`](../traits/has_field.md): the borrowed field-access traits.
- [`#[implicit]`](../attributes/implicit.md): the attribute whose bare owned default uses
  `CopyField`.

## Source

- The `CopyField` struct and its `ValueGetter` impl are in
  [crates/core/cgp-field/src/impls/copy_field.rs](https://github.com/contextgeneric/cgp/blob/main/crates/core/cgp-field/src/impls/copy_field.rs).
- The `copy_value` helper is in
  [crates/core/cgp-field/src/functions/copy_value.rs](https://github.com/contextgeneric/cgp/blob/main/crates/core/cgp-field/src/functions/copy_value.rs).
- The implicit-read decision that selects `CopyField` for bare owned arguments is in
  [crates/macros/cgp-macro-core/src/types/implicits/read.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/implicits/read.rs).

## Public pages derived from this document

The public reference is organized one page per named construct, so this document feeds
[`copy_field`](https://contextgeneric.dev/docs/reference/providers/copy_field). A change here is
propagated to it, per the
[synchronization rule](../../../AGENTS.md#the-synchronization-rule).
