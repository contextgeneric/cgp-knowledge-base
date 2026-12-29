# `#[derive(HasFields)]`: implementation

`#[derive(HasFields)]` gives a struct or enum a whole-shape view by emitting the representation
impls (`HasFields`, `HasFieldsRef`, `FromFields`, `ToFields`, `ToFieldsRef`) that describe the type
as a single type-level product (for a struct) or sum (for an enum). This document covers how that
codegen works; for the accepted syntax and the full expansion, read the reference document
[reference/derives/derive_has_fields.md](../../reference/derives/derive_has_fields.md).

## Entry point

The macro is driven by the `derive_has_fields` function in
[cgp-macro-lib/src/derive_has_fields.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-lib/src/derive_has_fields.rs).
Unlike the other data derives it dispatches on shape at the entry point: it parses the input as a
`syn::Item` and branches on `struct` versus `enum`, rejecting anything else with a spanned "expect
body to be either a struct or enum" error:

```rust
let impls = match item {
    Item::Struct(item_struct) => ItemCgpRecord { item_struct }.to_has_fields_impls()?,
    Item::Enum(item_enum)     => derive_has_fields_impls_from_enum(&item_enum)?,
    _ => return Err(/* struct or enum */),
};
```

The struct path goes through `ItemCgpRecord`; the enum path calls the enum codegen helper directly.

## Pipeline

There is no multi-stage transform. Both paths call a single codegen helper,
`derive_has_fields_impls_from_struct` for a struct or `derive_has_fields_impls_from_enum` for an
enum, that emits the five representation impls. [The data derives](derive_cgp_data.md) share
`ItemCgpRecord`, and [the encoder](type_level_macros.md#the-encoder) gives the tags of the fields.

## Generated items

The derive emits five impls and leaves the type definition untouched. The load-bearing part is the
`Fields` associated type: a struct's fields become a [`Product`](../../reference/macros/product.md)
of [`Field<Tag, Value>`](../../reference/types/field.md) entries over the `Cons`/`Nil` list, and an
enum's variants become a [`Sum`](../../reference/macros/sum.md) of
`Field<Symbol!("Variant"), Payload>` entries over the `Either`/`Void` list. Named fields and variant
names are keyed by [`Symbol!`](../../reference/macros/symbol.md); tuple fields by
[`Index<N>`](../../reference/types/index.md).

```rust
// struct: a product
impl HasFields for Person {
    type Fields = Cons<Field<Symbol!("name"), String>, Cons<Field<Symbol!("age"), u8>, Nil>>;
}
// enum: a sum, terminated by Void
impl HasFields for Shape {
    type Fields = Either<Field<Symbol!("Circle"), Circle>, Either<Field<Symbol!("Rectangle"), Rectangle>, Void>>;
}
```

Alongside the shape type, the derive emits `HasFieldsRef` (the same product/sum with each value
borrowed under a fresh `'__a` lifetime) and the three conversions: `ToFields` builds the product/sum
from a value, `FromFields` destructures it back, and `ToFieldsRef` builds the borrowed form. For a
struct the conversions read `self.<field>.into()` into a `Cons(…)` chain and pattern-match `Cons(…)`
back into `Self { … }`; for an enum they match each concrete variant to its `Either` arm and back.
The `Fields` types come from [the encoder of the type-level
macros](type_level_macros.md#the-encoder), and the conversions from the same entries.

## Behavior and corner cases

**The enum conversions name their associated types through qualified projections.** `to_fields`
and `from_fields` name `<Self as HasFields>::Fields`, and `to_fields_ref` returns
`<Self as HasFieldsRef>::FieldsRef<'__a>`, since inside an impl for an enum a bare `Self::Fields`
could also name a variant called `Fields`, which `rustc` rejects as `ambiguous associated item`. The
struct conversions keep `Self::Fields`, since a struct has no variants to collide with.

A **tuple struct** has its fields keyed by `Index<N>` and chained into the usual product, a single
field included.

The **patterns of the conversions bind reserved names**, `__field_0__` and the like, `__field__`,
and `__rest__`. A field's own name in a pattern would mean a constant of that name where the module
has one.

A **unit struct** produces `Nil` as its `Fields`, and its conversions round-trip through the empty
product.

The type's **generic parameters and `where` clause** are threaded onto all five impls. A borrowed
field type appears verbatim in the product, and `HasFieldsRef` layers its own `'__a` borrow on top,
so a field of type `&'a Name` becomes `&'__a &'a Name` in `FieldsRef<'__a>`. The `HasFieldsRef`
associated type carries the `where Self: '__a` bound that every borrowed representation needs.

An **enum** accepts every variant shape, because the `HasFields` path only *describes* a variant
rather than deconstructing it, and so does not impose the single-unnamed-field requirement that the
extractor and `FromVariant` derives do. Each variant's fields become a `Payload`, as a struct's do:
a unit variant becomes `Nil`, a single-unnamed-field variant becomes its payload type directly, a
multi-field tuple variant becomes a product keyed by `Index<N>`, and a named-field variant becomes
a product keyed by `Symbol!`. The conversions follow: `Payload` gives the patterns and the
constructor for whichever shape each variant has, so a mixed-shape enum round-trips. The
consequence worth stating is that `#[derive(HasFields)]` alone succeeds on an enum where the
umbrella `#[derive(CgpData)]` would fail.

## Error spans

All five impls are keyed on the whole type, so each is re-spanned onto the struct or enum name the
user wrote rather than left at the derive's `call_site` span. A coherence conflict (`E0119`), such
as a hand-written `HasFields` impl clashing with the derived one, therefore lands its caret on the
type name instead of on the whole `#[derive(HasFields)]`. `derive_has_fields_impls_from_struct` and
`derive_has_fields_impls_from_enum` pass each finished impl through
[`override_item_span`](../README.md#spans), which
moves only the `impl`/`{ … }` boundary, the mechanism the
[`#[derive(HasField)]`](derive_has_field.md#error-spans) doc explains in full.
