# `Index`

`Index<0>` is a number as a type. CGP uses it as the tag of a tuple field, which has a position
and no name.

## Definition

```rust
#[derive(Eq, PartialEq, Clone, Copy, Default)]
pub struct Index<const I: usize>;
```

It holds no data. `Display` and `Debug` print the number, without regard to a width in the format.
`Index` is not in the prelude. It comes from `cgp::core::field::types`.

## Usage

The derives tag the fields of a tuple struct with `Index<0>`, `Index<1>`, and so on, in
[`HasField`](../traits/has_field.md) and in the [shape](../traits/has_fields.md). An
[`#[implicit]`](../attributes/implicit.md) argument has a name, so it does not find a tuple field
by itself. Name the position in its getter, as `#[implicit(CopyField<UseField<Index<0>>>)]`, or in
the wiring of a getter trait:

```rust
use cgp::core::field::impls::UseField;
use cgp::core::field::types::Index;
use cgp::prelude::*;

#[cgp_getter]
pub trait HasCount {
    fn count(&self) -> u32;
}

#[derive(HasField)]
pub struct Tally(pub u32, pub String);

delegate_and_check_components! {
    Tally {
        CountGetterComponent: UseField<Index<0>>,
    }
}
```

By hand, `tally.get_field(PhantomData::<Index<0>>)` reads the same field.

**A wrong position is a compile error,** and never a panic. rustc says that
`Tally: HasField<Index<5>>` is not satisfied (`E0277`), and lists the positions that exist. For a
struct with one field, rustc takes the tag from the only impl, so the error is an `E0308`, "expected
`0`, found `5`". `Symbol!("0")` is a name and not a position, so it fails in the same way.

An `Index` has its text through `Display`, and not through `StaticString`, as
[the document on `Symbol!`](../macros/symbol.md#the-text-of-a-name) says.
