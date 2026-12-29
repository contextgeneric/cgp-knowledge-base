# `#[derive(FromVariant)]`

`#[derive(FromVariant)]` generates a constructor for each variant of an enum, which a type-level
tag selects.

## Purpose

The derive is the part of [`#[derive(CgpData)]`](derive_cgp_data.md) that builds an enum. Take it
alone for an enum that is only a target, such as that of an [upcast](../traits/cast.md).
[`FromVariant`](../traits/from_variant.md) says when code needs the trait, and how a call names
its variant.

## Syntax

The derive takes no arguments. A struct is refused with ``expected `enum` ``:

```rust
use cgp::prelude::*;

#[derive(FromVariant)]
pub enum Shape {
    Circle(Circle),
    Closed,
}
```

[`CgpData`](derive_cgp_data.md#syntax) has the tags and the rule that a variant holds one unnamed
field or none.

## Expansion

Each variant has one impl. There is no partial type, so this derive takes some enums that the
extractor [refuses](derive_cgp_data.md#known-issues), such as one with explicit discriminants or a
`Drop` impl:

```rust
impl FromVariant<Symbol!("Circle")> for Shape {
    type Value = Circle;

    fn from_variant(
        _tag: PhantomData<Symbol!("Circle")>,
        __value__: <Self as FromVariant<Symbol!("Circle")>>::Value,
    ) -> Self {
        Self::Circle(__value__)
    }
}

impl FromVariant<Symbol!("Closed")> for Shape {
    type Value = Nil;

    fn from_variant(
        _tag: PhantomData<Symbol!("Closed")>,
        _: <Self as FromVariant<Symbol!("Closed")>>::Value,
    ) -> Self {
        Self::Closed {}
    }
}
```

A variant without fields has the payload [`Nil`](../macros/product.md), whether it is written
`Closed`, `Closed()`, or `Closed {}`.
