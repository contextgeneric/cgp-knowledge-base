# `CloneField`

`CloneField<Getter = UseContext>` is a zero-sized provider that implements
[`ValueGetter`](../traits/value_getter.md) by cloning a field through an inner
[`FieldGetter`](../traits/has_field.md). It is the opt-in getter for an owned `#[implicit]` argument
whose type is `Clone` but not `Copy`.

## Purpose

Owned implicit reads copy by default through [`CopyField`](copy_field.md), so a `String`, `Vec<T>`,
or `Option<String>` field does not compile as a bare owned argument. `CloneField` is the explicit
opt-in when a clone is wanted: `#[implicit(CloneField)] name: String` generates a
`CloneField: ValueGetter<Self, Symbol!("name"), Value = String>` predicate and clones the field.

The provider wraps another getter for renamed and nested fields, as in
`CloneField<UseField<Symbol!("first_name")>>` or
`CloneField<ChainGetters<Product![UseField<Symbol!("config")>, UseField<Symbol!("host")>]>>`. The
inner getter defaults to [`UseContext`](use_context.md), which reads the field named by the
argument's tag.

## Definition

`CloneField` is defined in `cgp-field`, beside `CopyField` and the other field providers:

```rust
pub struct CloneField<Getter = UseContext>(pub PhantomData<Getter>);

impl<Context, Tag, Getter, Value> ValueGetter<Context, Tag> for CloneField<Getter>
where
    Getter: FieldGetter<Context, Tag, Value = Value>,
    Value: Clone,
{
    type Value = Value;

    fn get_value(context: &Context, tag: PhantomData<Tag>) -> Value {
        Getter::get_field(context, tag).clone()
    }
}
```

Neither `CloneField` nor its default is in `cgp::prelude`; import `CloneField` from
`cgp::core::field::impls` to name it in a getter argument. Generated code never names `CloneField`,
so it is not in `cgp::macro_prelude`.

## Behavior

A named getter applies no conversion beyond its own read: `#[implicit(CloneField)] x: T` binds the
cloned `T`, and the context's field keeps its value after the body changes the clone. The `Clone`
bound is checked through the provider's impl, so a non-`Clone` field fails at the call with the
unmet `ValueGetter` bound. A checked provider walks the chain through the inner `FieldGetter` to
the missing field.

A `&T` argument with a getter uses [`FieldGetter`](../traits/has_field.md) instead and borrows the
field without cloning. A bare [`#[implicit]`](../attributes/implicit.md) argument of a non-`Copy`
type does not use `CloneField` implicitly.

`#[implicit(CloneField in request)] x: T` clones the field `x` of the argument `request`, as
[Sources](../attributes/implicit.md#sources) describes.

## Examples

An owned `String` field is cloned when the argument names `CloneField`:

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

fn call(person: &Person) -> String {
    person.greeting()
}
```

A renamed field wraps `UseField`:

```rust
use cgp::core::field::impls::{CloneField, UseField};
use cgp::prelude::*;

#[cgp_fn]
pub fn first_greeting(
    &self,
    #[implicit(CloneField<UseField<Symbol!("first_name")>>)] name: String,
) -> String {
    format!("Hello, {name}!")
}
```

## Related constructs

- [`ValueGetter`](../traits/value_getter.md): the trait `CloneField` implements.
- [`CopyField`](copy_field.md): the default provider that copies a `Copy` value.
- [`UseContext`](use_context.md), [`UseField`](use_field.md), and [`ChainGetters`](chain_getters.md):
  inner field getters that supply the borrowed field.
- [`HasField` and `FieldGetter`](../traits/has_field.md): the borrowed field-access traits.
- [`#[implicit]`](../attributes/implicit.md): the attribute whose owned arguments accept a named
  getter such as `CloneField`.

## Source

- The `CloneField` struct and its `ValueGetter` impl are in
  [crates/core/cgp-field/src/impls/clone_field.rs](https://github.com/contextgeneric/cgp/blob/main/crates/core/cgp-field/src/impls/clone_field.rs).
- The implicit-read decision that names a getter is in
  [crates/macros/cgp-macro-core/src/types/implicits/read.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/implicits/read.rs).

## Public pages derived from this document

The public reference is organized one page per named construct, so this document feeds
[`clone_field`](https://contextgeneric.dev/docs/reference/providers/clone_field). A change here is
propagated to it, per the
[synchronization rule](../../../AGENTS.md#the-synchronization-rule).
