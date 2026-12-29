# The `shape` AST stack

The `shape` stack is the pair of AST types behind the [`Struct!`](../entrypoints/struct.md) and
[`Enum!`](../entrypoints/enum.md) macros, the encoder that they share with the field derives and
the builder, and the two helper functions that read and check a shape's fields. Each type holds the
`syn` form a declaration of the same body would hold, a `syn::Fields` for `StructType` and a list
of `syn::Variant` for `EnumType`, so that its `eval` can run the
[`#[derive(HasFields)]`](../entrypoints/derive_has_fields.md) encoder unchanged. The entrypoint
documents cover what the macros produce; this document covers the types.

## `StructType`

`StructType` holds `fields: syn::Fields`. Its `Parse` impl is a call to `parse_shape_fields`, and its
`eval` calls `struct_shape(&self.fields, &TokenStream::new())`, passing no reference
prefix because a shape names owned field types. The derive passes `&'__a` there to build its
borrowed `FieldsRef` shape; a user writes the borrow into each field type instead.

```rust
// Struct!(u64, String) parses to
Fields::Unnamed(FieldsUnnamed { unnamed: [u64, String], .. })
// and evals to
Cons<Field<Index<0>, u64>, Cons<Field<Index<1>, String>, Nil>>
```

## `EnumType`

`EnumType` holds `variants: Punctuated<Variant, Comma>`. Its `Parse` impl reads one variant at a time
through a local `parse_variant`, collecting the names to reject a duplicate, and builds each
`syn::Variant` with no attributes and no discriminant. Its `eval` calls
`enum_shape(&self.variants, &TokenStream::new())`.

`parse_variant` exists because `syn::Variant::parse` discards a `pub` and accepts a discriminant,
both of which a shape must reject. It reads the attributes, the visibility check, the name, the
fields through [`parse_variant_fields`](#parse_shape_fields-and-parse_variant_fields), and the
discriminant check, in that order.

## The encoder

The encoder describes each field once, so that a shape, a pattern, and a constructor cannot
disagree on a field's name, its place, or the order:

- **`Entry`** has a field's tag, its type, the member that reaches it, the reserved name that a
  pattern binds, and its span. `field_entries` gives the entries of any `syn::Fields`, and the
  builder's impls and [`#[derive(HasField)]`](../entrypoints/derive_has_field.md) use them too.
- **`Payload`** is what a struct or a variant holds: `Bare` for the one unnamed field of a variant,
  and `List` for anything else. A struct is always a `List`: a walk over the fields reads `Cons`
  and `Nil`, and no trait could tell a bare type from a list for it. The two constructors,
  `of_struct` and `of_variant`, are the only place with this rule. Its methods write the type in a
  shape, the value, the pattern, and the constructor.
- **`cons_type`, `cons_expr`, and `either_type`** fold a list, also for
  [`Product!`](../entrypoints/product.md), `product!`, and [`Sum!`](../entrypoints/sum.md). The
  conversions of an enum nest `Either` by themselves, since the depth is the variant's position.

The derives of `types/cgp_data/` depend on this stack, and not the other way round.

## `parse_shape_fields` and `parse_variant_fields`

Both functions, in
[functions/shape/parse_fields.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/functions/shape/parse_fields.rs),
run one loop over comma-separated entries into a `syn::Fields`, and differ only in where the form
comes from. `parse_shape_fields` reads a `Struct!` body: the first entry decides the form, a later
entry of the other form is reported as mixed, and an empty body is `Fields::Unit`.
`parse_variant_fields` reads the inside of an `Enum!` variant's braces or parentheses, whose
delimiter fixes the form: an entry of the other form is reported against that delimiter, and an
empty list keeps its form, so `V {}` and `V()` stay `Fields::Named` and `Fields::Unnamed`. The loop
classifies each entry with `peek_named_entry`, parses it with `Field::parse_named` or
`Field::parse_unnamed`, and ends by calling `validate_shape_fields`.

`peek_named_entry` works on a fork so it consumes nothing. It skips the entry's outer attributes and
visibility, then reads the entry as named when the next tokens are an identifier or `_` followed by
a single `:`, excluding `::`. On the same fork it reports two mistakes that `syn`'s type parser
would otherwise reject with a less useful message: a keyword followed by a single `:`, which
`peek(Ident)` does not match, and a literal where the field type should start.

## `validate_shape_fields`

`validate_shape_fields`, in
[functions/shape/validate_fields.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/functions/shape/validate_fields.rs),
rejects, in field order, a field attribute (through `reject_non_empty_attributes`), any visibility
other than `Visibility::Inherited`, the `_` name, and a name seen earlier in the same body. Names are
compared after `unraw`, matching the `Symbol::from_ident` tagging that would otherwise give two
fields the same tag. Both macros call it, so a field rule cannot differ between a `Struct!` body and
an `Enum!` variant.

## Tests

- [shape_macro_parsing/struct_form.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/shape_macro_parsing/struct_form.rs)
  pins the form `StructType` reads each body as.
- [shape_macro_parsing/enum_variants.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/shape_macro_parsing/enum_variants.rs)
  pins the shape `EnumType` gives each variant, including that `V()` and `V {}` keep their
  delimiter's form.
- [parser_rejections/struct_macro.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/parser_rejections/struct_macro.rs)
  and
  [parser_rejections/enum_macro.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/parser_rejections/enum_macro.rs)
  pin every rejection message of `parse_shape_fields`, `parse_variant_fields`,
  `validate_shape_fields`, and `parse_variant`.
- The `shape_macros` target of `cgp-tests` pins what `eval` produces; its files are indexed in the
  [`Struct!`](../entrypoints/struct.md#tests) and [`Enum!`](../entrypoints/enum.md#tests) entrypoint
  documents.

## Source

- The AST types live in
  [cgp-macro-core/src/types/shape/](https://github.com/contextgeneric/cgp/tree/main/crates/macros/cgp-macro-core/src/types/shape):
  `StructType` in `struct_type.rs`, `EnumType` with `parse_variant` in `enum_type.rs`, and the
  encoder in `entry.rs`, `encode.rs`, and `list.rs`.
- The helpers live in
  [cgp-macro-core/src/functions/shape/](https://github.com/contextgeneric/cgp/tree/main/crates/macros/cgp-macro-core/src/functions/shape),
  and `reject_non_empty_attributes` in
  [cgp-macro-core/src/functions/reject_attributes.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/functions/reject_attributes.rs).
