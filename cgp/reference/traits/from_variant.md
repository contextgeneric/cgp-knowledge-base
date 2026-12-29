# `FromVariant`

`FromVariant<Tag>` builds an enum from the payload of the variant that `Tag` names.

## Purpose

`Shape::Circle(circle)` names the enum and the variant. Code that is generic over either cannot
write it. With `FromVariant`, the variant is a type parameter, so one function builds whichever
variant its caller asks for. The trait is the opposite of [`ExtractField`](extract_field.md). It
is also all that an [upcast](cast.md) needs of its target.

[`#[derive(FromVariant)]`](../derives/derive_from_variant.md) implements it for an enum, and so
does [`#[derive(CgpData)]`](../derives/derive_cgp_data.md). The derives are in the prelude. The
trait comes from `cgp::core::field::traits`.

## Definition

```rust
pub trait FromVariant<Tag> {
    type Value;
    fn from_variant(_tag: PhantomData<Tag>, value: Self::Value) -> Self;
}
```

`Tag` is the [`Symbol!`](../macros/symbol.md) of the variant's name, and `Value` its payload. A
variant without fields has the payload [`Nil`](../macros/product.md).

## The tag of a call

**Write the tag when the enum has two variants or more.** rustc does not choose the variant by the
type of the payload, so `Shape::from_variant(PhantomData, circle)` fails with `E0283`, "type
annotations needed". An enum with one variant needs no tag.

A tag has to match the variant's name exactly. `Symbol!("circle")` is no variant of `Shape`, and
gives an unmet bound on `FromVariant`
([its error class](../../errors/data/extensible-data.md#casts-between-enums-that-do-not-match)).

## Examples

```rust
use cgp::core::field::traits::FromVariant;
use cgp::prelude::*;

pub struct Circle {
    pub radius: f64,
}

#[derive(FromVariant)]
pub enum Shape {
    Circle(Circle),
    Empty,
}

fn build<Enum, Tag>(value: Enum::Value) -> Enum
where
    Enum: FromVariant<Tag>,
{
    Enum::from_variant(PhantomData, value)
}

fn unit_circle() -> Shape {
    build::<Shape, Symbol!("Circle")>(Circle { radius: 1.0 })
}
```

`build` knows neither the enum nor the variant. Where both are known, write the constructor. The
[expression interpreter](../../../examples/expression-interpreter.md) builds a small enum of its
own and widens it into the target with an upcast.
