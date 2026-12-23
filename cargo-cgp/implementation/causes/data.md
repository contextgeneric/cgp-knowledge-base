# Extensible data

An extensible-data call fails on the state of a builder or an extractor, or on a type without its
data derive, and the leaf names the struct or enum at fault.

## Leaves

An extensible-data bound is read off the partial value's presence markers, and names the field or
variant at fault: `[CGP-E118]` to `[CGP-E122]`, `[CGP-E124]`, and `[CGP-E125]`, with `[CGP-E123]`
for a missing derive and `[CGP-E126]` for a builder or extractor given where its struct or enum
belongs. A builder step's call reaches the same leaves under the `[CGP-E051]` headline, and its
consumer calls on the builder reach the target's wiring through the
[re-rooting at a partial value's target](../typed-resolution/walk.md#re-rooting-at-another-context).

**A partial value's state comes from its definition.** A data derive's generated type stores each
member as `<M as MapType>::Map<…>`, which pairs every marker with its member, so the leaf can name
the target struct or enum rather than the generated type.

A `HasField` on a builder reads its marker for the field before the field leaf. A builder that does
not hold the field gives `[CGP-E119]` on the target struct. The partial record carries a field of
that name, so the struct inspection would otherwise claim it present without the derive
([`builder_step_before_its_field`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_step_before_its_field.rs)).
A builder that holds it with another type gives the `[CGP-E112]` mismatch on the target, with the
struct's own field type rather than the partial record's `Map` of it
([`builder_step_reads_present_field_of_other_type`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_step_reads_present_field_of_other_type.rs)).

## Leads

The extensible-data leaves, `CGP-E118` to `CGP-E126`, name the struct or enum rather than the
generated type: `` field `port` of `Config` is not set ``.

## Helps

- **A missing data trait's derive** is offered only for a struct or enum the crate defines, of a
  kind each derive accepts.

Most state causes carry no `help`.

A builder's state causes are the exception, since a builder step can set the
field:

- **An unset field** (`CGP-E119`) gets `` set `config` first, with `build_config` ``, or
  `` set `database` before `finalize_build`, with `build_database` `` under a finalize, for each
  field a step sets. The step whose own call fails is left out.
- **A field set twice** (`CGP-E118`) gets a `help` only when at least two steps set it:
  `` remove one of the steps that set `config`: `build_config` or `build_other_config` ``. One step
  beside a program's own trait over `BuildField` would name only one of the two
  ([`hand_written_build_field_trait_field_set`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/hand_written_build_field_trait_field_set.rs)).

`[CGP-E118]` and `[CGP-E119]` carry the builder steps that set each field, for their `help`s. The
list holds each local trait with a builder-step marker that sets the field:

- **A field step:** its marker's tag names the field, and its blanket impl's `BuildField` value is
  the field's type
  ([`builder_step_hint_other_field_type`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_step_hint_other_field_type.rs)).
- **A record step:** its record holds a field of that name and type
  ([`record_step_field_set_twice`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/record_step_field_set_twice.rs),
  [`builder_steps_set_an_unset_field`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_steps_set_an_unset_field.rs)).
- **Left out:** an initializer, whose method lacks a receiver because it starts a build; a
  composite, whose marker lacks a field's tag or a record; and a program's own trait over
  `BuildField`, which lacks a marker
  ([`hand_written_build_field_trait_field_set`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/hand_written_build_field_trait_field_set.rs)).

A step is also listed when its value or record field holds a type parameter, a type that cannot be
compared. When the walk's seed is itself a builder step, `compute_leaves` leaves that step out of
each unset field's list. The step's own call fails, so the step cannot set the field first
([`builder_module_step_reads_own_field`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_module_step_reads_own_field.rs)).
The fixtures are in
[`data/extensible-data/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/data/extensible-data).

[The leaves](README.md#the-leaf-shapes) say which steps the list holds. Routes to one cause that
name different steps keep none of the step `help`s. A field a builder names that its struct lacks
gets none either, since a merge can still leave another field unset.

## Tests

- [`tests/ui/data/extensible-data/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/data/extensible-data):
  the domain's causes, end to end.

## Source

- [`resolve/data/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-driver/src/resolve/data):
  the extensible-data traits and `read_partial`.
- [`classify/data.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/resolve/classify/data.rs) and
  [`classify/fix/near_miss.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/resolve/classify/fix/near_miss.rs):
  the leaf, and a similar variant.
