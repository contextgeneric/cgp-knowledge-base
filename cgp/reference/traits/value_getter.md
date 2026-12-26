# `ValueGetter`

`ValueGetter<Context, Tag>` reads a field by value through a getter provider. It is the trait
behind `CopyField` and `CloneField`, and the bound an owned `#[implicit(GetterType)]` argument
generates.

## Purpose

A [`FieldGetter`](has_field.md) borrows a field, which serves `&T` arguments and borrowed getters.
An owned implicit argument needs a value instead, and a getter that produces that value must say how
it does so: copying, cloning, or reading a nested field first. `ValueGetter` gives owned getter
providers one trait to implement, so `#[implicit(GetterType)]` names the provider directly and the
macro states a bound on the chosen provider.

`ValueGetter` is a plain trait, not a component, as `FieldGetter` is. The argument names its getter
type itself, so the wiring never looks it up. The trait lives in `cgp::core::field::traits` beside
`FieldGetter`; its providers `CopyField` and `CloneField` live in `cgp::core::field::impls`, and
none of them is in `cgp::prelude`.

## Definition

```rust
pub trait ValueGetter<Context, Tag> {
    type Value;

    fn get_value(context: &Context, _tag: PhantomData<Tag>) -> Self::Value;
}
```

`get_value` takes `&Context` without a lifetime parameter, so a `ValueGetter`'s value cannot borrow
from the context. It serves owned values, `'static` or not. `Tag` is the argument's field name as a
[`Symbol!`](../macros/symbol.md); a provider such as [`CopyField`](../providers/copy_field.md) or
[`CloneField`](../providers/clone_field.md) defaults its inner `FieldGetter` to
[`UseContext`](../providers/use_context.md), which reads that tag. A provider built on
[`UseField`](../providers/use_field.md) or [`ChainGetters`](../providers/chain_getters.md) ignores
the tag and reads its own path.

## Behavior

A bare owned `#[implicit] x: T` argument defaults to [`CopyField`](../providers/copy_field.md), so
it generates a `CopyField: ValueGetter<Self, Symbol!("x"), Value = T>` predicate. The provider
requires `T: Copy`. The bound is checked on the context's concrete field type where the function is
used, so an abstract type declared only `Clone` still works when a context wires it to a `Copy` type.

A named getter replaces the default. `#[implicit(CloneField)] x: T` generates a
`CloneField: ValueGetter<Self, Symbol!("x"), Value = T>` predicate, and
`#[implicit(CopyField<ChainGetters<...>>)] x: T` copies a nested field. An owned argument with a
getter has no conversion applied; the getter returns the argument's declared type.

An argument that reads from [another argument](../attributes/implicit.md#sources) gives that
argument's type as the `Context`. `#[implicit(CloneField in request)] x: T` with `request: &Request`
generates `CloneField: ValueGetter<Request, Symbol!("x"), Value = T>`.

A `&T` argument with a getter uses [`FieldGetter`](has_field.md) instead, borrowing the value with
no conversion. The [`#[implicit]`](../attributes/implicit.md) document gives the full table and the
forms that cannot name a getter.

## Examples

A bare owned argument copies its field through `CopyField`:

```rust
use cgp::prelude::*;

#[cgp_fn]
pub fn rectangle_area(&self, #[implicit] width: f64, #[implicit] height: f64) -> f64 {
    width * height
}
```

An argument that owns a non-`Copy` value names `CloneField`:

```rust
use cgp::core::field::impls::CloneField;
use cgp::prelude::*;

#[cgp_fn]
pub fn greeting(&self, #[implicit(CloneField)] name: String) -> String {
    format!("Hello, {name}!")
}

#[derive(HasField)]
pub struct Person {
    pub name: String,
}

fn call(person: &Person) {
    println!("{}", person.greeting());
}
```

`Person` has a `String` field, so `CloneField`'s `ValueGetter` impl applies through its default
`UseContext` inner getter.

## Related constructs

- [`#[implicit]`](../attributes/implicit.md): the attribute whose owned arguments use
  `ValueGetter`, with the getter table and rejections.
- [`CopyField`](../providers/copy_field.md): the default getter for bare owned arguments.
- [`CloneField`](../providers/clone_field.md): the owned getter that clones through an inner
  `FieldGetter`.
- [`HasField` and `FieldGetter`](has_field.md): the borrowed field-access traits that owned getters
  build on.
- [`#[cgp_auto_getter]`](../macros/cgp_auto_getter.md) and [`#[cgp_getter]`](../macros/cgp_getter.md):
  getter traits, whose owned returns copy through `copy_value` rather than using `ValueGetter`.
- [`ChainGetters`](../providers/chain_getters.md) and [`UseField`](../providers/use_field.md): inner
  getters composed under `CopyField` or `CloneField`.

## Source

- The trait is in
  [crates/core/cgp-field/src/traits/value_getter.rs](https://github.com/contextgeneric/cgp/blob/main/crates/core/cgp-field/src/traits/value_getter.rs),
  re-exported through `cgp::core::field::traits` and re-exported for generated code from
  `cgp::macro_prelude`.
- The copy helper is in
  [crates/core/cgp-field/src/functions/copy_value.rs](https://github.com/contextgeneric/cgp/blob/main/crates/core/cgp-field/src/functions/copy_value.rs).
- The implicit-read decision that generates the bounds is in
  [crates/macros/cgp-macro-core/src/types/implicits/read.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/implicits/read.rs),
  documented in [implementation/entrypoints/cgp_fn.md](../../implementation/entrypoints/cgp_fn.md).

## Public pages derived from this document

The public reference is organized one page per named construct, so this document feeds
[`value_getter`](https://contextgeneric.dev/docs/reference/traits/field-access/value_getter). A
change here is propagated to it, per the
[synchronization rule](../../../AGENTS.md#the-synchronization-rule).
