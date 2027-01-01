# `HasBuilder` and the builder traits

The builder traits assemble a struct field by field. The type of the unfinished value says which
fields are set, so a build that is not complete cannot be finished.

## Purpose

A struct literal needs every field in one place. Generic code often has the fields from several
sources, and cannot name the struct. It starts from an empty **partial record** instead, adds
fields in any order, and turns the result into the struct at the end:

| Trait | Does |
| --- | --- |
| `HasBuilder` | starts an empty build, with `T::builder()` |
| `IntoBuilder` | starts from a value, with every field set |
| `BuildField<Tag>` | sets a field that is not set |
| `TakeField<Tag>` | takes a field out, and leaves it unset |
| `UpdateField<Tag, M>` | moves a field from any state to the state `M`; the two above are blanket impls over it |
| `PartialData` | names the struct that a partial record builds |
| `FinalizeBuild` | ends a build in which every field is set |

[`#[derive(BuildField)]`](../derives/derive_build_field.md) implements them for a struct, and so
does [`#[derive(CgpData)]`](../derives/derive_cgp_data.md). The derives are in the prelude. The
traits come from `cgp::core::field::traits`. [`build_from`](cast.md), which sets every field of
another struct at once, is a method of `CanBuildFrom`, from `cgp::core::field::impls`.

## Definition

```rust
pub trait HasBuilder {
    type Builder;
    fn builder() -> Self::Builder;
}

pub trait IntoBuilder {
    type Builder;
    fn into_builder(self) -> Self::Builder;
}

pub trait BuildField<Tag> {
    type Value;
    type Output;
    fn build_field(self, _tag: PhantomData<Tag>, value: Self::Value) -> Self::Output;
}

pub trait TakeField<Tag> {
    type Value;
    type Remainder;
    fn take_field(self, _tag: PhantomData<Tag>) -> (Self::Value, Self::Remainder);
}

pub trait UpdateField<Tag, M: MapType> {
    type Value;
    type Mapper: MapType;
    type Output;
    fn update_field(
        self,
        _tag: PhantomData<Tag>,
        value: M::Map<Self::Value>,
    ) -> (<Self::Mapper as MapType>::Map<Self::Value>, Self::Output);
}

pub trait PartialData {
    type Target;
}

pub trait FinalizeBuild: PartialData {
    fn finalize_build(self) -> Self::Target;
}
```

A [marker](map_type.md) in the type of the partial record has the state of each field. `IsNothing`
stores `()`, and `IsPresent` stores the value.

**`Mapper` is the state of the field before the update,** and `M` the one after it. `BuildField`
is therefore `UpdateField<Tag, IsPresent, Mapper = IsNothing>`, and `TakeField` is
`UpdateField<Tag, IsNothing, Mapper = IsPresent>`. A bound with the wrong marker for `Mapper`
never holds.

**A bound fixes the tag and the state.** In a function with
`Partial: BuildField<Symbol!("name"), Value = String>`, a bare `PhantomData` is enough as the
argument. With a bound on `UpdateField`, its method call compiles too. Without the bound,
rustc cannot resolve that call.

## Calls that are rejected

Each wrong call fails to compile.
[The error class](../../errors/data/extensible-data.md#the-raw-diagnostic) has the messages, which
name the state of every field and not the mistake:

| Call | Why it is rejected |
| --- | --- |
| `build_field` on a field that is set | the field has to be unset |
| `take_field` on a field that is not set | the field has to be set |
| `build_field` with a tag that the struct lacks | no field has the tag |
| `finalize_build` with a field unset | every field has to be set |
| `get_field` on a field that is not set | a partial record has [`HasField`](has_field.md) for the set fields alone |
| `update_field(tag, value)` as a method | rustc cannot tell `M` from the value (`E0284`); write `UpdateField::<Tag, IsPresent>::update_field(builder, PhantomData, value)` |

A forgotten field is found at `finalize_build` and not earlier, since every partial record is
valid until then.

## Usage and limits

**Use the traits in code that cannot name the struct.** Where the struct is known, a literal
checks the same and is shorter. `Person { first_name, ..person }` swaps one field, and
`let Person { first_name, .. } = person;` takes one out. [`#[builder]`](../attributes/builder.md)
and [`#[cgp_builder]`](../macros/cgp_builder.md) write generic build steps from functions.

- **Every step returns another type.** A builder cannot be kept in one variable, or filled in a
  loop. [`TransformMapFields`](map_type.md) changes all fields at once.
- **A set field can be changed** by taking it out and building it again. It keeps its type.
- **There are no defaults and no validation.** The [optional fields](optional_fields.md) add
  defaults. Write a builder by hand when the fields have to be checked together.
- **An associated function `builder` of the type's own wins** over the trait's in
  `Person::builder()`. Write `<Person as HasBuilder>::builder()` then.
- **`into_builder` consumes the value.** [`ToFieldsRef`](has_fields.md) reads a value that has to
  stay.
- **`PartialData` holds for every state,** the empty one included, and also for the
  [extractors](extract_field.md) of an enum. A bound that needs a complete record names
  `FinalizeBuild`.

## Examples

```rust
use cgp::core::field::impls::CanBuildFrom;
use cgp::core::field::traits::{BuildField, FinalizeBuild, HasBuilder, IntoBuilder, TakeField};
use cgp::prelude::*;

#[derive(HasFields, BuildField)]
pub struct FooBar {
    pub foo: u64,
    pub bar: String,
}

#[derive(BuildField)]
pub struct FooBarBaz {
    pub foo: u64,
    pub bar: String,
    pub baz: bool,
}

fn extend(foo_bar: FooBar) -> FooBarBaz {
    FooBarBaz::builder()
        .build_from(foo_bar)
        .build_field(PhantomData::<Symbol!("baz")>, true)
        .finalize_build()
}

fn shout(foo_bar: FooBar) -> FooBar {
    let (bar, rest) = foo_bar.into_builder().take_field(PhantomData::<Symbol!("bar")>);

    rest.build_field(PhantomData::<Symbol!("bar")>, bar.to_uppercase())
        .finalize_build()
}
```

`build_from` moves every field of its source, and [needs `HasFields` on it](cast.md).
[Application builders](../../concepts/application-builders.md) explains the pattern, and the
[application builder](../../../examples/application-builder.md) uses it in a program.
