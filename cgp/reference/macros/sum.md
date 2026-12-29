# `Sum!`, `Either`, and `Void`

`Sum![A, B, C]` is a choice between types: a value holds one of them. `Either` and `Void` are the
types behind it.

## Purpose

Generic code cannot match on an enum that it does not know. A `Sum!` is a first alternative and
the rest, so two impls serve any number of alternatives. [`HasFields`](../traits/has_fields.md)
describes an enum in this way, with one entry for each variant.

You rarely write a `Sum!` yourself. A derive writes the one of an enum, and [`Enum!`](enum.md)
names it in code. Where the alternatives are known, a plain `enum` is easier to read.
[`Product!`](product.md) is the counterpart that holds a value for every entry.

## Syntax

The macro takes a list of types, which may be empty and may end with a comma:

```rust
type Token = Sum![u32, String, bool];
```

```ebnf
SumInput -> ( Type ( `,` Type )* `,`? )?
```

There is no macro for a value. The constructors of `Either` write one, as below, and for a derived
enum [`FromVariant`](../traits/from_variant.md) and
[`to_fields`](../traits/has_fields.md#definition) build it.

## Expansion

`Sum![A, B, C]` becomes nested cells, which end in `Void`:

```rust
Either<A, Either<B, Either<C, Void>>>
```

These are the two cells. Code that names one imports it from `cgp::core::field::types`, since the
prelude has only the macro:

```rust
#[derive(Eq, PartialEq, Debug, Clone)]
pub enum Either<Head, Tail> {
    Left(Head),
    Right(Tail),
}

#[derive(Eq, PartialEq, Debug, Clone)]
pub enum Void {}
```

`Left` picks the first alternative, and each `Right` skips one:

```rust
let number: Token = Either::Left(1);
let text: Token = Either::Right(Either::Left("hi".to_string()));
let flag: Token = Either::Right(Either::Right(Either::Left(true)));
```

## The end of a sum

A sum ends in `Void`, an enum without variants, because an empty choice has no value. An empty
record has one, which is why a product ends in `Nil`. `Sum![]` is `Void` itself.

**`Void` makes a match complete without a wildcard.** Nobody can have a value of it, so the
compiler knows that the end of the list is never reached. A new alternative takes that place, and
every match that does not handle it stops compiling.

The [extractor](../traits/extract_field.md) uses the same type for each variant that it has ruled
out. Once all are, `finalize_extract` ends the match. `finalize_extract_result` also turns a
`Result<T, Void>` into the `T`.

## Matching by position

A match on a sum that you own needs no arm for `Void`. Behind a reference it does, since Rust
counts every reference as a possible value:

```rust
use cgp::core::field::types::Either;
use cgp::prelude::*;

type Token = Sum![u32, bool];

fn weight(token: Token) -> u32 {
    match token {
        Either::Left(number) => number,
        Either::Right(Either::Left(_)) => 1,
    }
}

fn weight_ref(token: &Token) -> u32 {
    match token {
        Either::Left(number) => *number,
        Either::Right(Either::Left(_)) => 1,
        Either::Right(Either::Right(void)) => match *void {},
    }
}
```

Without the last arm, `weight_ref` fails with an `E0004`, and the note "`Void` is uninhabited but
is not being matched by value, so a wildcard `_` is required". The star in `match *void {}` is
needed for the same reason.

The borrowed shape of an enum, from `to_fields_ref`, is a sum that you own, with references
inside. It needs no such arm.

## Walking a sum

A trait walks any sum with one impl for `Either`, which tries the first alternative or asks the
rest, and one for `Void`, which never runs:

```rust
use core::fmt::Display;

use cgp::core::field::types::{Either, Void};
use cgp::prelude::*;

pub trait Describe {
    fn describe(&self) -> String;
}

impl<Head: Display, Tail: Describe> Describe for Either<Head, Tail> {
    fn describe(&self) -> String {
        match self {
            Either::Left(head) => head.to_string(),
            Either::Right(tail) => tail.describe(),
        }
    }
}

impl Describe for Void {
    fn describe(&self) -> String {
        match *self {}
    }
}
```

Such code does not know the names of the variants, unless the entries are
[`Field`](../types/field.md)s, as in the shape of an enum. The
[extractor](../traits/extract_field.md) asks for a variant by its name instead, as [extensible
variants](../../concepts/extensible-variants.md) explains.

## Reading an error

- **The number of `Right`s** says which alternative a value or a pattern means.
- **`E0308` on a constructor** often means a wrong depth. `Either::Right(true)` for a
  `Sum![u32, bool]` gives "expected `Either<bool, Void>`, found `bool`", since a `Left` is
  missing.
- **The order counts, and one entry is still a sum.** `Sum![A, B]` is another type than
  `Sum![B, A]`, and `Sum![T]` is `Either<T, Void>`, and not `T`.
