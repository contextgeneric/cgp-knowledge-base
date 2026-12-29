# `MapFields`

`MapFields<Mapper>` rewrites every entry of a type-level list through one [marker](map_type.md).
The list is a [`Product!`](../macros/product.md) or a [`Sum!`](../macros/sum.md).

## Purpose

Some generic code needs a second list that differs from the first in every entry alike, such as a
list of providers with each one wrapped. CGP does this in
[`PipeMonadic`](../providers/monad_providers.md) and in
[`BuildAndMergeOutputs`](../providers/dispatch_combinators.md).

## Definition

```rust
pub trait MapFields<Mapper> {
    type Mapped;
}
```

`Mapped` is the list with `Mapper::Map<T>` in the place of each `T`. The length, the order, and
the end stay. The trait comes from `cgp::core::field::traits`.

## Examples

```rust
use cgp::core::field::impls::IsOptional;
use cgp::core::field::traits::MapFields;
use cgp::prelude::*;

type Fields = Product![String, u16, bool];
type Optional = <Fields as MapFields<IsOptional>>::Mapped;
```

`Optional` is `Product![Option<String>, Option<u16>, Option<bool>]`. A marker of your own is a
type with an impl of `MapType`. Without the impl, the error is "`Wrapped: MapType` is not
satisfied" (`E0277`).

## Limits

- **Types alone.** `MapFields` changes no value.
  [`TransformMapFields`](map_type.md#the-transforms) does that for a partial record.
- **Whole entries.** In the shape of a struct, an entry is a `Field`. `Struct! { a: u8 }` becomes
  a list of `Option<Field<…, u8>>`, and not of `Field<…, Option<u8>>`.
- **No other operation on lists.** CGP has none that appends an entry or joins two lists. Write a
  trait with an impl for `Cons` and one for `Nil`, as
  [the document on `Product!`](../macros/product.md#a-walk-over-a-list) shows.
  [`ConcatPath`](../types/path_cons.md#joining-two-paths) joins paths.
