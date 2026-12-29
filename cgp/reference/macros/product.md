# `Product!`, `Cons`, and `Nil`

`Product![A, B, C]` is a list of types, and `product![a, b, c]` is a value with one entry for each
of them. `Cons` and `Nil` are the types behind both.

## Purpose

Generic code cannot take a tuple apart, since each length of a tuple is a type of its own. A
`Product!` is a first entry and the rest, so two impls serve every length. CGP uses it in two
places:

- **The shape of a struct:** [`HasFields`](../traits/has_fields.md) lists all fields of a struct
  as one `Product!`. A derive writes it, and [`Struct!`](struct.md) names it in code.
- **A pipeline of providers:** [`PipeHandlers`](../providers/handler_combinators.md) and its
  relatives take their steps as a `Product!`. This is where you write one yourself.

Take a tuple or a struct when no generic code walks the entries. [`Sum!`](sum.md) is the
counterpart for a choice between types.

## Syntax

Both macros take a list that may be empty and may end with a comma. `Product!` takes types, and
`product!` takes expressions:

```rust
type Row = Product![u32, String, bool];

let row: Row = product![1, "hi".to_string(), true];
```

```ebnf
ProductInput -> ( Type ( `,` Type )* `,`? )?

ProductExpr  -> ( Expression ( `,` Expression )* `,`? )?
```

**The two names differ only in case,** and each fails in the place of the other:

| Written | Error |
| --- | --- |
| `Product![1, 2]` as a value | "expected one of: `for`, parentheses, `fn`, …", the tokens that a type can begin with |
| `Product![x, y]` as a value | "the usage of `Product!` is likely invalid in expression context" |
| `product![u32, bool]` as a type | `E0214`, "parenthesized type parameters may only be used with a `Fn` trait" |

**In a pattern, write `Cons` and `Nil`.** `product![a, b]` happens to work there for plain names,
but not for `mut a`, `ref a`, or `a @ 1`, and CGP does not promise it.

## Expansion

`Product![A, B, C]` and `product![a, b, c]` become nested cells, which end in `Nil`:

```rust
Cons<A, Cons<B, Cons<C, Nil>>>

Cons(a, Cons(b, Cons(c, Nil)))
```

An empty list is `Nil`. These are the two cells:

```rust
#[derive(Eq, PartialEq, Clone, Default, Debug)]
pub struct Cons<Head, Tail>(pub Head, pub Tail);

#[derive(Eq, PartialEq, Clone, Default, Debug)]
pub struct Nil;
```

Code that names a cell imports it from `cgp::core::field::types`, since the prelude has only the
macros. `Nil` also ends the characters of a [`Symbol!`](symbol.md) and the segments of a
[path](../types/path_cons.md), and it is the payload of an enum variant without fields.

## Examples

### A walk over a list

A trait walks any list with one impl for `Nil`, and one for `Cons` that asks the rest of the list
for the same trait:

```rust
use cgp::core::field::types::{Cons, Nil};
use cgp::prelude::*;

pub trait Len {
    const LEN: usize;
}

impl Len for Nil {
    const LEN: usize = 0;
}

impl<Head, Tail: Len> Len for Cons<Head, Tail> {
    const LEN: usize = 1 + Tail::LEN;
}

const ROW_LEN: usize = <Product![u32, String, bool] as Len>::LEN; // 3
```

[The document on `HasFields`](../traits/has_fields.md#examples) walks the fields of a struct with
their names. [`MapFields`](../traits/map_fields.md) rewrites every entry of a list.

### A pipeline

The steps run from left to right:

```rust
use cgp::extra::handler::{CanCompute, ComputerComponent, PipeHandlers};
use cgp::prelude::*;

#[cgp_computer]
pub fn double(value: u64) -> u64 {
    value * 2
}

#[cgp_computer]
pub fn describe(value: u64) -> String {
    format!("got {value}")
}

pub struct App;

delegate_components! {
    App {
        ComputerComponent: PipeHandlers<Product![Double, Describe]>,
    }
}
```

`App.compute(PhantomData::<()>, 5)` gives `got 10`.

## Reading an error

A mismatch of two lists (`E0308`) prints both chains. The note below it replaces what agrees with
`_`, so the entry that is left is the wrong one. This is the note for a function that takes
`Product![u32, bool, u8]` and gets a `Product![u32, u8, u8]`:

```text
= note: expected struct `Cons<_, Cons<bool, _>>`
           found struct `Cons<_, Cons<u8, _>>`
```

- **`Nil` against a `Cons`** means that one list is shorter.
- **`Either` against a `Cons`** means that a [sum](sum.md) stands in the place of a product.
- **The order counts.** `Product![A, B]` and `Product![B, A]` are different types.
- **One entry is still a list.** `Product![T]` is `Cons<T, Nil>`, and not `T`.

A list of more than about 120 entries
[passes Rust's `recursion_limit`](../traits/has_fields.md#known-limitations).
