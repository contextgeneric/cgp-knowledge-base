# `#[derive(CgpRecord)]`: implementation

`#[derive(CgpRecord)]` is `#[derive(CgpData)]` restricted to structs: it emits the full
extensible-record machinery (the per-field getters, the representation impls, and the incremental
builder) and refuses non-struct input. This document covers the entry point and its shared codegen;
for the accepted syntax and the full expansion, read the reference document
[reference/derives/derive_cgp_record.md](../../reference/derives/derive_cgp_record.md).

## Entry point

The macro is driven by the `derive_cgp_record` function in
[cgp-macro-lib/src/cgp_record.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-lib/src/cgp_record.rs).
It parses the input into an `ItemCgpRecord` and calls `to_items`:

```rust
let record: ItemCgpRecord = parse2(body)?;
let items = record.to_items()?;
```

`ItemCgpRecord::Parse` parses a `syn::ItemStruct`, so applying the derive to an enum or other item
fails at parse time. This is the only behavioral difference from `#[derive(CgpData)]` on a struct,
which reaches the same `to_items` through `ItemCgpData`.

## Pipeline and generated items

There is no multi-stage transform. `ItemCgpRecord::to_items` concatenates three slices in a fixed
order: the per-field `HasField`/`HasFieldMut` getters, the five representation impls (`HasFields`,
`HasFieldsRef`, `FromFields`, `ToFields`, `ToFieldsRef`), and the incremental builder items
(`__Partial{Name}`, `HasBuilder`, `IntoBuilder`, `PartialData`, `FinalizeBuild`, then per-field
`UpdateField` and `HasField`). These are exactly the outputs of
[`#[derive(HasField)]`](derive_has_field.md), [`#[derive(HasFields)]`](derive_has_fields.md), and
[`#[derive(BuildField)]`](derive_build_field.md) respectively; this document does not repeat their
item shapes. `ItemCgpRecord::to_delegate_impls` then appends the partial record's forwarding impls,
which [`derive_cgp_data`](derive_cgp_data.md#pipeline) describes and `#[derive(BuildField)]` alone
leaves out.

The record's corner cases (`Symbol!` versus `Index<N>` tagging, and generic threading) are the same
as those building blocks describe, because `CgpRecord` runs the same helpers. Error spans are
inherited the same way: each generated impl is already re-spanned onto the token it derives from (a
per-field impl onto its field, a whole-struct impl onto the struct name), so a coherence conflict
points there rather than at the whole `#[derive(CgpRecord)]`, as
[`#[derive(HasField)]`](derive_has_field.md#error-spans) explains. The [`cgp_data` AST
stack](../asts/cgp_data.md) documents `ItemCgpRecord` and its methods, and
[`derive_cgp_data`](derive_cgp_data.md) covers the umbrella derive this is a restriction of.
