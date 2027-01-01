# `HasFields`

`HasFields` describes a whole type as one type, its **shape**: a list of all fields for a struct,
and a choice between all variants for an enum. `#[derive(HasFields)]` implements it, with the
conversions between a value and its shape.

## Purpose

Generic code cannot list the fields of a type that it does not know. With the shape, it can walk
them one by one, as a serializer does. The [data derives](../derives/derive_cgp_data.md) build on
the shape too, for merging structs and casting enums.

[`HasField`](has_field.md) is for the other need, a provider that wants one field by its name.

Only a type whose own crate derives the shape has one. The orphan rule forbids an impl for a type of
another crate, so its fields have to move into a struct of your own.

## The derive

The derive goes on a struct or an enum, and takes no arguments. A union is refused with
`expect body to be either a struct or enum`:

```rust
use cgp::prelude::*;

#[derive(HasFields)]
pub struct Person {
    pub name: String,
    pub age: u8,
}

#[derive(HasFields)]
pub enum Shape {
    Circle(f64),
    Rectangle { width: f64, height: f64 },
}
```

A struct has a [product](../macros/product.md) with one [`Field<Tag, Value>`](../types/field.md)
for each field. An enum has a [sum](../macros/sum.md) with one `Field` for each variant, whose
value is the variant's payload. The tag of a field or a variant is the
[`Symbol!`](../macros/symbol.md) of its name, without the `r#` of a raw name. The tag of a tuple
field is its position, as [`Index<0>`](../types/index.md).

These are the shapes of each kind of struct:

| Struct | `Fields` |
| --- | --- |
| `struct A { x: u8, y: u16 }` | `Product![Field<Symbol!("x"), u8>, Field<Symbol!("y"), u16>]` |
| `struct A(u8, u16);` | `Product![Field<Index<0>, u8>, Field<Index<1>, u16>]` |
| `struct A(u8);` | `Product![Field<Index<0>, u8>]` |
| `struct A;`, `struct A();`, `struct A {}` | `Nil`, the empty product |

These are the payloads of each kind of variant. An enum without variants has the shape `Void`, the
empty sum:

| Variant | Payload |
| --- | --- |
| `V(u8)` | `u8` |
| `V(u8, u16)` | `Product![Field<Index<0>, u8>, Field<Index<1>, u16>]` |
| `V { x: u8 }` | `Product![Field<Symbol!("x"), u8>]` |
| `V`, `V()`, `V {}` | `Nil` |

**The order of the fields is part of the shape.** Two structs with the same fields in another order
have different shapes, so `B::from_fields(a.to_fields())` fails with an `E0308`, or with an `E0271`
where a bound compares them. [`build_from`](cast.md) goes by the names instead.

**One unnamed field is a list in a struct, and a bare type in a variant.** A walk over the fields
then works for every struct. A variant with one payload hands it over as one value, as
[`FromVariant`](from_variant.md) and [`ExtractField`](extract_field.md) do.

**This derive takes every variant.** The
[derives that build or take apart an enum](../derives/derive_cgp_data.md#syntax) refuse one with
several fields or with named ones.

[`Struct!`](../macros/struct.md) and [`Enum!`](../macros/enum.md) write a shape as the body of a
declaration. `Struct! { name: String, age: u8 }` is the `Fields` of `Person`. To name the shape of
one type, write `<Person as HasFields>::Fields`, since `Person::Fields` is ambiguous (`E0223`).

## Expansion

The derive writes five impls, which keep the type's generic parameters and its `where` clause.
These are the ones of `Person`:

```rust
impl HasFields for Person {
    type Fields = Product![
        Field<Symbol!("name"), String>,
        Field<Symbol!("age"), u8>,
    ];
}

impl HasFieldsRef for Person {
    type FieldsRef<'__a> = Product![
        Field<Symbol!("name"), &'__a String>,
        Field<Symbol!("age"), &'__a u8>,
    ]
    where
        Self: '__a;
}

impl ToFields for Person {
    fn to_fields(self) -> Self::Fields {
        Cons(
            Field { value: self.name, phantom: PhantomData },
            Cons(Field { value: self.age, phantom: PhantomData }, Nil),
        )
    }
}

impl FromFields for Person {
    fn from_fields(Cons(__field_0__, Cons(__field_1__, Nil)): Self::Fields) -> Self {
        Self {
            name: __field_0__.value,
            age: __field_1__.value,
        }
    }
}

impl ToFieldsRef for Person {
    fn to_fields_ref<'__a>(&'__a self) -> Self::FieldsRef<'__a>
    where
        Self: '__a,
    {
        Cons(
            Field { value: &self.name, phantom: PhantomData },
            Cons(Field { value: &self.age, phantom: PhantomData }, Nil),
        )
    }
}
```

The lifetime `'__a` is reserved: a type with a lifetime of that name fails with `E0496`.

An enum has the same five impls. The shape of `Shape` is this sum, and its conversions match on
the variants:

```rust
impl HasFields for Shape {
    type Fields = Sum![
        Field<Symbol!("Circle"), f64>,
        Field<
            Symbol!("Rectangle"),
            Product![Field<Symbol!("width"), f64>, Field<Symbol!("height"), f64>],
        >,
    ];
}
```

**The borrowed shape has a reference in the place of each value.** A field of the type `&'a str`
becomes `&'__a &'a str`. A variant without fields stays `Nil`, since it has nothing to borrow. The
[borrowed extractor](extract_field.md) gives `&Nil` for it instead.

## Definition

```rust
pub trait HasFields {
    type Fields;
}

pub trait HasFieldsRef {
    type FieldsRef<'a>
    where
        Self: 'a;
}

pub trait ToFields: HasFields {
    fn to_fields(self) -> Self::Fields;
}

pub trait FromFields: HasFields {
    fn from_fields(fields: Self::Fields) -> Self;
}

pub trait ToFieldsRef: HasFieldsRef {
    fn to_fields_ref<'a>(&'a self) -> Self::FieldsRef<'a>
    where
        Self: 'a;
}
```

The derive is in the prelude. The traits come from `cgp::core::field::traits`.

## Examples

A value goes into its shape and back. The shape is an ordinary value, which a pattern takes apart:

```rust
use cgp::core::field::traits::{FromFields, ToFields};
use cgp::core::field::types::{Cons, Nil};
use cgp::prelude::*;

#[derive(HasFields)]
pub struct Config {
    pub host: String,
    pub port: u16,
}

fn next_port(config: Config) -> Config {
    let Cons(host, Cons(port, Nil)) = config.to_fields();

    Config::from_fields(product![host, (port.value + 1).into()])
}
```

Generic code walks a shape with one impl for the end of the list, and one for an entry in front of
the rest:

```rust
use core::fmt::Display;

use cgp::core::field::traits::ToFieldsRef;
use cgp::core::field::types::{Cons, Field, Nil};
use cgp::prelude::*;

pub trait DescribeEntries {
    fn describe_entries(&self) -> String;
}

impl DescribeEntries for Nil {
    fn describe_entries(&self) -> String {
        String::new()
    }
}

impl<Tag, Value, Rest> DescribeEntries for Cons<Field<Tag, Value>, Rest>
where
    Tag: Default + Display,
    Value: Display,
    Rest: DescribeEntries,
{
    fn describe_entries(&self) -> String {
        let Cons(field, rest) = self;

        format!("{}={};{}", Tag::default(), field.value, rest.describe_entries())
    }
}

pub fn describe<'a, T>(value: &'a T) -> String
where
    T: ToFieldsRef,
    T::FieldsRef<'a>: DescribeEntries,
{
    value.to_fields_ref().describe_entries()
}
```

For a `Config` with the host `a` and the port 80, `describe` gives `host=a;port=80;`. A walk over
an enum has an impl for `Either` and one for `Void` instead, as [the document on
sums](../macros/sum.md#walking-a-sum) shows.

## Known issues

- **A deprecated type warns at its own derive.** Severity: low. Confidence: confirmed. So does a
  deprecated named field of a variant. The impls do not carry `#[allow(deprecated)]`.

## Known limitations

- **A bound on `FieldsRef` for every lifetime.** `for<'a> T::FieldsRef<'a>: Trait` fails for a
  type that holds a borrow, such as `Token<'a> { Word(&'a str), Number(u64) }`. At a call, the
  error is an `E0597` with the note that the bound "implies a `'static` lifetime". In a check of
  the wiring, it is an `E0477`. `FieldsRef<'a>` has to declare `where Self: 'a`, and `for<'a>`
  cannot say "each `'a` that `T` outlives". Name one lifetime instead, as `describe` does, or take
  the input of a component as `&'a T`. Where neither fits, as in a method that takes `&T`, read
  the value through a trait whose associated type has no lifetime, as `HasField`. A redesign would
  need such an accessor for shapes. The enum serializer of `cgp-serde`
  [meets this limit](../../../projects/cgp-serde/reference/variants.md#known-issues).
- **A type that implements `Drop`** and has a field that is not `Copy` (`E0509`). `to_fields`
  moves the fields out, which Rust does not allow for such a type. Give the resource a type of its
  own with the `Drop` impl, and hold that in a field. A redesign would have to leave out the owned
  conversions.
- **A private type in a public struct or enum** (`E0446`). The shape in a public trait shows every
  type in it. Make the type `pub` inside a private module, or the struct less visible. A redesign
  would have to leave out marked fields.
- **A last field without a size,** such as `[u8]` or `T: ?Sized` (`E0277`). A shape stores its
  values one after the other, so each needs a size. Put the field into a `Box`.
- **A `#[repr(packed)]` struct** with a field that needs alignment (`E0793`). Rust allows no
  reference to such a field, and `to_fields_ref` takes one.
- **A type with more than about 120 fields or variants.** Its shape nests deeper than Rust's
  `recursion_limit` of 128 allows. The error is an `E0320`, "overflow while adding drop-check
  rules", or "reached the recursion limit". The crate can raise the limit. [The cost of wide
  types](../derives/derive_cgp_data.md#the-cost-of-wide-types) has the compile times.
