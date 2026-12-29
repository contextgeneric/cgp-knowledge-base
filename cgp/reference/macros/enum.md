# `Enum!`

`Enum! { Circle(f64), Square(f64) }` writes the shape of an enum as the body of its declaration.
It is the same type that [`#[derive(HasFields)]`](../traits/has_fields.md) gives such an enum as
its `Fields`.

## Purpose

`Enum!` is for an enum what [`Struct!`](struct.md) is for a struct: a short name for a shape in a
bound, in an impl, or in a wiring table, and the form in which
[`cargo-cgp`](../../../cargo-cgp/reference/usage.md) prints one. The shape is a [`Sum!`](sum.md)
of [`Field`](../types/field.md) entries, one for each variant.

Do not repeat the shape of an enum that you own, since `<Shape as HasFields>::Fields` names it.
Use `Sum!` for alternatives that are not variants with a name.

## Syntax

A variant has one of the three forms of Rust:

```rust
Enum! {
    Empty,
    Circle(f64),
    Rectangle { width: f64, height: f64 },
}
```

The delimiter of a variant keeps its meaning, so braces hold named fields and parentheses hold
types. The rules of [`Struct!`](struct.md#syntax) hold for these fields, with the same messages.
On the variants, these are refused too:

| Written | Message |
| --- | --- |
| an attribute or a doc comment | "unsupported attribute" |
| `pub A` | "an `Enum!` variant has no visibility; remove it" |
| `A = 1` | "an `Enum!` variant has no discriminant; remove the `= …`" |
| one name twice, also as `a` and `r#a` | "duplicate variant `a`" |
| `type(u8)` | "expected identifier, found keyword `type`"; write `r#type` |
| `V { u8 }` | "a variant in braces holds named fields" |
| `V(a: u8)` | "a variant in parentheses holds bare types" |

A variant's name is an identifier. A sum with an `Index` or a `Symbol!("a b")` as a tag has no
`Enum!` form, so write it with `Sum!`.

## Syntax Grammar

```ebnf
EnumInput -> ( Variant ( `,` Variant )* `,`? )?

Variant   -> IDENTIFIER ( `(` TupleFields `)` | `{` NamedFields `}` )?
```

`TupleFields` and `NamedFields` are [those of `Struct!`](struct.md#syntax-grammar).

## Expansion

The macro runs the encoder of the derive:

```rust
// Enum! { Circle(f64), Square(f64) }
Sum![Field<Symbol!("Circle"), f64>, Field<Symbol!("Square"), f64>]
```

An empty body is `Void`. [The document on `HasFields`](../traits/has_fields.md#the-derive) has the
payload of each form of a variant. Two rules follow from it:

- **Some spellings are one type.** `V`, `V()`, `V {}`, and `V(Nil)` are the same, and so are
  `V { a: u32 }` and `V(Struct! { a: u32 })`. `cargo-cgp` prints the shortest one.
- **`V(u32)` and `V(Struct!(u32))` are two types.** The first has the bare payload, and the second
  a list with one entry.

The shape takes every variant.
[The derives that build or take apart an enum](../derives/derive_cgp_data.md#syntax) want one
unnamed field or none.

## Examples

This function builds any enum with these two variants:

```rust
use cgp::core::field::traits::FromFields;
use cgp::core::field::types::Either;
use cgp::prelude::*;

#[derive(HasFields)]
pub enum Value {
    Int(u64),
    Text(String),
}

pub fn from_shape<T>(shape: Enum! { Int(u64), Text(String) }) -> T
where
    T: FromFields<Fields = Enum! { Int(u64), Text(String) }>,
{
    T::from_fields(shape)
}

pub fn seven() -> Value {
    from_shape(Either::Left(7.into()))
}
```

[The document on sums](sum.md#expansion) says how `Left` and `Right` pick a variant.

## Known limitations

The two of [`Struct!`](struct.md#known-limitations) hold here too.
