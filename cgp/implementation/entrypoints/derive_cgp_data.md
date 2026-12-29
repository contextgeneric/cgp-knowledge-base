# `#[derive(CgpData)]`: implementation

`#[derive(CgpData)]` is the umbrella extensible-data derive: applied to a struct it emits the full
record machinery, applied to an enum the full variant machinery, dispatching on shape and reusing
the same codegen as the shape-specific `#[derive(CgpRecord)]` and `#[derive(CgpVariant)]`. This
document covers how that composition works; for the accepted syntax and the full expansion, read the
reference document
[reference/derives/derive_cgp_data.md](../../reference/derives/derive_cgp_data.md).

## Entry point

The macro is driven by the `derive_cgp_data` function in
[cgp-macro-lib/src/cgp_data.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-lib/src/cgp_data.rs).
It parses the input into an `ItemCgpData` and calls `to_items`:

```rust
let data: ItemCgpData = parse2(body)?;
let items = data.to_items()?;
```

`ItemCgpData` is an enum of `Record(ItemCgpRecord)` or `Variant(ItemCgpVariant)`; its `Parse` impl
routes a `struct` to the record arm and an `enum` to the variant arm, rejecting anything else with
"expect body to be either a struct or enum". Its `to_items` forwards to the wrapped type's
`to_items`, so `CgpData` on a struct emits exactly what `#[derive(CgpRecord)]` emits and `CgpData`
on an enum exactly what `#[derive(CgpVariant)]` emits. The two shape-specific derives are `CgpData`
restricted to one shape. See the [`cgp_data` AST stack](../asts/cgp_data.md) for those types.

## Pipeline

There is no multi-stage transform; the composition happens inside the two `to_items` methods.

- **`ItemCgpRecord::to_items`** (the struct path) concatenates three slices in order: the per-field
  `HasField`/`HasFieldMut` getters (the [`#[derive(HasField)]`](derive_has_field.md) output), the
  five representation impls (the [`#[derive(HasFields)]`](derive_has_fields.md) output), and the
  incremental builder items (the [`#[derive(BuildField)]`](derive_build_field.md) output).
- **`ItemCgpVariant::to_items`** (the enum path) concatenates three slices in order: the five
  representation impls over a sum (the enum path of [`#[derive(HasFields)]`](derive_has_fields.md)),
  the per-variant `FromVariant` constructors (the [`#[derive(FromVariant)]`](derive_from_variant.md)
  output), and the incremental extractor items (the
  [`#[derive(ExtractField)]`](derive_extract_field.md) output).

Each path then appends the forwarding impls, which neither building block emits:
`ItemCgpRecord::to_delegate_impls` calls `derive_delegate_impls` in
`derive_builder/delegate_impls.rs` for the record's partial record, and
`ItemCgpVariant::to_delegate_impls` calls `derive_extractor_delegate_impls` in
`derive_extractor/delegate_impls.rs` for each of the enum's two extractors, built by
`derive_extractor_enum` and `derive_extractor_enum_ref` so the impls take their generics as they
are. Both share `derive_forwarding_impls`, which emits a `DelegateComponent` impl whose `Delegate`
is the type itself and an `IsProviderFor` impl that requires the type's own, each spanned on the
type's name, as
[`#[derive(CgpData)]`](../../reference/derives/derive_cgp_data.md#wiring-of-partial-types)
describes. `#[derive(BuildField)]` and `#[derive(ExtractField)]` call only their slices, so their
partial types lack the forwarding.

Each slice is documented in the entrypoint linked beside it; because `CgpData` reuses those exact
methods, this document does not repeat the item shapes and points to them instead.

## Generated items

For a struct, the fixed emission order is: the `HasField`/`HasFieldMut` getters per field, then
`HasFields`, `HasFieldsRef`, `FromFields`, `ToFields`, `ToFieldsRef`, then the builder block: the
`__Partial{Name}` struct, which carries a `#[doc]` line so `missing_docs` does not report it,
`HasBuilder`, `IntoBuilder`, `PartialData`, `FinalizeBuild`, then the
per-field `UpdateField` and `HasField` impls, and last the partial record's `DelegateComponent` and
`IsProviderFor` impls. For an enum: `HasFields`, `HasFieldsRef`,
`FromFields`, `ToFields`, `ToFieldsRef`, then one `FromVariant` per variant, then the extractor
block: the `__Partial{Name}` and `__PartialRef{Name}` enums, `PartialData` for each,
`HasExtractor`/`HasExtractorRef`/`HasExtractorMut`, `FinalizeExtract` for each, then the per-variant
`ExtractField` impls for both, and last the two forwarding impls of each extractor.

The two views this composes are the *representation* view (the `HasFields` product or sum,
convertible with `FromFields`/`ToFields`) and the *incremental* view (the `__Partial…` companion
type that tracks per-field presence or per-variant possibility in its type parameters). The reserved
companion names are `__Partial{Name}` and, for the borrowed extractor, `__PartialRef{Name}`. The
full item shapes live in the building-block entrypoint documents linked above.

## Behavior and corner cases

Field tagging follows the same rule as the whole family: a named struct field or an enum variant is
keyed by [`Symbol!`](../../reference/macros/symbol.md), and a tuple-struct field by
[`Index<N>`](../../reference/types/index.md), so a tuple-struct record exposes `Field<Index<0>, _>`
entries and `UpdateField<Index<0>, _>` impls rather than symbol tags. The type's generic parameters
and `where` clause are threaded onto every generated impl and onto the `__Partial…` companion types.

The shape-specific corner cases are inherited from the building blocks rather than introduced here:
a variant with no fields carries the payload `Nil`, and an enum with a variant of several or named
fields fails in the extractor and `FromVariant` codegen (see
[`derive_extract_field`](derive_extract_field.md) and
[`derive_from_variant`](derive_from_variant.md)). `CgpData` on such an enum therefore fails the
same way, because it runs the same helpers.

Error spans are inherited the same way. Because `CgpData` runs exactly the slice helpers, each
generated impl is already re-spanned onto the token it derives from (a per-field impl onto its
field, a per-variant impl onto its variant, and a whole-type impl onto the struct or enum name), so
a coherence conflict points at that token rather than at the whole `#[derive(CgpData)]`. The
mechanism is documented under [`#[derive(HasField)]`](derive_has_field.md#error-spans) and repeated
in each slice's Error spans section.
