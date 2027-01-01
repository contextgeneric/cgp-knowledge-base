# Optional and defaulted fields

A builder whose fields are optional can be finished although some fields were never set: with an
error that names the first missing one, or with a default for each.

## Purpose

The [strict builder](has_builder.md) proves at compile time that every field is set. That is too
much where a value arrives in parts that only the running program knows, such as a parsed
configuration. Choose among three ways to build such a record:

- **The strict builder** suits a record whose fields the code sets itself. A missing field is a
  compile error. Its end `finalize_with_default` also fills the fields that the code leaves out.
- **The optional builder** suits fields that may or may not arrive. Its type does not say what is
  set, so a field can be set in a branch or a loop, and set again. A missing field is an `Err`, or
  gets its default without a notice.
- **A builder written by hand** is better where the end has to validate, where fields depend on each
  other, or where a default is computed.

All traits of this page come from `cgp::extra::field::impls`, and none is in the prelude. The record
derives `HasFields` and `BuildField`, which [`#[derive(CgpData)]`](../derives/derive_cgp_data.md)
includes.

## Examples

An optional builder starts with every field unset, and has two ends:

```rust
use cgp::extra::field::impls::{
    CanFinalizeWithDefault, FinalizeOptional, HasOptionalBuilder, MissingField, SetOptional,
};
use cgp::prelude::*;

#[derive(Debug, PartialEq, CgpData)]
pub struct Config {
    pub host: String,
    pub port: u16,
}

fn parse(lines: &[(&str, &str)]) -> Result<Config, MissingField> {
    let mut builder = Config::optional_builder();

    for (key, value) in lines {
        builder = match *key {
            "host" => builder.set(PhantomData::<Symbol!("host")>, value.to_string()),
            "port" => builder.set(PhantomData::<Symbol!("port")>, value.parse().unwrap_or(80)),
            _ => builder,
        };
    }

    builder.finalize_optional()
}

fn with_defaults() -> Config {
    Config::optional_builder()
        .set(PhantomData::<Symbol!("host")>, "localhost".to_owned())
        .finalize_with_default()
}

fn both_ends() {
    assert_eq!(parse(&[("host", "localhost")]).unwrap_err().name, "port");
    assert_eq!(with_defaults(), Config { host: "localhost".to_owned(), port: 0 });
}
```

`build_with_default` widens a record in one call. It moves every field of the source, as
[`build_from`](cast.md) does, and gives the others their defaults:

```rust
use cgp::extra::field::impls::CanBuildWithDefault;
use cgp::prelude::*;

#[derive(CgpData)]
pub struct Point2d {
    pub x: u64,
    pub y: u64,
}

#[derive(Debug, PartialEq, CgpData)]
pub struct Point3d {
    pub x: u64,
    pub y: u64,
    pub z: u64,
}

fn widen() {
    let point = Point3d::build_with_default(Point2d { x: 1, y: 2 });
    assert_eq!(point, Point3d { x: 1, y: 2, z: 0 });
}
```

## Operations

Each operation has a trait of its own:

| Call | Trait | Takes | Gives |
| --- | --- | --- | --- |
| `T::optional_builder()` | `HasOptionalBuilder` | – | an optional builder with every field unset |
| `builder.to_optional()` | `ToOptional` | a strict builder | an optional one, which keeps the fields that are set |
| `builder.set(tag, value)` | `SetOptional` | an optional builder | the builder, with the field set or replaced |
| `builder.set_optional(tag, value)` | `SetOptional` | an optional builder | the earlier value as an `Option`, and the builder |
| `builder.finalize_optional()` | `FinalizeOptional` | an optional builder | `Ok` with the record, or a `MissingField` |
| `builder.finalize_with_default()` | `CanFinalizeWithDefault` | a strict or an optional builder | the record, with a default for each unset field |
| `T::build_with_default(source)` | `CanBuildWithDefault` | a record whose fields `T` has | the record, with a default for each other field |

**`MissingField` names the first unset field,** in the order of the declaration, in its field
`name`. It prints as `missing field: port`, and implements `core::error::Error`. A context can wire
a raiser for it alone, as `@ErrorRaiserComponent.MissingField: DisplayError`. The type is
`#[non_exhaustive]`, so a later release can add a field. Outside `cgp`, build one with
`MissingField::new("port")`, and match it as `MissingField { name, .. }`.

**`finalize_with_default` needs `Default` only of what may be unset.** On a strict builder, these
are the types of the unset fields. On an optional builder, it is
[every field's type](#known-limitations). `finalize_optional` needs `Default` nowhere.

A wrong builder is a compile error: `set` and `finalize_optional` on a strict one, and `to_optional`
on an optional one. For a type without `Default`, rustc's error on a call of `finalize_with_default`
does not name the type, while `cargo cgp check` does. The [error
class](../../errors/data/extensible-data.md#the-raw-diagnostic) has the messages.

## Corner cases

- **The `Default` impl of the record is not used.** Each unset field gets the default of its own
  type. With `impl Default for Config` that sets `port` to 8080, `finalize_with_default` still gives
  0.
- **A default leaves no trace.** The finished record does not say whether a field was set to its
  default or left out.
- **A field that is an `Option` itself** takes an `Option` in `set`. `finalize_optional` still
  reports it as missing when it was never set, and a `set` with `None` counts as set.
- **A set field can be read** as an `Option`, from the builder's own field, as `builder.port`.
- **A field can be unset again** with the builder's [`UpdateField`](has_builder.md), which also
  gives the value back:
  `UpdateField::<Symbol!("port"), IsOptional>::update_field(builder, PhantomData, None)`. With
  `IsNothing` and `()` in place of `IsOptional` and `None`, the field is unset as in a strict
  builder, and `build_field` takes it. In this way, an optional builder can become a strict one, one
  field at a time. A [`TransformMap`](map_type.md#the-transforms) of your own does it for all fields
  at once.
- **A complete record** becomes an optional builder with `record.into_builder().to_optional()`.

A conversion that neither end has, such as one that takes defaults from elsewhere, is a
[`TransformMap`](map_type.md#the-transforms) of your own. `finalize_with_default` and
`to_optional` are such conversions, under the names `TransformMapDefault` and `TransformOptional`.

## Known issues

- **An optional builder takes neither a record nor a builder step.** Severity: low. Confidence:
  confirmed. `build_from` and a step from [`#[builder]`](../attributes/builder.md) set a field with
  `build_field`, which wants it unset in the type. So a second configuration record cannot replace
  the fields of a first one, other than by one `set` for each field. `finalize_optional` also
  refuses a builder in which one field is optional and another was set with `build_field`. Call
  `build_from` and the steps before `to_optional`. A fix would add a method that sets every field of
  a record, over the walk of `build_from`.

## Known limitations

- **`finalize_with_default` on an optional builder needs `Default` for a set field too.** The type
  of the builder does not say which fields are set. Set a field whose type has no `Default` with
  `build_field`, on a strict builder, and end that one with `finalize_with_default`.
- **`finalize_optional` does not take a tuple struct.** `MissingField` holds the name of a field as
  a static string, which `Symbol!` has and `Index<N>` lacks: the number would have to become a
  string at compile time, and an optional builder for a tuple struct is rare. End the build with
  `finalize_with_default`, or name the fields.
