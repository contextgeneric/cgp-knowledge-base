# Fields

A field that a provider or a getter reads is the cause when it is absent, underived, or of another
type, or when a read by value needs a `Copy` that its type lacks.

## Leaves

**A field name is decoded from the type,** so the replacement never needs the `--verbose` un-eliding
the [text path depends on](../driver/program.md#un-eliding-the-diagnostic).

**A "missing" `HasField` does not always mean an absent field.** The resolver inspects the struct
and its `Deref` chain to separate an absent field, a field present without the derive, a field on a
`Deref` target that has not derived it, and a field of the wrong type
([the projection rule](../typed-resolution/walk.md#an-impl-whose-trait-clauses-all-hold),
`[CGP-E004]`). Only named fields count: a tuple struct keys fields by `Index<N>`, so `Symbol!("0")`
on one is a missing field
([`symbol_tag_on_tuple_struct_check`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/fields/symbol_tag_on_tuple_struct_check.rs)).

A bare owned `#[implicit]` argument reads its field through `CopyField<UseContext>`, whose
`ValueGetter` impl requires the field's type to be `Copy`. When that `Copy` clause is the impl's
only failing clause, the `ValueGetter` node states the cause itself, `[CGP-E131]`, rather than the
`Copy` bound below it. That bound can sit below another `Copy` impl, as `String: Copy` below
`Option<String>: Copy`
([`implicit_copy_field_option_string`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/fields/implicit_copy_field_option_string.rs)).
These cases keep the walk going:

- **A missing field:** the `FieldGetter` clause fails too, and the walk reaches `[CGP-E110]`
  ([`implicit_copy_field_missing_call`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/implicit_copy_field_missing_call.rs)).
- **A `CopyField` over another getter:** the argument's name may not be the field's, so the
  `Copy` bound stays the leaf
  ([`implicit_copy_field_through_use_field`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/fields/implicit_copy_field_through_use_field.rs)).
- **A `CloneField` read:** its node states no cause. A field that is not `Clone` keeps the
  `Clone` bound as the leaf
  ([`implicit_clone_field_not_clone`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/fields/implicit_clone_field_not_clone.rs)).

A field of another type fails instead on the `Value` projection of that `ValueGetter`, or of
`CloneField<UseContext>`'s for `#[implicit(CloneField)]`. The leaf reads it as a `HasField`
projection's: the field type mismatch, `[CGP-E112]` under `[CGP-E004]`
([`field_type_mismatch_1`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/field-types/field_type_mismatch_1.rs),
[`implicit_clone_field_type_mismatch`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/field-types/implicit_clone_field_type_mismatch.rs)).
A getter over another getter keeps the `[CGP-E116]` associated-type leaf, since the argument's name
need not be the field's
([`implicit_copy_field_through_use_field_type_mismatch`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/field-types/implicit_copy_field_through_use_field_type_mismatch.rs)).

On a builder, the leaf names the struct that the builder builds
([`builder_step_source_owned_implicit`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_step_source_owned_implicit.rs)).
Its `help` borrows the field in the form of the field's type. It offers `CloneField` only when the
solver confirms `Clone`
([`implicit_copy_field_not_clone`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/fields/implicit_copy_field_not_clone.rs)).

## Leads

The leads read as follows:

| Leaf | Code | Reads as |
| --- | --- | --- |
| Absent field | `CGP-E110` | `` missing field `height` on `Rectangle` `` |
| Field without the derive | `CGP-E111` | `` `HasField` not derived for field `name` of `Person` `` |
| Field of the wrong type | `CGP-E112` | `` field `height` on `Rectangle` has type `i32`, but `f64` is required `` |
| Copied field not `Copy` | `CGP-E131` | `` the field `name` of `App` is read by value, and `String` is not `Copy` `` |

One corner of the wording is easy to break:

- **Several underived fields on one struct are one mistake,** since the derive emits an impl per
  field, so they coalesce into one cause over a tree that still ends at each field
  ([`base_area_2`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/fields/base_area_2.rs)).
  An underived field beside a missing one, or on another struct, stays apart
  ([`underived_and_missing_field`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/fields/underived_and_missing_field.rs)).

## Helps

**A fix is recorded only when it would work.** Adding a field is offered only for a struct with
named fields that already derives `HasField`, and not for a field a builder names, since a merge can
still leave another field unset
([`build_and_merge_missing_field`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/build_and_merge_missing_field.rs)).

- **A missing field** gets a `help` only when its struct has named fields and derives `HasField` for
  another field. A tuple struct cannot gain a named field, and a struct with no `HasField` impl may
  lack the derive as well, since a fieldless struct's derive generates nothing
  ([`tuple_struct_named_field`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/fields/tuple_struct_named_field.rs),
  [`check_providers_unwired_provider`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/providers/check_providers_unwired_provider.rs)).
  The type comes from the `Value = T` constraint beside the requirement, and is named only when
  every route to the field agrees.

A field read by value whose type is not `Copy` (`CGP-E131`) gets one `help`. It borrows the field
as `name: &str` for a `String`, `nick: Option<&str>` for an `Option<String>`, and `&T` otherwise. It
also offers `#[implicit(CloneField)]`, with its `use`, when the solver confirms `Clone`.

## Tests

- [`tests/ui/checks/check-trait-failure/fields/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/checks/check-trait-failure/fields),
  [`tests/ui/checks/check-trait-failure/field-types/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/checks/check-trait-failure/field-types),
  and [`tests/ui/hidden/unsatisfied-dependency/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/hidden/unsatisfied-dependency):
  the domain's causes, end to end.

## Source

- [`classify/field.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/resolve/classify/field.rs) and
  [`classify/copied_field.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/resolve/classify/copied_field.rs):
  the state of a field, and a read by value.
- [`classify/fix/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-driver/src/resolve/classify/fix):
  `required_type` and `near_miss`.
