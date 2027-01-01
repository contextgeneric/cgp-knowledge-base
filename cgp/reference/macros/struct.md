# `Struct!`

`Struct! { name: String, age: u8 }` writes the shape of a struct as the body of its declaration.
It is the same type that [`#[derive(HasFields)]`](../traits/has_fields.md) gives such a struct as
its `Fields`.

## Purpose

Generic code over shapes sometimes has to name one: in a bound such as `T: HasFields<Fields = …>`,
as the type that a trait is implemented for, or as a key in a wiring table. The shape is a
[`Product!`](product.md) of [`Field`](../types/field.md) entries, which is long to write and to
read. `Struct!` is short for it. [`cargo-cgp`](../../../cargo-cgp/reference/usage.md) prints
shapes in this form too, so you can copy one from an error into the code.

Do not repeat the shape of a struct that you own. `<Person as HasFields>::Fields` names it, and
does not go out of date. For an enum, use [`Enum!`](enum.md).

## Syntax

The body has named fields, or types alone:

```rust
Struct! { name: String, age: u8 }   // the body of `struct S { … }`
Struct!(u64, String)                // the body of `struct S(…);`
Struct! {}                          // the body of `struct S;`
```

**The entries decide the form, and not the delimiter,** which a macro cannot see. `Struct!(a: u8)`
therefore has a named field, and `Struct! { u8, bool }` has two positional ones. Write braces and
parentheses as in a declaration. An entry is named when a single `:` follows a name, so a path such
as `core::marker::PhantomData<u8>` is a type.

A keyword needs its raw form as a field name. `Struct! { r#type: u8 }` has the tag
`Symbol!("type")`, as the derive gives it.

These parts of a declaration have no place in a shape, and are refused at their own tokens:

| Written | Message |
| --- | --- |
| an attribute or a doc comment on a field | "unsupported attribute" |
| `pub` before a field | "a field of a type-level shape has no visibility; remove it" |
| `_: u8` | "a field of a type-level shape must be named; `_` is not allowed" |
| one name twice, also as `a` and `r#a` | "duplicate field `a`" |
| `a: u8, u16` | "cannot mix named and positional fields" |
| `type: u8` | "`type` is a keyword: write the field name as `r#type`" |
| `self: u8`, and `Self`, `super`, or `crate` | "`self` cannot be a field name" |
| `a: 1` | "expected a type: a type-level shape lists field types, not values" |

`pub: u8` is read as a visibility, so its error lists what a type can begin with. Write `r#pub`.

**`Struct!` is a type.** [`product!`](product.md) builds a value of it, and
[`to_fields`](../traits/has_fields.md#definition) takes one from a struct.

## Syntax Grammar

```ebnf
StructInput -> NamedFields | TupleFields

NamedFields -> ( NamedField ( `,` NamedField )* `,`? )?

NamedField  -> IDENTIFIER `:` Type

TupleFields -> ( Type ( `,` Type )* `,`? )?
```

`IDENTIFIER` includes raw names and leaves out `_`.

## Expansion

The macro runs the encoder of the derive, so the two cannot differ:

```rust
// Struct! { name: String, age: u8 }
Product![Field<Symbol!("name"), String>, Field<Symbol!("age"), u8>]

// Struct!(u64, String)
Product![Field<Index<0>, u64>, Field<Index<1>, String>]
```

An empty body is `Nil`. **A body with one type is a list with one entry,** so `Struct!(u64)` is
another type than `u64`.

## Examples

This function builds any struct with these two fields:

```rust
use cgp::core::field::traits::FromFields;
use cgp::prelude::*;

#[derive(HasFields)]
pub struct Person {
    pub name: String,
    pub age: u8,
}

pub fn rebuild<T>(fields: Struct! { name: String, age: u8 }) -> T
where
    T: FromFields<Fields = Struct! { name: String, age: u8 }>,
{
    T::from_fields(fields)
}

pub fn carol() -> Person {
    rebuild(product!["Carol".to_owned().into(), 25.into()])
}
```

Each `into()` puts a value into its [`Field`](../types/field.md), whose tag comes from the shape.

A shape can also be a segment of a key. This table picks a provider for each shape:

```rust
delegate_components! {
    App {
        open ShapeDescriberComponent;

        @ShapeDescriberComponent.Struct! { x: f64, y: f64 }: DescribePoint,
        @ShapeDescriberComponent.Struct!(u8, u16): DescribePair,
    }
}
```

## Known limitations

- **`#[use_type]` does not look into the body.** A bare `Error` inside `Struct! { … }` fails with
  an `E0425`. Write `<Self as HasErrorType>::Error` there.
  [`#[use_type]`](../attributes/use_type.md#known-limitations) has the reason.
- **Clippy's `type_complexity` can report a shape** inside another type, since it counts the
  characters of every field name. Give the shape a type alias. A name as a list of characters is
  [the only form that stable Rust allows](symbol.md#expansion).
