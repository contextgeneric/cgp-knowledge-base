# `#[derive(CgpRecord)]`

`#[derive(CgpRecord)]` is [`#[derive(CgpData)]`](derive_cgp_data.md) for a struct alone.

## Purpose

The derive makes a struct an **extensible record**: generic code can read its fields by tag,
convert it to and from its shape, and build it field by field. `CgpData` on a struct emits the
same impls. Write `CgpRecord` where the name should say that the type is a struct.

## Syntax

```rust
use cgp::prelude::*;

#[derive(CgpRecord)]
pub struct Person {
    pub first_name: String,
    pub last_name: String,
}
```

An enum is refused with ``expected `struct` ``. [`CgpData`](derive_cgp_data.md) has the tags of
the fields, the parts that the derive includes, the
[wiring](derive_cgp_data.md#wiring-of-partial-types) of the partial record, an example, and the
types that it refuses.
