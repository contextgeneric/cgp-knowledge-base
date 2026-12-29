# Fields

A field that a provider or a getter reads is the cause when it is absent, underived, or of another
type, when its struct is of another crate, or when a read by value needs a `Copy` that its type
lacks.

## Leaves

These causes are named without the compiler. `field_cause` in `cargo-cgp-fields` decides the one of
a requirement on a field, and `copied_field_not_copy` and `copied_field_type_mismatch` those of a
read by value. They ask their context for [each fact](../architecture.md#the-compilers-context).
Many of the questions are this domain's own, such as which fields a struct declares, what a type
dereferences to, which type an impl requires of a field, and which field a getter reads by value.

**A field name is decoded from the type,** so the replacement never needs the `--verbose` un-eliding
the [text path depends on](../driver/flags.md#un-eliding-the-diagnostic).

**A "missing" `HasField` does not always mean an absent field.** The resolver inspects the struct
and its `Deref` chain to separate an absent field, a field present without the derive, a field on a
`Deref` target that has not derived it, and a field of the wrong type
([the projection rule](../typed-resolution/walk.md#an-associated-type-of-another-type),
`[CGP-E004]`). Only named fields count: a tuple struct keys fields by `Index<N>`, so `Symbol!("0")`
on one is a missing field
(`tests/ui/checks/check-trait-failure/fields/symbol_tag_on_tuple_struct_check.rs`).

A field that an `Index<N>` tag names gets a field leaf only where it has another type. The leaf
names it by its position, ``field `0` on `Pair` ``
(`tests/ui/checks/check-trait-failure/field-types/tuple_field_type_mismatch.rs`). Where the struct
lacks the position, the requirement is an ordinary bound, `[CGP-E117]`, since no field could be
added by that name. A tag of the program's own names no field, so a field that is missing is an
ordinary bound there too. One of another type reads as an associated type, with the tag and both
types: ``associated type `Value` of `HasField<Volume>` on `App` is `u32`, but `u64` is required``
(`tests/ui/checks/check-trait-failure/field-types/own_tag_field_type_mismatch.rs`).

**A struct of another crate cannot get a field or a derive.** The leaf says so in place of the first
three cases, when the type that would hold the field is a struct with named fields from another
crate. That type is the first one along the `Deref` chain that declares the field, or the type
itself (`tests/ui/hidden/unsatisfied-dependency/field_of_type_from_another_crate.rs`). The sentence
does not tell a private field from an absent one, since neither helps the program. A wrapper whose
impl of `Deref` is generic reads in this way too. For an `Rc<Login>`, the leaf names the `Rc`,
although the derive is missing on `Login`.

**A field of another type is named on the struct that gives it.** The compiler settles the type that
the context gives for the field. The leaf then names the first type along the `Deref` chain that
declares the field with that type. A field of the same name that the context declares itself is
passed over, since `HasField` goes to the `Deref` target
(`tests/ui/checks/check-trait-failure/field-types/deref_field_type_mismatch.rs`). An impl of
`HasField` that the program writes can give a field that no struct declares. The leaf then names it
on the context, with the type of the impl
(`tests/ui/checks/check-trait-failure/field-types/hand_written_field_type_mismatch.rs`). It does the
same for a wrapper whose impl of `Deref` is generic, as `Shared<T>`'s is, since the reader follows
only an impl for the type itself
(`tests/ui/checks/check-trait-failure/field-types/generic_deref_field_type_mismatch.rs`).

**A field that is changed is read as well.** A `&mut` argument and a `&mut` getter require
`HasFieldMut`, whose supertrait is `HasField`. It also has a blanket impl for each type with
`DerefMut`. [The walk](../typed-resolution/walk.md#which-obligations-the-walk-follows) takes such a
requirement as the read of the field where the type does not give the field, so the cause is the one
of a read
(`tests/ui/hidden/unsatisfied-dependency/changed_field_missing_call.rs`). A context that gives the
field through `Deref` alone lacks `DerefMut`, which is then the cause
(`tests/ui/checks/check-trait-failure/fields/changed_field_missing.rs`).

**The form of an argument decides what a field of another type reads as.** For every form, a field
that is absent or underived is `[CGP-E110]` or `[CGP-E111]`. Where the form converts the field, the
requirement is a bound on the field's type, and the cause names that bound without the field:

| Argument | Requires of the field's type | A field of another type |
| --- | --- | --- |
| `&T`, `&mut T` | to be `T` | `[CGP-E112]` |
| `T`, read by value | to be `T`, and `T: Copy` | `[CGP-E112]`, or `[CGP-E131]` without `Copy` |
| `Option<&T>`, `Option<&mut T>` | to be `Option<T>` | `[CGP-E112]` |
| `MRef<'_, T>` | to be `T` | `[CGP-E112]` |
| `&str`, `&[T]` | `AsRef<str>`, `AsRef<[T]>` | `[CGP-E117]`, as `u32: AsRef<str>` |
| `&mut str`, `&mut [T]` | `AsMut<str>`, `AsMut<[T]>` | `[CGP-E117]`, as `u32: AsMut<str>` |
| `Option<&str>` | `OptionAsRef<str>` | `[CGP-E117]`, as `u32: OptionAsRef<str>` |

A getter trait requires the same for a slice. For `&str`, `&mut str`, and `Option<&str>`, it asks
for a `String`, or an `Option<String>`, and gets the `[CGP-E112]`.

**A read by value needs `Copy`.** A bare owned `#[implicit]` argument reads its field through
`CopyField<UseContext>`, whose `ValueGetter` impl requires the field's type to be `Copy`. When that
`Copy` clause is the impl's only failing clause, the `ValueGetter` node states the cause itself,
`[CGP-E131]`, rather than the `Copy` bound below it. That bound can sit below another `Copy` impl,
as `String: Copy` below `Option<String>: Copy`
(`tests/ui/checks/check-trait-failure/fields/implicit_copy_field_option_string.rs`). These cases
keep the walk going:

- **A missing field:** the `FieldGetter` clause fails too, and the walk reaches `[CGP-E110]`
  (`tests/ui/hidden/unsatisfied-dependency/implicit_copy_field_missing_call.rs`).
- **A `CopyField` over another getter:** the argument's name may not be the field's, so the `Copy`
  bound stays the leaf
  (`tests/ui/checks/check-trait-failure/fields/implicit_copy_field_through_use_field.rs`).
- **A `CloneField` read:** its node states no cause. A field that is not `Clone` keeps the `Clone`
  bound as the leaf
  (`tests/ui/checks/check-trait-failure/fields/implicit_clone_field_not_clone.rs`).

A field of another type fails instead on the `Value` projection of that `ValueGetter`, or of
`CloneField<UseContext>`'s for `#[implicit(CloneField)]`. The leaf reads it as a `HasField`
projection's: the field type mismatch, `[CGP-E112]` under `[CGP-E004]`
(`tests/ui/checks/check-trait-failure/field-types/field_type_mismatch_1.rs`,
`tests/ui/checks/check-trait-failure/field-types/implicit_clone_field_type_mismatch.rs`). A getter
over another getter keeps the `[CGP-E116]` associated-type leaf, since the argument's name need not
be the field's
(`tests/ui/checks/check-trait-failure/field-types/implicit_copy_field_through_use_field_type_mismatch.rs`).

**A read can be from an argument.** `#[implicit(in request)] name: String` puts the same
`ValueGetter` bound on the type of `request`, so the leaf names the field on that type
(`tests/ui/checks/check-trait-failure/fields/implicit_source_field_not_copy.rs`). `read_source`
tells such a read from one of the context, for the [`help`](#helps). It compares the type that has
the field with the context of the impl that asks for the read. A provider's impl serves the context
that its trait names, and the impl of a `#[cgp_fn]` is on the context itself. The bound has no
argument's name, and an argument of the context's own type, as `other: &Self`, reads as the context.

On a builder, the leaf names the struct that the builder builds
(`tests/ui/data/extensible-data/builder_step_source_owned_implicit.rs`).

## Leads

The leads read as follows:

| Leaf | Code | Reads as |
| --- | --- | --- |
| Absent field | `CGP-E110` | `` missing field `height` on `Rectangle` `` |
| Field of a struct of another crate | `CGP-E110` | `` the field `len` is not available on `Vec<u8>`, a type of another crate `` |
| Field without the derive | `CGP-E111` | `` `HasField` not derived for field `name` of `Person` `` |
| Field of the wrong type | `CGP-E112` | `` field `height` on `Rectangle` has type `i32`, but `f64` is required `` |
| Copied field not `Copy` | `CGP-E131` | `` the field `name` of `App` is read by value, and `String` is not `Copy` `` |

Several underived fields on one struct are one mistake, since the derive emits an impl per field.
They coalesce into one cause over a tree that still ends at each field
(`tests/ui/checks/check-trait-failure/fields/base_area_2.rs`). An underived field beside a missing
one, or on another struct, stays apart
(`tests/ui/checks/check-trait-failure/fields/underived_and_missing_field.rs`).

## Helps

The `help`s read as follows:

| Case | `help` |
| --- | --- |
| Absent field (`CGP-E110`) | `` add the field `name: String` to `Person` `` |
| A near miss | `` a similar field exists on `Person`: `first_name` `` |
| A tuple field's position | `` a field of the tuple struct `Pair` is keyed by `Index<0>`, not by `Symbol!("0")` `` |
| Field without the derive (`CGP-E111`) | `` add `#[derive(HasField)]` to `AppFields` `` |
| Copied field not `Copy` (`CGP-E131`) | `` borrow the field, as `nick: Option<&str>`, or clone it, as `#[implicit(CloneField)] nick: Option<String>` with `use cgp::core::field::impls::CloneField;` `` |

The derive goes on the struct that holds the field, which can be a `Deref` target of the context
(`tests/ui/checks/check-trait-failure/fields/field_via_deref.rs`). The other fixtures are
`tests/ui/checks/check-trait-failure/fields/missing_dependency.rs`,
`tests/ui/checks/check-trait-failure/fields/getter_use_field_typo.rs`, and those cited below.

A missing field (`CGP-E110`) gets a `help` only where adding the field would work. Its struct has
named fields and derives `HasField` for another field. An enum cannot have the field
(`tests/ui/checks/check-trait-failure/fields/enum_context_field.rs`), and a tuple struct cannot gain
a named one (`tests/ui/checks/check-trait-failure/fields/symbol_tag_not_a_tuple_position.rs`). When
the name is one of its positions, such as `0`, the `help` names the `Index<0>` that keys the field
(`tests/ui/checks/check-trait-failure/fields/symbol_tag_on_tuple_struct_check.rs`). A struct with no
`HasField` impl may lack the derive as well, since a fieldless struct's derive generates nothing
(`tests/ui/checks/check-trait-failure/providers/check_providers_unwired_provider.rs`). A field that
a builder names gets no `help` to add it. A merge can still leave another field unset
(`tests/ui/data/extensible-data/build_and_merge_missing_field.rs`), and a read would find the field
unset (`tests/ui/data/extensible-data/builder_step_reads_field_not_in_target.rs`). A struct of
another crate gets no `help` to add a field or a derive. Its similar field is named only where the
struct derives `HasField`, since the program can read no other one.

The field's type comes from the `Value = T` constraint beside the requirement, and is named only
when every route to the field agrees
(`tests/ui/checks/check-trait-failure/fields/same_named_getters_two_types.rs`). The tool erases the
lifetimes of that type. A type that borrows then reads as `&str`, which a struct cannot declare, so
the struct gets no `help` to add fields, also none for its other missing ones
(`tests/ui/checks/check-trait-failure/resolution/missing_field_of_borrowed_type.rs`,
`tests/ui/checks/check-trait-failure/resolution/every_lifetime_context_missing_borrowed_field.rs`).
The lifetime of a trait object has a default, and does not count.

A field read by value whose type is not `Copy` (`CGP-E131`) gets one `help`. It borrows the field as
`name: &str` for a `String`, `nick: Option<&str>` for an `Option<String>`, and `&T` otherwise. It
also offers `#[implicit(CloneField)]`, with its `use`, when the solver confirms `Clone`
(`tests/ui/checks/check-trait-failure/fields/implicit_copy_field_not_clone.rs`).

The clone keeps the source of the read. For a field of another argument, the `help` writes
`#[implicit(CloneField in ...)]`
(`tests/ui/hidden/unsatisfied-dependency/implicit_source_field_not_copy_call.rs`). Without the `in`,
the attribute would read the field from the context, which compiles where the context has a field of
the same name. Where two functions read the field from different sources, either attribute is wrong
for one of them, so the `help` names `CloneField` alone.

## Tests

The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui). These tests cover
this document:

- [`cargo-cgp-fields/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-fields/tests):
  the `help`s, the sentences, and what a merge of two routes keeps, over the domain alone.
  `field_cause.rs` and `copied_field.rs` hold what each decision names, over a program given as
  lists: the nearest type that declares a field, the facts that a missing field has for its `help`s,
  the read that states a cause, and what that read is from.
- [`cargo-cgp-rustc-borrow-shape/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-borrow-shape/tests):
  which types have a borrowed form of their own.
- [`cargo-cgp-rustc-context/tests/rustc_context/field_causes.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/rustc/cargo-cgp-rustc-context/tests/rustc_context/field_causes.rs)
  and [`cargo-cgp-rustc-context/tests/rustc_context/copied_field_causes.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/rustc/cargo-cgp-rustc-context/tests/rustc_context/copied_field_causes.rs):
  the cause and the fix facts of a field and of a read by value, over structs that the compiler
  built.
- [`cargo-cgp-rustc-fields/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-fields/tests):
  the facts about a field and about a getter that those decisions ask for, over types that the
  compiler built.
- `tests/ui/checks/check-trait-failure/fields/`, `tests/ui/checks/check-trait-failure/field-types/`,
  and `tests/ui/hidden/unsatisfied-dependency/`: most snapshots of the domain's causes.

## Source

- [`cargo-cgp-rustc-fields`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-fields):
  what the compiler answers about a struct's fields and a type's `Deref` target, in `field.rs`,
  about a read by value, in `copied_field.rs`, about the type that an impl requires of a field, in
  `required_type.rs`, and about a similar field and a tuple field's `Index`, in `near_miss.rs`.
- [`cargo-cgp-fields`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-fields):
  the causes with their sentences, `help`s, and codes, and the decisions that name them, in
  `field_cause.rs`, `find_issue.rs`, `copied_field.rs`, and `read_source.rs`.
- [`cargo-cgp-borrow-shape`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-borrow-shape):
  the borrowed form that the `help` on a copied field names.
- [`cargo-cgp-rustc-borrow-shape`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-borrow-shape):
  the reading of that form from a type.
