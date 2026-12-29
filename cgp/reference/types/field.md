# `Field`

`Field<Tag, Value>` is a value with its name as a type. The [shape](../traits/has_fields.md) of a
struct has one for each field, and that of an enum one for each variant.

## Purpose

A `Product![String, u8]` says which types a struct holds, and not what they are called.
`Field<Symbol!("name"), String>` keeps the name beside the value, so that generic code can print
it, or find the field by it. The name exists only at compile time, and a `Field` is as large as
its value.

## Definition

```rust
pub struct Field<Tag, Value> {
    pub value: Value,
    pub phantom: PhantomData<Tag>,
}
```

The tag is a [`Symbol!`](../macros/symbol.md) for a named field or a variant, and an
[`Index`](index.md) for a tuple field. `Field` is not in the prelude. It comes from
`cgp::core::field::types`.

## Usage

The derives write the entries of a type, and [`Struct!`](../macros/struct.md) and
[`Enum!`](../macros/enum.md) name them. Only code that builds or reads a shape has a `Field` in
its hands:

```rust
use cgp::core::field::types::Field;
use cgp::prelude::*;

pub fn shout(name: Field<Symbol!("name"), String>) -> Field<Symbol!("name"), String> {
    name.value.to_uppercase().into()
}
```

- **`into()` or `Field::from` builds one** from the value. The tag has to be known from the
  expected type, or the error is an `E0282`.
- **`value` reads it.** There is no conversion back.
- **`==` and `{:?}` use the value alone.** Two fields with different tags are different types, so
  `==` between them is an `E0308`.
- **The text of the tag** comes from the type, as
  [the document on `Symbol!`](../macros/symbol.md#the-text-of-a-name) shows.

The impls of a walk match on `Field` in the head of a list, as
[this example](../traits/has_fields.md#examples) does.

## Known issues

- **A shape lacks common traits.** Severity: low. Confidence: confirmed. `Field` has `From`,
  `Debug`, `PartialEq`, and `Eq` alone, so `person.to_fields().clone()` fails (`E0277`), whatever
  the values allow. `Default`, `Copy`, `Hash`, and `PartialOrd` are missing as well. `Copy`,
  `Hash`, and `PartialOrd` are also missing on [`Cons` and `Nil`](../macros/product.md) and on
  [`Either` and `Void`](../macros/sum.md). Clone the struct and take its shape again. A fix would
  write the impls with a bound on the value alone.
