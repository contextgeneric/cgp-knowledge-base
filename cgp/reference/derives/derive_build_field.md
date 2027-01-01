# `#[derive(BuildField)]`

`#[derive(BuildField)]` generates the builder of a struct: a partial record, and the impls that
build it field by field.

## Purpose

The derive is the part of [`#[derive(CgpData)]`](derive_cgp_data.md) that constructs a struct.
Take it alone for a struct that is built and never read as a shape, such as the target of a
[`build_from`](../traits/cast.md). [The builder's traits](../traits/has_builder.md) say how a
build works. This document has the generated code.

## Syntax

The derive takes no arguments. An enum is refused with ``expected `struct` ``:

```rust
use cgp::prelude::*;

#[derive(BuildField)]
pub struct Person {
    pub first_name: String,
    pub last_name: String,
}
```

[`CgpData`](derive_cgp_data.md#syntax) has the tags of the fields, and
[its known issues and limitations](derive_cgp_data.md#known-issues) say which structs are refused.

## Expansion

The partial record is a copy of the struct with a [marker](../traits/map_type.md) for each field.
`IsPresent` stores the value, `IsNothing` stores `()`, and `IsOptional`, of the
[optional builder](../traits/optional_fields.md), stores an `Option`:

```rust
/// The partial builder for [`Person`].
pub struct __PartialPerson<__F0__: MapType, __F1__: MapType> {
    pub first_name: <__F0__ as MapType>::Map<String>,
    pub last_name: <__F1__ as MapType>::Map<String>,
}
```

It has the visibility of the struct, and each field keeps its own. The attributes of the struct
stay behind. Each field keeps only its documentation.

A build starts empty or from a value, and ends when every marker is `IsPresent`:

```rust
impl HasBuilder for Person {
    type Builder = __PartialPerson<IsNothing, IsNothing>;

    fn builder() -> Self::Builder {
        __PartialPerson { first_name: (), last_name: () }
    }
}

impl IntoBuilder for Person {
    type Builder = __PartialPerson<IsPresent, IsPresent>;

    fn into_builder(self) -> Self::Builder {
        __PartialPerson { first_name: self.first_name, last_name: self.last_name }
    }
}

impl<__F0__: MapType, __F1__: MapType> PartialData for __PartialPerson<__F0__, __F1__> {
    type Target = Person;
}

impl FinalizeBuild for __PartialPerson<IsPresent, IsPresent> {
    fn finalize_build(self) -> Self::Target {
        Person { first_name: self.first_name, last_name: self.last_name }
    }
}
```

Each field has an `UpdateField` impl, which moves it from one marker to another:

```rust
impl<__M1__: MapType, __M2__: MapType, __F1__: MapType>
    UpdateField<Symbol!("first_name"), __M2__> for __PartialPerson<__M1__, __F1__>
{
    type Value = String;
    type Mapper = __M1__;
    type Output = __PartialPerson<__M2__, __F1__>;

    fn update_field(
        self,
        _tag: PhantomData<Symbol!("first_name")>,
        __value__: __M2__::Map<Self::Value>,
    ) -> (__M1__::Map<Self::Value>, Self::Output) {
        (
            self.first_name,
            __PartialPerson { first_name: __value__, last_name: self.last_name },
        )
    }
}
```

`BuildField` and `TakeField` are blanket impls over it, so the derive does not emit them.

Each field also has a [`HasField`](../traits/has_field.md) impl on the partial record, for the
marker `IsPresent` alone. A later step of a build can therefore read what an earlier one set:

```rust
impl<__F1__: MapType> HasField<Symbol!("first_name")> for __PartialPerson<IsPresent, __F1__> {
    type Value = String;

    fn get_field(&self, tag: PhantomData<Symbol!("first_name")>) -> &Self::Value {
        &self.first_name
    }
}
```

A read of a field that is not set names the wrong thing while only one other field is set. rustc
then takes the one `HasField` impl that applies, and reports an `E0308` on the two names.

The struct itself gets no `HasField` and no `HasFields`. The partial record does not use the
struct's wiring either, which
[`CgpData` and `CgpRecord`](derive_cgp_data.md#wiring-of-partial-types) add. It still takes each
[`#[builder]`](../attributes/builder.md) step that needs no wiring.
