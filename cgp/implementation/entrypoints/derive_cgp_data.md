# The data derives: implementation

Eight derives read a struct or an enum, and each emits a part of the same items. The references on
[the data derives](../../reference/derives/derive_cgp_data.md),
[`HasField`](../../reference/traits/has_field.md), and
[`HasFields`](../../reference/traits/has_fields.md) have the syntax and the expansions.

`ItemCgpRecord` holds a struct and `ItemCgpVariant` an enum. Each has one method for each part,
and a derive calls the methods of its parts:

| Derive | Input | Methods |
| --- | --- | --- |
| `HasField` | a struct | `to_has_field_impls` |
| `HasFields` | either | `to_has_fields_impls`, and for an enum the function behind it |
| `BuildField` | a struct | `to_build_field_items` |
| `ExtractField` | an enum | `to_extract_field_items` |
| `FromVariant` | an enum | `to_from_variant_impls` |
| `CgpRecord` | a struct | `to_items`: `HasField`, `HasFields`, `BuildField`, and `to_delegate_impls` |
| `CgpVariant` | an enum | `to_items`: `HasFields`, `FromVariant`, `ExtractField`, and `to_delegate_impls` |
| `CgpData` | either | `to_items` of the type for the shape |

**The three wide derives also forward the wiring.** `to_delegate_impls` makes a partial type use
the wiring of the author's type, as [the
reference](../../reference/derives/derive_cgp_data.md#wiring-of-partial-types) describes.
`BuildField` and `ExtractField` leave these impls out, so an author can write a
`DelegateComponent` impl for such a partial type by hand. For an enum, `to_delegate_impls` builds
both extractors once more, to take their generics as they are.

## Fields and conversions

`HasField`, `HasFields`, and `FromVariant` write impls for the author's type alone. The tags, the
members, and the shapes come from [the encoder](type_level_macros.md#the-encoder), so an accessor,
a shape, and a builder cannot name a field in different ways.

**The conversions of `HasFields` bind reserved names,** such as `__field_0__` and `__rest__`. In a
pattern, a field's own name would mean a constant of that name, where the author's module has one.
The parameters `key`, `tag`, and `_tag` of other generated methods are not reserved, so such a
constant breaks [`HasField`](../../reference/traits/has_field.md#known-issues) and [the
derives with a tag](../../reference/derives/derive_cgp_data.md#known-issues).

**The conversions write each `Field` as a literal,** through `entry_expr` in the encoder. `Field`
implements `From`, but a call of `into()` would be wrong here. rustc prefers an `Into` bound of the
author's for such a call, and the derive then fails with an `E0308`.

## The companion is a clone

A builder or an extractor needs a type of its own, the **companion**. The derive clones the
author's item, renames it, and gives it one more parameter `__F{i}__: MapType` for each field or
variant. The [marker](../../reference/traits/map_type.md) in that parameter says what is stored in
the field's place.

The code is in `derive_builder/` and `derive_extractor/`. The second takes its helpers for
generics, and `derive_forwarding_impls`, from the first, so a change there reaches the enums too.

These parts of the clone are changed:

| Part | In the companion | Why |
| --- | --- | --- |
| the type's attributes | dropped, with one line of documentation in their place | a `#[derive]` is not repeated, and the line satisfies `missing_docs` |
| the attributes of a field or a variant | only its documentation stays | a helper such as `#[serde(…)]` belongs to a derive that the companion lacks |
| the type of a field or a payload | `<__F0__ as MapType>::Map<T>` | the marker decides what is stored |

Everything else stays: the visibility of the type and of its fields, the generics, and the `where`
clause. A `#[cfg]` needs no rule, since the compiler evaluates it before a derive sees its input.

**Other parts of the clone change their meaning, and the derives fail on them.** These are [known
issues](../../reference/derives/derive_cgp_data.md#known-issues), and no test has them.
`HasField`, `HasFields`, and `FromVariant` accept each input, because they clone nothing:

| In the author's type | In the companion | Error |
| --- | --- | --- |
| a default on a parameter | the markers follow it | "generic parameters with a default must be trailing" |
| `Self` in a field, a payload, or the `where` clause | means the companion | `E0308`, with `E0277` for the clause, and with `E0271` and `E0309` for a payload |
| an explicit discriminant | stands on a variant that now has a payload | `E0732`, also with a `#[repr]`, which the companion does not get |
| an `#[allow]` or a `#[derive(Debug)]` on the type | is gone | a denied lint such as `non_snake_case` or `missing_debug_implementations` |

An `#[allow]` on the module around the type does reach the companion.

**No companion implements `Debug`, `Clone`, or `PartialEq`,** which the reference records as an
issue too. An impl by hand can state the bound that it needs, as `F::Map<String>: Debug`.

## Names

`names.rs` builds `__Partial{Name}` and `__PartialRef{Name}`, without the `r#` of a raw name. An
enum `Shape` and a struct `RefShape` with a builder both ask for `__PartialRefShape`, so they
cannot stand in one module (`E0428`).

**`cargo-cgp` depends on the form of a companion.** It recognizes one by the impl of
`PartialData`, and pairs each marker with its field by the type `<M as MapType>::Map<…>`. A
companion without markers is known by the prefix `__Partial`. So a change of the prefix, or of how
a field is stored, needs a change in the crates `cargo-cgp-item-names` and
`cargo-cgp-rustc-partial` too.

The borrowed extractor's lifetime is called `'__a__` and not `'a`. An enum often has an `'a` of
its own, and a method's lifetime cannot shadow it (`E0496`). The enum's own parameters get the
bound `'__a__` on the companion, since `MapTypeRef::Map<'a, T>` asks for `T: 'a`. The accessors
have `where Self: '__a__` for the same reason.

## The one primitive of a builder

The derive emits `UpdateField<Tag, M>` for each field, and no `BuildField` or `TakeField`. The
impl takes the value for the new marker `M`, and returns what the old marker stored. One impl for
each field then serves every step between two markers:

- **`BuildField` and `TakeField`** are blanket impls in `cgp-field`, which fix both markers.
- **The optional fields** of `cgp-field-extra` use the same impl with the marker `IsOptional`.

A conversion of the stored value, as from a value to an `Option` of it, takes two updates, because
the new value has to be there before the old one comes back.

Each impl moves every other field into the new companion. The code for a record therefore grows
with the square of its fields.

## The impls for an enum

**Each associated type is written as a qualified projection,** such as
`<Self as ExtractField<Tag>>::Value`. In an impl for an enum, `Self::Value` could also mean a
variant called `Value`, and rustc refuses it as ambiguous. The companions repeat the variants'
names, so their impls need the projection as well. The impls for a struct keep `Self::Fields`,
since a struct has no variants. `extensible_variants/reserved_variant_names.rs` derives every part
for an enum with such names.

**`ExtractField` has one impl for each variant and each extractor,** and its `match` rebuilds
every other variant. The number of arms is twice the square of the variants, which makes a wide
enum slow to compile.

**The extra parameters of the borrowed extractor** are added in four files, for the enum itself
and for the impls on it. Two of them insert `__R__` before `'__a__`. The result is right, since
`syn` prints the lifetimes of a list of generics first.

### An enum without variants

The borrowed extractor of such an enum is a bare empty enum. Two rules of rustc ask for it:

- **Unused parameters are refused** (`E0392`), so `'__a__` and `__R__` are left out, in the enum
  and in each impl that names it.
- **A reference is never empty** (`E0004`), so the borrowed accessors and `to_fields_ref` write
  `match *self {}`. The owned ones match `self`.

### A variant without fields

`get_variant_payload` gives a `VariantPayload`: `Single` for one unnamed field, and `Empty` for
`V`, `V()`, and `V {}`. It refuses any other variant with `variant_shape_message`, which names the
fix. The payload of an empty variant is `Nil`, as in `HasFields`.

`VariantPayload` writes the patterns and the values, so no other code asks for the form of a
variant. The braces of `Self::V { .. }` and `Self::V {}` fit all three empty forms.

**Every payload in a borrowed extractor is a reference,** also the one of an empty variant, which
has nothing to borrow. The borrowed matchers of `cgp-dispatch` need that, since their `PromoteRef`
dereferences the payload:

- **The shared extractor** holds `&Nil`, which Rust promotes to a constant.
- **The mutable extractor** holds `Box::leak(Box::new(Nil))`, since Rust does not promote
  `&mut Nil`. Nothing is allocated, because `Nil` has no size.

The bare `Box` comes from [the caller's scope](../framework.md#names-from-the-callers-scope),
since `cgp` links no `alloc`, which [limits the derive in a `no_std`
crate](../../reference/derives/derive_cgp_data.md#known-limitations). The error for a missing one
stands on the variant, and belongs to the class [out-of-scope generated
name](../../errors/lowering/out-of-scope-generated-name.md).

## Spans

Each impl passes through [`override_item_span`](../spans.md), which moves the `impl`
keyword and the braces of its body onto what the author wrote. A conflict with an impl by hand
(`E0119`) is then marked there:

| Impl | Marked at |
| --- | --- |
| `HasField`, `UpdateField` | the field |
| `FromVariant`, `ExtractField` | the variant |
| any other, the forwarding included | the name of the type |

A missing field gains from the first row too. rustc lists the `HasField` impls that the struct
does have, and marks the field of each one. A tuple field has no name, so stable Rust marks the
first token of its declaration, such as `pub`, and a nightly the whole.

The macro's own tokens inside a body keep the span of the derive. An error on them is marked at
the derive's name, as the `E0509` for a type that implements `Drop`.

A companion needs no such step. Its fields and variants are the author's own tokens, and
`format_ident!` gives its name the span of the type's name.

## What no test covers

All of these work, as tried by hand:

- **A const parameter,** on a type with any of the derives.
- **Two lifetimes,** on a type with a builder or an extractor.
- **A type that `macro_rules!` writes,** with its name, field, and type from fragments. The tests
  have only a macro that writes the name, or passes a whole body on.
- **The refusal of an enum** by `BuildField` and `CgpRecord`, and of a struct by `ExtractField`
  and `FromVariant`. The tests have it for `HasField` and `CgpVariant`.
