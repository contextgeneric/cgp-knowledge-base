# Extensible data

An extensible-data call fails on the state of a builder or an extractor, or on a type without its
data derive, and the leaf names the struct or enum at fault.

## Leaves

These causes are named without the compiler. `data_cause` in `cargo-cgp-data` decides the one of a
requirement on extensible data. `unknown_field` names a field that an operation sets, takes, or
reads although the struct lacks it, which is [a missing field](fields.md#leads), and
`unset_field_read` a field that is read before the builder holds it. They ask their context for
[each fact](../architecture.md#the-compilers-context). Among this domain's own questions are which
operation a requirement is for, which state an update needs a field to be in, which builder steps
set a field, and which call takes a partial value.

An extensible-data bound is read off the partial value's presence markers, and names the field or
variant at fault: `[CGP-E118]` to `[CGP-E122]`, `[CGP-E124]`, `[CGP-E125]`, and `[CGP-E133]`. A
missing derive is `[CGP-E123]`, and a builder or extractor given where its struct or enum belongs is
`[CGP-E126]`. A builder step's call reaches the same leaves under the `[CGP-E051]` headline, and its
consumer calls on the builder reach the target's wiring through the
[re-rooting at a partial value's target](../typed-resolution/walk.md#re-rooting-at-another-context).

**A partial value's state comes from its definition.** A data derive's generated type stores each
member as `<M as MapType>::Map<…>`, which pairs every marker with its member, so the leaf can name
the target struct or enum rather than the generated type. The builder of a struct without fields and
the extractor of an enum without variants have no marker. The reader looks at the start of their
generated name, `__Partial`, before it asks for the `PartialData` impl that confirms any partial
value (`tests/ui/data/extensible-data/builder_step_needs_on_struct_without_fields.rs`,
`tests/ui/data/extensible-data/extract_from_enum_without_variants.rs`).

A builder that holds a field as optional gives `[CGP-E133]` to an operation that needs the field
unset or set, and to a `HasField` on it. The cause says which of the two states is needed
(`tests/ui/data/extensible-data/optional_builder_fields_in_other_states.rs`,
`tests/ui/data/extensible-data/builder_step_reads_optional_field.rs`). A finalize names every such
field, unless the builder lacks another one altogether, which comes first
(`tests/ui/data/extensible-data/finalize_build_on_optional_builder.rs`).

A `HasField` on a builder reads its marker for the field before the field leaf. A field that the
struct lacks is missing on the target struct
(`tests/ui/data/extensible-data/builder_step_reads_field_not_in_target.rs`). A builder that does
not hold the field gives `[CGP-E119]` on the target struct. The partial record carries a field of
that name, so the struct inspection would otherwise claim it present without the derive
(`tests/ui/data/extensible-data/builder_step_before_its_field.rs`). A builder that holds it with
another type gives the `[CGP-E112]` mismatch on the target, with the struct's own field type rather
than the partial record's `Map` of it
(`tests/ui/data/extensible-data/builder_step_reads_present_field_of_other_type.rs`).

## Leads

The leads name the struct or enum rather than the generated type:

| Leaf | Code | Reads as |
| --- | --- | --- |
| Field already set | `CGP-E118` | `` field `config` of `App` is already set `` |
| Field not set | `CGP-E119` | `` field `config` of `App` is not set `` |
| Absent variant | `CGP-E120` | `` missing variant `circle` on `Shape` `` |
| Variant not extracted | `CGP-E121` | `` variant `Circle` of `Shape` is not extracted `` |
| Variant of the wrong type | `CGP-E122` | `` variant `Foo` on `FooBarBaz` has type `u32`, but `u64` is required `` |
| Missing data derive | `CGP-E123` | `` `FooBar` does not implement `HasFields` `` |
| Variant already extracted | `CGP-E124` | `` variant `Circle` of `Shape` is already extracted `` |
| Field not optional | `CGP-E125` | `` field `foo` of `Context` is not optional `` |
| Builder or extractor in the wrong place | `CGP-E126` | `` an extractor of `FooBarBaz` does not implement `HasExtractor` `` |
| Fields held as optional | `CGP-E133` | `` field `port` of `App` is held as optional, but has to be unset `` |

## Helps

Most of these causes have a `help`:

| Case | `help` |
| --- | --- |
| Field already set (`CGP-E118`) | `` remove one of the steps that set `config`: `build_config` or `build_other_config` `` |
| Field not set (`CGP-E119`) | `` set `config` first, with `build_config` `` |
| The same under a finalize | `` set `database` before `finalize_build`, with `build_database` `` |
| Absent variant (`CGP-E120`), with a near miss | `` a similar variant exists on `Shape`: `Circle` `` |
| Missing data derive (`CGP-E123`) | `` add `#[derive(HasFields)]` to `FooBar` `` |
| Field not optional (`CGP-E125`) | `` call `to_optional` on the builder first to hold each field as optional, with `use cgp::extra::field::impls::ToOptional;` in scope `` |
| Extractor in the wrong place (`CGP-E126`) | `` call `downcast_fields` in place of `downcast` on an extractor, with `use cgp::core::field::impls::CanDowncastFields;` in scope `` |

The others have none. The cause of a payload of another type (`CGP-E122`) states both types, and
that of a variant still to extract (`CGP-E121`) or extracted twice (`CGP-E124`) names the variant.
The cause of a field held as optional (`CGP-E133`) states the state that the call needs.

A missing data trait's derive is offered only for a struct or enum the crate defines, of a kind each
derive accepts.

The `help`s of an unset field and of a field set twice name builder steps:

- **An unset field** gets one for each field that a step sets. The step whose own call fails is left
  out.
- **A field set twice** gets one only when at least two steps set it. One step beside a program's
  own trait over `BuildField` would name only one of the two
  (`tests/ui/data/extensible-data/hand_written_build_field_trait_field_set.rs`).

`[CGP-E118]` and `[CGP-E119]` carry the builder steps that set each field, for their `help`s. The
list holds each local trait with a builder-step marker that sets the field:

- **A field step:** its marker's tag names the field, by its position in a tuple struct
  (`tests/ui/data/extensible-data/builder_step_reads_tuple_field.rs`), and its blanket impl's
  `BuildField` value is the field's type
  (`tests/ui/data/extensible-data/builder_step_hint_other_field_type.rs`).
- **A record step:** its record holds a field of that name and type
  (`tests/ui/data/extensible-data/record_step_field_set_twice.rs`,
  `tests/ui/data/extensible-data/builder_steps_set_an_unset_field.rs`).
- **Left out:** an initializer, whose method lacks a receiver because it starts a build; a
  composite, whose marker lacks a field's tag or a record; and a program's own trait over
  `BuildField`, which lacks a marker
  (`tests/ui/data/extensible-data/hand_written_build_field_trait_field_set.rs`).

The two types are compared without their lifetimes, so a step that gives a `&'a str` is left out for
a `String` (`tests/ui/data/extensible-data/builder_step_hint_borrowed_value.rs`). An associated type
counts as the type that it stands for
(`tests/ui/data/extensible-data/builder_step_hint_associated_type.rs`). The value or the record
field can also hold a type or constant parameter of the step, which each call chooses.
`has_instance` then asks the solver whether some choice gives the field's type, so a step that gives
a `Vec<T>` is listed for a `Vec<u8>` and left out for a `String`
(`tests/ui/data/extensible-data/builder_step_hint_generic_value.rs`). A step is listed too when the
solver cannot settle that, as for an abstract type of the context. The bounds on the parameter are
not asked for. When the walk's seed is itself a builder step, `compute_leaves` leaves that step out
of each unset field's list. The step's own call fails, so the step cannot set the field first
(`tests/ui/data/extensible-data/builder_module_step_reads_own_field.rs`).

Routes to one cause that name different steps keep none of the step `help`s. A field that a builder
names and its struct lacks gets none either, since a merge can still leave another field unset.

## Tests

The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui). These tests cover
this document:

- [`cargo-cgp-data/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-data/tests):
  the sentence of each cause, the `help`s, and the step that a `help` leaves out, over the domain
  alone. `builder_cause.rs`, `variant_cause.rs`, and `missing_trait.rs` hold what each decision
  names, over a program given as lists: every pair of a required state and a found one, the variants
  that are missing, ruled out, or left, and the derive or the call that a `help` names.
- [`cargo-cgp-rustc-partial/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-partial/tests)
  and [`cargo-cgp-rustc-data-traits/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-data-traits/tests):
  what a builder or an extractor holds, read from the types that the derives generate, and which
  traits and derives belong to extensible data.
- [`cargo-cgp-rustc-context/tests/rustc_context/data_causes.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/rustc/cargo-cgp-rustc-context/tests/rustc_context/data_causes.rs):
  the cause of each unmet operation, over partial values that the compiler built.
- [`cargo-cgp-rustc-builder-steps/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-builder-steps/tests):
  the steps that set a field.
- [`cargo-cgp-rustc-data/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-data/tests):
  the facts that those decisions ask for: the operation of a requirement, the name of a tag, the
  state that an update needs, a similar variant, the calls that a program could make instead, and
  the types that a derive applies to.
- `tests/ui/data/extensible-data/`: the domain's causes.

## Source

- [`cargo-cgp-rustc-data-traits`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-data-traits)
  and [`cargo-cgp-rustc-partial`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-partial):
  the extensible-data traits, and `read_partial`.
- [`cargo-cgp-rustc-data`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-data):
  what the compiler answers about a requirement, about the calls that could take its place, and
  about a similar variant.
- [`cargo-cgp-rustc-builder-steps`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-builder-steps):
  the builder steps that set a field.
- [`cargo-cgp-data`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-data):
  the causes with their sentences, `help`s, and codes, and the decisions that name them, in
  `data_cause.rs`, `builder_cause.rs`, `variant_cause.rs`, and `missing_trait.rs`.
- [`cargo-cgp-partial`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-partial):
  the state of each field or variant of a builder or an extractor, and the words for the value.
