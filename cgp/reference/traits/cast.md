# `CanUpcast`, `CanDowncast`, `CanDowncastFields`, `CanBuildFrom`

These traits convert between types whose variants or fields have the same names: an enum into a
wider or a narrower one, and the fields of one struct into the builder of another.

## Purpose

A conversion between two enums is a `match` with an arm for each variant, and one between two
structs a list of fields. The casts write neither, since each type has its [shape](has_fields.md) as
a type-level list of names. This serves generic code, and types that do not know each other: a
provider can build a small enum of its own and lift it into the application's.

| Call | Result | The source derives | The target derives |
| --- | --- | --- | --- |
| `value.upcast(PhantomData::<Wide>)` | the same variant in `Wide`, which has every variant of the source | `HasFields`, `ExtractField` | `FromVariant` |
| `value.downcast(PhantomData::<Narrow>)` | `Ok` with the same variant in `Narrow`, or `Err` with a remainder when `Narrow` lacks it | `ExtractField` | `HasFields`, `FromVariant` |
| `remainder.downcast_fields(PhantomData::<Narrow>)` | the same, for a remainder or another [extractor](extract_field.md) | – | `HasFields`, `FromVariant` |
| `builder.build_from(source)` | the [builder](has_builder.md) with every field of `source` set | `HasFields`, `BuildField` | `BuildField` |

[`#[derive(CgpData)]`](../derives/derive_cgp_data.md) on both types supplies all of them. None of
the four traits is in the prelude. They come from `cgp::core::field::impls`.

Where both types are your own and the conversion is written once, a `From` impl or a `match` is
clearer, and can do more than match names.

## Definition

The `PhantomData` argument only names the target:

```rust
pub trait CanUpcast<Target> {
    fn upcast(self, _tag: PhantomData<Target>) -> Target;
}

pub trait CanDowncast<Target> {
    type Remainder;

    fn downcast(self, _tag: PhantomData<Target>) -> Result<Target, Self::Remainder>;
}

pub trait CanDowncastFields<Target> {
    type Remainder;

    fn downcast_fields(self, _tag: PhantomData<Target>) -> Result<Target, Self::Remainder>;
}

pub trait CanBuildFrom<Source> {
    type Output;

    fn build_from(self, source: Source) -> Self::Output;
}
```

## Behavior

**A chain of downcasts tries one target after another.** The remainder of a downcast knows which
variants are ruled out, so the next call is `downcast_fields`. Once the targets cover every variant
of the source, the last remainder can hold no value, and `finalize_extract_result` turns the
`Result` into its value. The targets of a chain cannot share a variant. Each step has another type,
so a chain cannot be a loop, and a remainder implements neither `Debug` nor `PartialEq`. For a
single attempt, `.ok()` drops it.

**A borrowed enum can be narrowed too,** into an enum that holds references. `value.extractor_ref()`
gives an extractor over borrowed payloads, and `value.extractor_mut()` one over mutable ones, as the
[examples](#examples) show. The other three calls consume their value.

A borrowed variant without fields has the payload `&'a Nil`. The target holds it as `Quit(&'a Nil)`,
and a bare `Quit` there is an `E0271`.

**`build_from` moves every field of the source.** It never leaves one out. A field of the target
that the source lacks stays unset, for another `build_from`, a `build_field`, or
[a default](optional_fields.md).

**A cast compares payload types, and does not convert them.** The recursive enum
`Expr { Lit(u8), Neg(Box<Expr>) }` therefore does not upcast into a wider one, whose `Neg` holds a
box of the wider type.

These uses do not compile. The
[error class](../../errors/data/extensible-data.md#casts-between-enums-that-do-not-match) has their
messages, which may name the private traits `FieldsExtractor` and `FieldsBuilder`:

| Use | What to change |
| --- | --- |
| an upcast into an enum that lacks a variant of the source | add the variant, or downcast |
| a downcast into an enum with a variant that the source lacks, or that the chain has tried already | take it out of the target |
| a variant or a field whose type differs between the two | use one type, or convert by hand |
| `downcast` on a remainder | `downcast_fields` |
| `downcast_fields` on an enum | `downcast` |
| `build_from` with a field that the target lacks, or that is set already | rename it, or set the fields one by one |

## Known limitations

- **An `upcast` from an enum with 14 variants or more checks slowly on Rust 1.89 to 1.98.1.** The
  call takes seconds for 14 variants, and minutes for 18, since the compiler resolves the method
  slowly. Only the variants of the source count. Rust 1.99 does not have the fault, so CGP does
  not work around it. Use that release, or name both types, as
  `<Small as CanUpcast<Wide>>::upcast(value, PhantomData)`, which is fast there too.

## Examples

The casts between enums go by the names of the variants:

```rust
use cgp::core::field::impls::{CanDowncast, CanDowncastFields, CanUpcast};
use cgp::core::field::traits::FinalizeExtractResult;
use cgp::prelude::*;

#[derive(Debug, PartialEq, CgpData)]
pub enum FooBar {
    Foo(u64),
    Bar(String),
}

#[derive(Debug, PartialEq, CgpData)]
pub enum OnlyBaz {
    Baz(bool),
}

#[derive(Debug, PartialEq, CgpData)]
pub enum FooBarBaz {
    Foo(u64),
    Bar(String),
    Baz(bool),
}

fn upcast_and_downcast() {
    let wide = FooBar::Foo(1).upcast(PhantomData::<FooBarBaz>);
    assert_eq!(wide, FooBarBaz::Foo(1));

    assert_eq!(wide.downcast(PhantomData::<FooBar>).ok(), Some(FooBar::Foo(1)));
}

fn describe(value: FooBarBaz) -> String {
    match value.downcast(PhantomData::<FooBar>) {
        Ok(foo_bar) => format!("{foo_bar:?}"),
        Err(remainder) => {
            let OnlyBaz::Baz(baz) = remainder
                .downcast_fields(PhantomData::<OnlyBaz>)
                .finalize_extract_result();

            format!("baz is {baz}")
        }
    }
}
```

`describe` needs no arm for a variant that cannot occur, since `FooBar` and `OnlyBaz` cover all
three.

A target of references narrows a value that stays where it is:

```rust
use cgp::core::field::traits::HasExtractorRef;

#[derive(Debug, PartialEq, CgpData)]
pub enum FooBarRef<'a> {
    Foo(&'a u64),
    Bar(&'a String),
}

fn borrow_foo_bar(value: &FooBarBaz) -> Option<FooBarRef<'_>> {
    value.extractor_ref().downcast_fields(PhantomData::<FooBarRef>).ok()
}
```

`build_from` assembles a struct from smaller ones:

```rust
use cgp::core::field::impls::CanBuildFrom;
use cgp::core::field::traits::{FinalizeBuild, HasBuilder};
use cgp::prelude::*;

#[derive(CgpData)]
pub struct Position {
    pub x: f64,
    pub y: f64,
}

#[derive(CgpData)]
pub struct Label {
    pub name: String,
}

#[derive(CgpData)]
pub struct Marker {
    pub x: f64,
    pub y: f64,
    pub name: String,
}

fn marker(position: Position, label: Label) -> Marker {
    Marker::builder()
        .build_from(position)
        .build_from(label)
        .finalize_build()
}
```

The [application builder](../../../examples/application-builder.md) assembles a context in this way,
and the [expression interpreter](../../../examples/expression-interpreter.md) and the
[extensible shapes](../../../examples/extensible-shapes.md) use the casts between enums.
