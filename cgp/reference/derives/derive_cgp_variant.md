# `#[derive(CgpVariant)]`

`#[derive(CgpVariant)]` is [`#[derive(CgpData)]`](derive_cgp_data.md) for an enum alone.

## Purpose

The derive makes an enum an **extensible variant**: generic code can build a value from any one
variant, convert it to and from its shape, and match it variant by variant. `CgpData` on an enum
emits the same impls. Write `CgpVariant` where the name should say that the type is an enum.

## Syntax

```rust
use cgp::prelude::*;

#[derive(CgpVariant)]
pub enum Shape {
    Circle(Circle),
    Rectangle(Rectangle),
}
```

A struct is refused with ``expected `enum` ``. [`CgpData`](derive_cgp_data.md) has the
[rule on the variants](derive_cgp_data.md#syntax), the parts that the derive includes, the
[wiring](derive_cgp_data.md#wiring-of-partial-types) of the extractors, an example, and the types
that it refuses.
