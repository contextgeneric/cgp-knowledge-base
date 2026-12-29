# `#[derive(ExtractField)]`

`#[derive(ExtractField)]` generates the extractors of an enum: two partial enums, and the impls
that match them variant by variant.

## Purpose

The derive is the part of [`#[derive(CgpData)]`](derive_cgp_data.md) that takes an enum apart.
Take it alone for an enum that is matched and never cast or built by tag.
[The extractor's traits](../traits/extract_field.md) say how a match works. This document has the
generated code.

## Syntax

The derive takes no arguments. A struct is refused with ``expected `enum` ``:

```rust
use cgp::prelude::*;

#[derive(ExtractField)]
pub enum Shape {
    Circle(Circle),
    Rectangle(Rectangle),
}
```

[`CgpData`](derive_cgp_data.md#syntax) has the tags and the rule that a variant holds one unnamed
field or none. [Its known issues and limitations](derive_cgp_data.md#known-issues) say which enums
are refused.

## Expansion

Both partial enums are copies of the enum with a [marker](../traits/map_type.md) for each variant.
`IsPresent` keeps the payload. `IsVoid` puts the empty type
[`Void`](../macros/sum.md#the-end-of-a-sum) in its place, so the variant cannot occur. The
borrowed one also has a lifetime, and `__R__` says whether its references are shared (`IsRef`) or
mutable (`IsMut`):

```rust
/// The partial extractor for [`Shape`].
pub enum __PartialShape<__F0__: MapType, __F1__: MapType> {
    Circle(<__F0__ as MapType>::Map<Circle>),
    Rectangle(<__F1__ as MapType>::Map<Rectangle>),
}

/// The borrowed partial extractor for [`Shape`].
pub enum __PartialRefShape<'__a__, __R__: MapTypeRef, __F0__: MapType, __F1__: MapType> {
    Circle(<__F0__ as MapType>::Map<<__R__ as MapTypeRef>::Map<'__a__, Circle>>),
    Rectangle(<__F1__ as MapType>::Map<<__R__ as MapTypeRef>::Map<'__a__, Rectangle>>),
}
```

They have the visibility of the enum. The attributes of the enum stay behind. Each variant keeps
only its documentation. Both enums implement `PartialData` with `Target = Shape`.

A match starts with every variant possible:

```rust
impl HasExtractor for Shape {
    type Extractor = __PartialShape<IsPresent, IsPresent>;

    fn to_extractor(self) -> <Self as HasExtractor>::Extractor {
        match self {
            Self::Circle(__value__) => __PartialShape::Circle(__value__),
            Self::Rectangle(__value__) => __PartialShape::Rectangle(__value__),
        }
    }

    fn from_extractor(__extractor__: <Self as HasExtractor>::Extractor) -> Self {
        match __extractor__ {
            __PartialShape::Circle(__value__) => Self::Circle(__value__),
            __PartialShape::Rectangle(__value__) => Self::Rectangle(__value__),
        }
    }
}

impl HasExtractorRef for Shape {
    type ExtractorRef<'__a__> = __PartialRefShape<'__a__, IsRef, IsPresent, IsPresent>
    where
        Self: '__a__;

    fn extractor_ref<'__a__>(&'__a__ self) -> <Self as HasExtractorRef>::ExtractorRef<'__a__> {
        match self {
            Self::Circle(__value__) => __PartialRefShape::Circle(__value__),
            Self::Rectangle(__value__) => __PartialRefShape::Rectangle(__value__),
        }
    }
}
```

`HasExtractorMut` is the same with `&'__a__ mut self` and `IsMut`.

Each variant has an `ExtractField` impl on both partial enums, for the marker `IsPresent` alone. A
miss gives the same enum with that marker at `IsVoid`:

```rust
impl<__F1__: MapType> ExtractField<Symbol!("Circle")> for __PartialShape<IsPresent, __F1__> {
    type Value = Circle;
    type Remainder = __PartialShape<IsVoid, __F1__>;

    fn extract_field(
        self,
        _tag: PhantomData<Symbol!("Circle")>,
    ) -> ::core::result::Result<
        <Self as ExtractField<Symbol!("Circle")>>::Value,
        <Self as ExtractField<Symbol!("Circle")>>::Remainder,
    > {
        match self {
            __PartialShape::Circle(__value__) => ::core::result::Result::Ok(__value__),
            __PartialShape::Rectangle(__value__) => {
                ::core::result::Result::Err(__PartialShape::Rectangle(__value__))
            }
        }
    }
}
```

With every marker at `IsVoid`, the enum has no value, and `FinalizeExtract` ends the match:

```rust
impl FinalizeExtract for __PartialShape<IsVoid, IsVoid> {
    fn finalize_extract<__T__>(self) -> __T__ {
        match self {}
    }
}
```

The borrowed enum has the same impl. The extractors do not use the enum's wiring, which
[`CgpData` and `CgpVariant`](derive_cgp_data.md#wiring-of-partial-types) add.

### A variant without fields

Such a variant has the payload [`Nil`](../macros/product.md). For
`Status { Active(u64), Closed }`, the accessors write it as follows:

| Accessor | Arm |
| --- | --- |
| `to_extractor` | `Self::Closed { .. } => __PartialStatus::Closed(Nil)` |
| `from_extractor` | `__PartialStatus::Closed(_) => Self::Closed {}` |
| `extractor_ref` | `Self::Closed { .. } => __PartialRefStatus::Closed(&Nil)` |
| `extractor_mut` | `Self::Closed { .. } => __PartialRefStatus::Closed(Box::leak(Box::new(Nil)))` |

A borrowed payload is therefore a reference for every variant. Nothing is allocated, since `Nil`
has no size. `Box` is the one name that the expansion takes from the author's module, which
matters in [a `no_std` crate](derive_cgp_data.md#known-limitations).
