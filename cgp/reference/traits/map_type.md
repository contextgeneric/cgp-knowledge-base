# `MapType` and the transforms

`MapType` is a marker that says how a partial type stores one field: its value, nothing, or an
`Option` of it. `TransformMapFields` changes the marker of every field of a partial record.

## Purpose

The [builder](has_builder.md) and the [extractor](extract_field.md) keep the state of each field
in a type. A `Person` under construction is a `__PartialPerson<IsPresent, IsNothing>`: the first
field is set, and the second is not. The compiler reads the markers, and so refuses to finish a
record with a field that is missing.

You meet the markers in the errors of those two. You name them in a function that takes or returns
a partial type, and you write a transform to give a whole record a new state in one step.

## The markers

```rust
pub trait MapType {
    type Map<T>;
}
```

A field of the type `T` is stored as `Map<T>`:

| Marker | Stores | Means |
| --- | --- | --- |
| `IsPresent` | `T` | the field is set, or the variant is still possible |
| `IsNothing` | `()` | the field of a record is not set |
| `IsVoid` | [`Void`](../macros/sum.md#the-end-of-a-sum) | the variant of an enum is ruled out |
| `IsOptional` | `Option<T>` | the field [may be set](optional_fields.md) |

The two that stand for an absence are not interchangeable. A record without a field still exists,
and an enum cannot be a variant that is ruled out.

A borrowed extractor has one more marker for all variants, which says how the payloads are
borrowed. Its trait is `MapTypeRef`:

```rust
pub trait MapTypeRef {
    type Map<'a, T: 'a>: 'a;
}
```

`IsRef` stores a `&'a T`, and `IsMut` a `&'a mut T`.

The traits come from `cgp::core::field::traits`, and the markers from `cgp::core::field::impls`.

**A marker of your own** can be stored with `UpdateField`, and changed with a transform.
`finalize_build`, `get_field`, and the traits on optional fields know the markers of CGP alone. So
turn yours into `IsPresent` before the end. Code that is generic over a marker can fix what it
stores with a bound, as `M: MapType<Map<String> = String>`.

Any list of types can be mapped with a marker too, as [`MapFields`](map_fields.md) does. CGP has
two markers for lists of providers, which are no states of a field.

## The transforms

`TransformMap` changes one field from the marker `M1` to `M2`. `TransformMapFields` does it for
all fields of a partial record:

```rust
pub trait TransformMap<M1: MapType, M2: MapType, T> {
    fn transform_mapped(value: M1::Map<T>) -> M2::Map<T>;
}

pub trait TransformMapFields<Transform, TargetMap> {
    type Output;

    fn transform_map_fields(self) -> Self::Output;
}
```

You implement the first for a type of your own, once for each marker that a field may have before.
CGP implements the second.

This transform fills the fields that are not set from a trait of the program:

```rust
use cgp::core::field::impls::{IsNothing, IsPresent};
use cgp::core::field::traits::{
    BuildField, FinalizeBuild, HasBuilder, TransformMap, TransformMapFields,
};
use cgp::prelude::*;

pub trait Fallback {
    fn fallback() -> Self;
}

impl Fallback for String {
    fn fallback() -> Self {
        "localhost".to_owned()
    }
}

impl Fallback for u16 {
    fn fallback() -> Self {
        8080
    }
}

pub struct FillFallback;

impl<T> TransformMap<IsPresent, IsPresent, T> for FillFallback {
    fn transform_mapped(value: T) -> T {
        value
    }
}

impl<T: Fallback> TransformMap<IsNothing, IsPresent, T> for FillFallback {
    fn transform_mapped(_value: ()) -> T {
        T::fallback()
    }
}

#[derive(CgpData)]
pub struct Config {
    pub host: String,
    pub port: u16,
}

pub fn local(port: u16) -> Config {
    let partial = Config::builder().build_field(PhantomData::<Symbol!("port")>, port);

    TransformMapFields::<FillFallback, IsPresent>::transform_map_fields(partial).finalize_build()
}
```

For the `Default` of each type, use [`finalize_with_default`](optional_fields.md), which is such a
transform.

- **Name the transform and the target on the trait,** as above. A plain
  `partial.transform_map_fields()` works only where a bound names both, and is an `E0283`
  otherwise.
- **It takes a partial record,** and not an extractor. An extractor has an `Either` list, for
  which no impl exists (`E0277`).
- **The fields are changed from the last to the first,** which matters for a transform with an
  effect.
- **A missing impl is an `E0277`,** which names the field by its type. Without the impl from
  `IsPresent`, `local` fails with
  "`FillFallback: TransformMap<IsPresent, IsPresent, u16>` is not satisfied". When the field stands
  before another one, as `host` does, rustc prints an `E0271` on `UpdateField` first, which
  misleads.
