# `#[derive(FromVariant)]`: implementation

`#[derive(FromVariant)]` emits just the variant-construction slice of the variant machinery: one
`FromVariant` impl per variant, so an enum can be built generically from any single variant
addressed by a type-level tag. This document covers how that codegen works; for the accepted syntax
and the full expansion, read the reference document
[reference/derives/derive_from_variant.md](../../reference/derives/derive_from_variant.md).

## Entry point

The macro is driven by the `derive_from_variant` function in
[cgp-macro-lib/src/derive_from_variant.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-lib/src/derive_from_variant.rs).
It parses the input into a `syn::ItemEnum`, wraps it in an `ItemCgpVariant`, and calls
`to_from_variant_impls`, the same method the enum path of `#[derive(CgpData)]` uses for its
constructor slice:

```rust
let variant = ItemCgpVariant { item_enum };
let item_impls = variant.to_from_variant_impls()?;
```

Applying the derive to a non-enum item fails at `syn::parse2`.

## Pipeline

There is no multi-stage transform. `ItemCgpVariant::to_from_variant_impls` forwards to the single
codegen helper `derive_from_variant_from_enum`, which walks the enum's variants and emits one
constructor impl each. The [`cgp_data` AST stack](../asts/cgp_data.md) documents `ItemCgpVariant`
and the `Symbol` field-tag type.

## Generated items

The derive emits one [`FromVariant`](../../reference/traits/from_variant.md) impl per variant and
nothing else: no companion type and no presence tracking, making it the simplest derive in the
family. Each impl is keyed by the [`Symbol!`](../../reference/macros/symbol.md) of the variant's
name, takes the variant's payload as the associated `Value`, and wraps it in the variant:

```rust
impl FromVariant<Symbol!("Circle")> for Shape {
    type Value = Circle;
    fn from_variant(
        _tag: PhantomData<Symbol!("Circle")>,
        value: <Self as FromVariant<Symbol!("Circle")>>::Value,
    ) -> Self {
        Self::Circle(value)
    }
}
```

The `PhantomData<Tag>` argument exists only to let a caller select which variant to build when
several `FromVariant` impls are in scope. The `FromVariant` trait itself is defined in the field
crate; the derive supplies only the per-variant impls.

## Behavior and corner cases

**The payload type is a qualified projection.** The `from_variant` parameter is written
`<Self as FromVariant<Tag>>::Value`, not `Self::Value`: inside an impl for an enum, `Self::Value`
could also name a variant called `Value`, which `rustc` rejects as `ambiguous associated item`.

The enum's generic parameters are threaded onto every impl. A variant with no fields, in any of its
three forms, gets `type Value = Nil`, binds the ignored parameter as `_`, and builds itself as
`Self::V {}`, the braced form that builds a unit, an empty tuple, and an empty struct variant alike;
the payload handling is shared with the extractor through `VariantPayload`, described in
[`derive_extract_field`](derive_extract_field.md#behavior-and-corner-cases). This derive emits no
`HasFields` representation impls and no extractor, which come from
[`#[derive(HasFields)]`](derive_has_fields.md) and
[`#[derive(ExtractField)]`](derive_extract_field.md). `FromVariant` is purely the construction
slice, included wholesale by [`#[derive(CgpVariant)]`](derive_cgp_variant.md) and
[`#[derive(CgpData)]`](derive_cgp_data.md).

## Error spans

Each per-variant impl is re-spanned onto the variant it constructs, so a coherence conflict
(`E0119`) with a hand-written `FromVariant` impl lands its caret on the variant the user wrote
rather than on the whole `#[derive(FromVariant)]`. `derive_from_variant_from_enum` passes each
finished impl through
[`override_item_span`](../README.md#spans), moving
only the `impl`/`{ … }` boundary, the mechanism the
[`#[derive(HasField)]`](derive_has_field.md#error-spans) doc explains in full.

## Known issues

Like the extractor derive, `#[derive(FromVariant)]` requires every variant to have one unnamed
field or no fields. A multi-field or struct-style variant with fields makes the macro fail with
`variant_shape_message`'s message, which names the variant, its fields, and the payload struct that
fixes it, with no per-variant opt-out.
The requirement is described alongside the extractor's in
[`derive_extract_field`](derive_extract_field.md#known-issues), and the reference document records
its user-visible form.
