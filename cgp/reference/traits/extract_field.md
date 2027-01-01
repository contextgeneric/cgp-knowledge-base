# `ExtractField` and the extractor traits

The extractor traits match an enum variant by variant. The type of what is left says which
variants are still possible, so the compiler knows when a match is complete.

## Purpose

A `match` names every variant in one place. Generic code cannot name the enum, or has a provider
for each variant. It turns the value into an **extractor**, and asks it for one variant after the
other. Each miss returns a **remainder** without that variant. Once every variant is ruled out,
the remainder cannot have a value, and needs no wildcard arm:

| Trait | Does |
| --- | --- |
| `HasExtractor` | turns a value into its extractor, and back |
| `HasExtractorRef`, `HasExtractorMut` | gives an extractor that borrows the value |
| `ExtractField<Tag>` | asks for one variant: `Ok(payload)`, or `Err(remainder)` |
| `FinalizeExtract` | ends a match on a remainder without a value |
| `FinalizeExtractResult` | does the same on the `Result` of the last extraction |

[`#[derive(ExtractField)]`](../derives/derive_extract_field.md) implements them for an enum, and
so does [`#[derive(CgpData)]`](../derives/derive_cgp_data.md). The derives are in the prelude. The
traits come from `cgp::core::field::traits`.

## Definition

```rust
pub trait HasExtractor {
    type Extractor;
    fn to_extractor(self) -> Self::Extractor;
    fn from_extractor(extractor: Self::Extractor) -> Self;
}

pub trait HasExtractorRef {
    type ExtractorRef<'a>
    where
        Self: 'a;
    fn extractor_ref(&self) -> Self::ExtractorRef<'_>;
}

pub trait HasExtractorMut {
    type ExtractorMut<'a>
    where
        Self: 'a;
    fn extractor_mut(&mut self) -> Self::ExtractorMut<'_>;
}

pub trait ExtractField<Tag> {
    type Value;
    type Remainder;
    fn extract_field(self, _tag: PhantomData<Tag>) -> Result<Self::Value, Self::Remainder>;
}

pub trait FinalizeExtract {
    fn finalize_extract<T>(self) -> T;
}

pub trait FinalizeExtractResult {
    type Output;
    fn finalize_extract_result(self) -> Self::Output;
}
```

A [marker](map_type.md) in the type of the extractor has the state of each variant: `IsPresent`
while it is possible, and `IsVoid` once it is ruled out. `FinalizeExtract` can return any type,
since nobody can have a value to call it on. It is implemented for an extractor with every marker
at `IsVoid`, for [`Void`](../macros/sum.md#the-end-of-a-sum), and for `Infallible`.

`finalize_extract_result` therefore also unwraps a `Result<T, Infallible>`.

Code that names the enum can end without either call. rustc sees that the last remainder has no
value, so `let Ok(rect) = remainder.extract_field(...);` compiles. Generic code does not know the
type of the remainder, and needs a bound, such as `Remainder: FinalizeExtract`.

## Calls that are rejected

Each wrong call fails to compile.
[The error class](../../errors/data/extensible-data.md#the-raw-diagnostic) has the messages, which
name the state of every variant and not the mistake:

| Call | Why it is rejected |
| --- | --- |
| `extract_field` for a variant that an earlier call ruled out | the variant is not possible any more |
| `extract_field` with a tag that the enum lacks | no variant has the tag |
| `finalize_extract` or `finalize_extract_result` with a variant left | every variant has to be tried |
| `from_extractor` on a remainder | it takes the extractor with every variant possible |
| `==`, `{:?}`, or `unwrap` on the result of `extract_field` | a remainder has [none of the enum's derives](../derives/derive_cgp_data.md#known-issues); use `ok()` or a `match` |

## Usage and limits

**Use the traits in code that cannot name the enum.** Where the enum is known, a `match` is
complete as well, and shorter. Most generic code does not write the chain by hand either:
[`UseDispatch`](../providers/use_dispatch.md) and the
[dispatch combinators](../providers/dispatch_combinators.md) take it from the enum's variants, so
a new variant needs no change there. A chain by hand stops compiling when the enum gets a variant.

Take the accessor that gives enough:

- **`extractor_ref`** reads a payload.
- **`extractor_mut`** changes one in place. The value stays borrowed as long as the extractor or a
  payload lives.
- **`to_extractor`** moves a payload out. The borrowed ones cannot.

The variants can be asked for in any order. The borrowed extractor is another type than the owned
one, so code that serves both is generic over the extractor, with a bound on `ExtractField`.

## Examples

```rust
use cgp::core::field::traits::{ExtractField, FinalizeExtractResult, HasExtractor, HasExtractorMut};
use cgp::prelude::*;

pub struct Circle {
    pub radius: f64,
}

pub struct Rectangle {
    pub width: f64,
    pub height: f64,
}

#[derive(ExtractField)]
pub enum Shape {
    Circle(Circle),
    Rectangle(Rectangle),
}

fn area(shape: Shape) -> f64 {
    match shape.to_extractor().extract_field(PhantomData::<Symbol!("Circle")>) {
        Ok(circle) => core::f64::consts::PI * circle.radius * circle.radius,
        Err(remainder) => {
            let rect = remainder
                .extract_field(PhantomData::<Symbol!("Rectangle")>)
                .finalize_extract_result();
            rect.width * rect.height
        }
    }
}

fn grow(shape: &mut Shape) {
    if let Ok(circle) = shape.extractor_mut().extract_field(PhantomData::<Symbol!("Circle")>) {
        circle.radius *= 2.0;
    }
}
```

[Extensible variants](../../concepts/extensible-variants.md) explains the pattern.
[`FromVariant`](from_variant.md) is the opposite step, which builds an enum from one variant.

## Known limitations

- **A bound on the borrowed extractor for every lifetime.** `for<'a> E::ExtractorRef<'a>: Trait`
  holds for an enum without lifetimes, and fails for one such as
  `Token<'a> { Word(&'a str), Number(u64) }`, unless `'a` is `'static`. `ExtractorRef<'a>` declares `where Self: 'a`, which
  Rust asks for, and `for<'a>` cannot say "each `'a` that `E` outlives". Take the input as
  `&'a E`, so that `'a` is a parameter of the impl. The [borrowed
  matchers](../providers/dispatch_combinators.md#convenience-matchers) do that for an input
  `&'a E` of `Computer`. Their entries for `ComputerRef` ask for every lifetime, and so does
  [`UseDispatch`](../attributes/derive_dispatch.md#known-limitations).
  [`HasFieldsRef`](has_fields.md#known-limitations) has the same limit.
