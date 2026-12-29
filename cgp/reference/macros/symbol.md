# `Symbol!`, `Chars`, and the text of a name

`Symbol!("name")` is a string as a type. CGP uses it as the tag that names a field or a variant.
`Symbol` and `Chars` are the types behind it, and `StaticString`, `StaticFormat`, and `Display`
turn it back into text.

## Purpose

A provider asks for a field by its name, and the compiler picks the impl for it. So the name has
to be a type, as in `HasField<Symbol!("width")>` beside `HasField<Symbol!("height")>`. Two symbols
are the same type when their strings are equal.

Most code never writes a symbol. [`#[implicit]`](../attributes/implicit.md), the
[getter macros](cgp_auto_getter.md), and the derives make it from the name of an argument, a
method, or a field. You write one in these places:

- **Wiring a getter to a field of another name,** with [`UseField`](../providers/use_field.md), as
  in the [example](#examples).
- **A bound or a read by hand,** as [`HasField`](../traits/has_field.md) shows.
- **A field that holds a runtime provider,** with [`UseDyn`](../providers/use_dyn.md).

A tuple field has no name, so its tag is an [`Index`](../types/index.md). `Symbol!("0")` is
another type than `Index<0>`.

## Syntax

The macro takes one string literal. A raw string and an escape stand for the characters that they
mean:

```rust
Symbol!("first_name")
Symbol!(r"raw")        // the same type as Symbol!("raw")
Symbol!("")
```

```ebnf
SymbolInput -> STRING_LITERAL
```

- **Anything else is refused** with `expected string literal`: a name, a number, `b"a"`, and also
  `concat!(…)` and `stringify!(…)`, which Rust does not expand first. A `$name:literal` of
  `macro_rules!` works.
- **A raw name has no `r#` in its tag.** The field `r#type` has the tag `Symbol!("type")`.
- **A symbol is a type, and not a value.** `let tag = Symbol!("name");` fails with "the usage of
  `Symbol!` is likely invalid in expression context", and an `E0369` and an `E0308` after it. Pass
  the tag as `PhantomData::<Symbol!("name")>`. Such a `PhantomData` can also be copied, compared,
  and printed with `{:?}`, which a `Symbol` value cannot.

## Expansion

The string becomes a list of its characters, with its length in front:

```rust
// Symbol!("abc")
Symbol<3, Chars<'a', Chars<'b', Chars<'c', Nil>>>>
```

Stable Rust does not allow a `&str` as a const parameter, and it allows a `char`. These are the
two types, which hold no data:

```rust
pub struct Symbol<const LEN: usize, Chars>(pub PhantomData<Chars>);

pub struct Chars<const CHAR: char, Tail>(pub PhantomData<Tail>);
```

**`LEN` counts bytes, as `str::len` does.** `Symbol!("世界")` has the length 6 and two characters.
Rust cannot compute the length from the list where a const parameter is needed, so the macro
writes it down. [`StaticString`](#the-text-of-a-name) needs it for the size of a buffer.

The macro is in the prelude. The types come from `cgp::core::field::types`.

## Examples

A getter reads the field of its own name, unless the wiring names another one:

```rust
use cgp::core::field::impls::UseField;
use cgp::prelude::*;

#[cgp_getter]
pub trait HasName {
    fn name(&self) -> &str;
}

#[derive(HasField)]
pub struct Person {
    pub first_name: String,
}

delegate_and_check_components! {
    Person {
        NameGetterComponent: UseField<Symbol!("first_name")>,
    }
}
```

## The text of a name

Generic code gets the text of a tag in one of three ways:

| Way | Gives | Tags | Import |
| --- | --- | --- | --- |
| `Tag::default().to_string()` | a `String`, through `Display` | `Symbol!`, `Index` | none |
| `Tag::VALUE` of `StaticString` | a `&'static str`, as a constant | `Symbol!` | `cgp::core::field::traits` |
| `Tag::fmt(f)` of `StaticFormat` | the text in a `Formatter`, without a value of the tag | `Symbol!` | `cgp::core::base::traits` |

**Take `StaticString` for the names of fields and variants.** It costs nothing at runtime. Take
`Display` when a tag can also be an `Index`, as in the shape of a tuple struct:

```rust
use core::fmt::Display;

use cgp::core::field::traits::StaticString;
use cgp::prelude::*;

pub fn field_name<Tag: StaticString>() -> &'static str {
    Tag::VALUE
}

pub fn any_field_name<Tag: Default + Display>() -> String {
    Tag::default().to_string()
}
```

`StaticFormat` is what `Display` calls. Name it for a wrapper that holds only a
`PhantomData<Tag>`.

`Nil` implements `StaticString` and `StaticFormat` as the empty string. A list of `Chars` without
its `Symbol` has no `StaticString`, since it lacks the length.

## Reading an error

rustc prints a symbol character by character. This context lacks the field `width`:

```rust
use cgp::prelude::*;

#[cgp_component(AreaCalculator)]
pub trait CanCalculateArea {
    fn area(&self) -> f64;
}

#[cgp_impl(new RectangleArea)]
impl AreaCalculator {
    fn area(&self, #[implicit] width: f64, #[implicit] height: f64) -> f64 {
        width * height
    }
}

#[derive(HasField)]
pub struct Rectangle {
    pub height: f64,
}

delegate_and_check_components! {
    Rectangle {
        AreaCalculatorComponent: RectangleArea,
    }
}
```

The help of the `E0277` names both tags. Its paths are left out here:

```text
help: the trait `HasField<Symbol<5, Chars<'w', Chars<'i', Chars<'d', Chars<'t', Chars<_, Nil>>>>>>>` is not implemented for `Rectangle`
      but trait `HasField<Symbol<6, Chars<'h', Chars<'e', Chars<'i', Chars<'g', Chars<_, Chars<'t', Nil>>>>>>>>` is implemented for it
```

The `_` stands for a character that both tags have at the same place, here the `h`.
[`cargo cgp check`](../../../cargo-cgp/reference/usage.md) prints the name instead, in the
headline ``[CGP-E001] missing field `width` on `Rectangle` ``.

A misspelled name looks the same, since `Symbol!("firstName")` and `Symbol!("first_name")` are two
types without a relation.

## Known limitations

- **A long name.** Every character nests the type once, so Rust's `recursion_limit` of 128 ends
  it. A field may have 126 characters, and `StaticString::VALUE` works up to 121. A longer field
  name fails with an `E0320`. A longer `VALUE` fails with an `E0080` or an `E0275`, and the
  `E0080` comes from `cargo build` alone, while `cargo check` passes. The crate can raise the
  limit. That does not save a field with a name of 200 characters, on which rustc 1.98 crashes. A
  redesign needs strings as const parameters.
- **A suffix is ignored.** `Symbol!("abc"foo)` is `Symbol!("abc")`. It reads no wrong field, so
  the macro has no check for it.
- **A letter with a combining accent.** Rust normalizes the name of a field, and the macro takes
  its string as it is. A `Symbol!("é")` that spells the letter with two characters misses the
  field `é`. Type it as one character. The case is too rare for a dependency that normalizes.
- **A width or a precision has no effect** on `Display`, so `{:>6}` does not pad. Format the
  `StaticString::VALUE` or the `to_string()`. `Display` writes one character after the other, and
  does not know the whole text.
