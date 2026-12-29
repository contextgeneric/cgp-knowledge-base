# Extensible data

An operation on an extensible record or enum (a builder, an extractor, a cast, a builder step, or a
provider that builds or matches one) is applied to a value whose fields or variants are not in the
state the operation needs, or to a type that lacks the data derive it needs, so the compiler rejects
a bound on a generated partial type (`E0277`, `E0271`, `E0599`, or `E0308`).

## What triggers it

CGP's extensible-data operations track each field's or variant's state in a type. A data derive
generates a **partial** companion for each struct and enum, `__PartialPerson<F0, F1>` for a
`Person { first_name, last_name }`, with one [`MapType`](../../reference/traits/map_type.md) marker
parameter per field or variant: `IsPresent` for a field a builder holds or a variant an extractor
may still yield, `IsNothing` for a field not yet set, `IsVoid` for a variant ruled out, and
`IsOptional` for a field an optional builder holds as an `Option`. Every
[builder](../../reference/traits/has_builder.md) and
[extractor](../../reference/traits/extract_field.md) operation, and every
[cast](../../reference/traits/cast.md) built on them, is implemented only for the marker
configurations where it is valid, so an operation applied in the wrong state has no impl. The
failure is an
[acceptable](../../implementation/writing-guide.md#documenting-failure-modes)
one: the derive cannot know which operations the program will apply, and the compiler checks each
one against the state the program reaches. The shapes differ in which state is wrong.

### Fields set twice or taken early

A builder accepts a field only while it is unset, and gives one back only once it is set:

```rust
use cgp::core::field::traits::{BuildField, HasBuilder};
use cgp::prelude::*;

#[derive(CgpData)]
pub struct Person {
    pub first_name: String,
    pub last_name: String,
}

let _ = Person::builder()
    .build_field(PhantomData::<Symbol!("first_name")>, "Alice".to_owned())
    .build_field(PhantomData::<Symbol!("first_name")>, "Bob".to_owned()); // set twice
```

The same mistake reaches a builder through a merge: `build_from` copies every field of its source,
so two sources that share a field set it twice, and a `BuildWithHandlers` list with two steps for
one field does the same. An optional builder's `set` has the matching rule: it needs the field held
as optional, which a core builder from `builder()` never does until `to_optional()` converts it.

### A field the struct does not declare

`build_field` for a field the struct lacks, or a `build_from` or `BuildAndMergeOutputs` source that
carries a field the target lacks (often a field renamed on one side), names a field the builder has
no slot for. A `build_from` source whose field has another type than the target's fails too.

### A builder finalized too early

`finalize_build` is implemented only once every field is set, so a builder finalized with a field
unset fails, and so does a `BuildWithHandlers` list without a step for one field.

### Builder steps out of order

A builder step from [`#[builder]`](../../reference/attributes/builder.md) runs on a partial record,
so the same markers decide where it applies. A step that reads a field before an earlier step builds
it fails at its source function's `HasField` bound:

```rust
#[cgp_fn]
#[builder(database => build_database)]
pub fn connect_database(&self, #[implicit] config: &Config) -> Database { /* ... */ }

let _ = App::builder().build_database(); // `config` is not built yet
```

A step that builds a field twice, and a chain that leaves a field absent, fail as `build_field` and
`finalize_build` do. A partial record forwards every component to the record, so a step whose
component the record lacks fails on the record's own table. A provider that reads a context field
serves a step only once that field is built. A component wired to `UseDyn` does not serve a step,
because its field holds a trait object over the record rather than the partial record. A
[`#[cgp_module]`](../../reference/macros/cgp_module.md) step depends on the whole module trait. A
module function that reads a field therefore keeps the module's other steps from running before that
field is built. Two [`#[cgp_builder]`](../../reference/macros/cgp_builder.md) chains that end in
different partial records compile at the composite's definition and fail at every call.

### Repeated extraction and incomplete matches

An extractor yields each variant once, and its remainder finalizes only once every variant is ruled
out. Extracting a variant from a remainder that already ruled it out fails, as does finalizing a
remainder that may still hold a variant, the mistake a `MatchWithHandlers` list without an arm for
one variant makes:

```rust
delegate_components! {
    App {
        ComputerComponent: MatchWithHandlers<
            Product![ExtractFieldAndHandle<Symbol!("Circle"), HandleFieldValue<ComputeArea>>],
        >, // no arm for `Shape::Rectangle`
    }
}
```

### Casts between enums that do not match

An upcast needs every variant of the source in the target, and a downcast every variant of the
target in the source, each with the same payload type. A variant one side lacks, or a variant whose
payload type differs, has no conversion:

```rust
use cgp::core::field::impls::CanUpcast;
use cgp::prelude::*;

#[derive(CgpData)]
pub enum Small {
    Foo(u64),
    Bar(String),
}

#[derive(CgpData)]
pub enum Big {
    Foo(u64), // no `Bar`
}

let _: Big = Small::Foo(1).upcast(PhantomData::<Big>);
```

Constructing an enum by a tag it lacks (`Shape::from_variant(PhantomData::<Symbol!("circle")>, …)`)
fails the same way. So does calling `downcast` on the remainder an earlier downcast returns: the
remainder is an extractor, not the enum, and an extractor takes `downcast_fields`.

### Missing derives and `Default`

Each operation needs the traits a derive supplies: `HasFields` (from `#[derive(HasFields)]`) to walk
a shape, `HasExtractor` (from `#[derive(ExtractField)]`) to match an enum, `HasBuilder` (from
`#[derive(BuildField)]`) to build a struct. An operation on a type without the derive fails, whether
it is called directly (`upcast`, `build_from` from a source without `HasFields`), required by a
provider's bound, or required by a `#[cgp_auto_dispatch]` trait called on an enum without
`#[derive(CgpData)]`. The defaulted operations (`build_with_default`, `finalize_with_default`) also
need `Default` for every field they leave unset.

### A view of every lifetime on a borrowed enum

A bound that needs a borrowed view of an enum's fields for every lifetime
(`for<'b> Value::FieldsRef<'b>: Debug`) holds only for an enum that outlives every borrow, as
[`HasFieldsRef`](../../reference/traits/has_fields.md#known-limitations) records as a limitation.
An enum that borrows does not, whether through a lifetime parameter or through a type argument
such as `&'a str`. `UseDispatch`'s walk for a borrowed receiver or argument bounds
`ExtractorRef<'__a__>` the same way, so such an enum dispatches by reference only as `'static`, as
[`#[derive_dispatch]`](../../reference/attributes/derive_dispatch.md#known-limitations) records.
Each bound fails the check with a bare
[`E0477`](../rust-codes.md#types-that-do-not-live-long-enough) on the entry, one for each type
that borrows.

## The raw diagnostic

The compiler reports the bound the operation could not satisfy, on the generated partial type, so
the message names the operation's trait and the marker list rather than the mistake. This is a
surfaced class in that the cause is encoded in the output, but it is never stated. Its shapes:

- **`E0271` on a builder's marker**: a field set twice or taken while unset reads
  ``type mismatch resolving `<__PartialPerson<…> as UpdateField<…>>::Mapper == IsNothing` ``, with
  ``note: expected this to be `IsNothing` `` on the derive. A merged field of another type is an
  `E0271` on the `Value` of `BuildField` instead, and a variant of another type one on the `Value`
  of `FromVariant`. Both state the two types. `set` on a strict builder gives two, on
  `Mapper == IsOptional` and on the `Output`.
- **`E0277` on a partial type**: a missing field reads
  ``the trait bound `__PartialEmployee<IsPresent, IsNothing>: UpdateField<…>` is not satisfied``,
  followed by the `UpdateField` impls that exist, one per declared field; an incomplete match
  behind a bound, as a provider or `FinalizeExtract::finalize_extract(…)` has it, reads
  ``the trait bound `__PartialShape<IsVoid, IsPresent>: FinalizeExtract` is not satisfied``, with
  a help naming the configuration that does implement it; an upcast into an enum that lacks a
  variant reads ``the trait bound `Big: FromVariant<Symbol<3, …>>` is not satisfied``, and a
  downcast to a variant that the source lacks, or that the chain has tried, or a variant extracted
  twice from an enum with three or more,
  ``the trait bound `__PartialFooBar<IsVoid, IsPresent>: ExtractField<Symbol<3, …>>` is not satisfied``.
- **`E0599`**: a finalize too early reads "no method named `finalize_build` found", labelled with
  the partial type, and an incomplete match that calls the method reads "no method named
  `finalize_extract` found for enum `__PartialShape<…>`" in the same way. A missing derive reads
  "the method `upcast` exists for enum `Small`, but its trait bounds were not satisfied", with a
  note that `HasFields` and `HasExtractor` must be implemented. A missing import of
  `FinalizeExtractResult` reads "no method named `finalize_extract_result` found for enum
  `Result<T, E>`", with a help that names the trait. `downcast` on a remainder reads as a missing
  derive does, and so do `to_optional` on an optional builder, `finalize_optional` on a strict
  one, and `finalize_with_default` with a type that has no `Default`, which the message does not
  name.
- **`E0599` on a builder step's method call**: a step called before the field it reads reads
  ``the method `build_database` exists for struct `__PartialApp<IsNothing, IsNothing, IsNothing>`, but its trait bounds were not satisfied``,
  with ``the trait `ConnectDatabase` must be implemented``, which names the source function's trait
  but not the field. Called through the trait path, `BuildDatabase::build_database(App::builder())`,
  the same mistake is an `E0277` that names the missing `HasField` for `config`, then
  ``required for `__PartialApp<IsNothing, IsNothing, IsNothing>` to implement `ConnectDatabase` ``. A
  step whose component the record does not wire reads, behind a check,
  ``the trait bound `AuditorComponent: cgp::prelude::DefaultNamespace<App>` is not satisfied``, then
  ``required for `App` to implement `IsProviderFor<AuditorComponent, __PartialApp<…>>` ``.
- **`E0308`**: a variant extracted twice from an enum with two is a mismatched argument type,
  labelled with the two tags' lengths (``expected `9`, found `6` ``), because the remainder's only
  applicable `ExtractField` impl is for the other variant. A tag misspelled on the builder of a
  struct with one field is a mismatch of the same kind, since only one `BuildField` impl applies.
  For `nmae` in place of `name`, two names of one length, the label compares two characters
  (``expected `'a'`, found `'m'` ``).
- **`E0284`**: `update_field` called as a method without its new marker reads "type annotations
  needed for `((), __PartialPerson<_, IsNothing>)`". rustc cannot find the marker from the value.
- **`E0369` and `E0277` on a result**: a comparison of the whole result of `extract_field` reads
  ``binary operation `==` cannot be applied to type `Result<Circle, __PartialShape<…>>` ``, and one
  with `{:?}` or `unwrap` says that the partial type has no `Debug`. A partial type has [none of the
  type's derives](../../reference/derives/derive_cgp_data.md#known-issues).

Field and variant names appear as `Symbol<N, Chars<…>>` spines, elided behind a long-type file. Stable
`rustc` and the nightly `cargo-cgp` pins can report one mistake at different bounds: through a check
the stable compiler may stop at the provider (`BuildAndSetField<…>: Computer<…>` for a field set
twice), a merge's stray field is an `UpdateField` bound on stable and a `FieldsBuilder` bound on the
nightly, and `build_with_default` with an unset field names `Port: Default` on stable and only the
`CanFinalizeWithDefault` bound on the nightly.

## Where the root cause is

The cause is in the partial type's marker list and the tag of the failing bound. The markers follow
the struct's fields or the enum's variants in declaration order, so
`__PartialPerson<IsPresent, IsNothing>` says `first_name` is set and `last_name` is not, and the tag
(`Symbol<10, …>`, decoded as `first_name`) names the field the operation wanted. A reader who knows the encoding can recover the
mistake, but no line states it. Two shapes carry less: an `E0599` "no method named" names only the
method and the partial type, and a missing `Default` on the nightly names no field at all.

## How cargo-cgp presents it

The tool's walk descends CGP's extensible-data traits and reads the presence markers, so a failure it
resolves states the field or variant at fault (see
[Extensible data, among the root causes](../../../cargo-cgp/implementation/causes/data.md)).
Each cause has its own tree code in the
[cargo-cgp error-code catalog](../../../cargo-cgp/error-code.md):

- `[CGP-E118]`: ``field `host` of `Config` is already set``.
- `[CGP-E119]`: ``field `port` of `Config` is not set``.
- `[CGP-E120]`: ``missing variant `Bar` on `Big` ``.
- `[CGP-E121]`: ``variant `Rectangle` of `Shape` is not extracted``.
- `[CGP-E122]`: ``variant `Foo` on `FooBarBaz` has type `u32`, but `u64` is required``.
- `[CGP-E123]`: `` `Shape` does not implement `HasFields` ``.
- `[CGP-E124]`: ``variant `Circle` of `Shape` is already extracted``.
- `[CGP-E125]`: ``field `foo` of `Context` is not optional``.
- `[CGP-E126]`: `` an extractor of `FooBarBaz` does not implement `HasExtractor` ``, for a builder
  or an extractor given where its struct or enum belongs.
- `[CGP-E133]`: ``field `port` of `App` is held as optional, but has to be unset``, or
  `has to be set`, for a call on an optional builder.
- `[CGP-E110]`: ``missing field `timeout` on `App` ``, the ordinary missing-field leaf, for a field
  a builder operation names that the struct lacks.
- `[CGP-E117]`: ``the trait bound `Port: Default` is not satisfied``, the ordinary bound a defaulted
  finalize needs for a field left unset.

A merged field of another type is a `[CGP-E005]` on the `Value` of `BuildField` for the generated
builder type. It states both types, and does not name the field
([`build_from_mistyped_field`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/build_from_mistyped_field.rs)).

The headline states the cause after the code its anchor gives:

- **Through a check or a consumer call**, the block keeps the consumer class
  (``[CGP-E001] field `port` of `Config` is not set``), its tree running through the builder or
  matcher provider to the cause.
- **A call to one of CGP's data operations** takes the extensible-data class:
  ``[CGP-E050] missing variant `Bar` on `Big` ``. The call may be made on a constructed value, on a
  builder or an extractor that a chain of data operations produced
  (`Person::builder().build_field(…)`), on a remainder a pattern binds (`Err(remainder)`), or by a
  type-relative path (`Server::build_with_default(…)`): the tool types the value through the
  operations that built it. This covers the shapes rustc reports before the operation's bounds are
  checked, an `E0599` "no method named `finalize_build`" and an `E0308` on the tag of a variant
  extracted twice, or on a misspelled tag where the struct has one field. An error on the call's
  result, and an `E0308` on a value of another type under the right tag, keep rustc's error.
- **A `#[cgp_auto_dispatch]` call** on an enum without the derive keeps the blanket-trait class:
  ``[CGP-E003] `Shape` does not implement `HasFields` and `HasExtractor` ``.
- **The failure of a call on an enum whose `#[derive(CgpData)]` rejected a variant** is dropped.
  The derive's error names the variant and the fix, and the call's failure only restates it. The
  derive's error therefore shows alone. The drop needs each of the failure's causes to be a data
  trait missing from an enum that holds the variant the derive's error covers. A second enum
  without the derive keeps its `[CGP-E003]` beside the derive's error. So does an enum with such a
  variant under `#[derive(HasFields)]`, which accepts it
  ([`auto_dispatch_rejected_derives_on_several_enums`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/auto_dispatch_rejected_derives_on_several_enums.rs)).

A missing derive gets a `help` naming it, the traits one type lacks merged into one attribute
(`` add `#[derive(HasFields, ExtractField)]` to `Shape` ``). It has none where no derive can
supply the trait, as `HasExtractor` for a struct, `HasBuilder` for an enum, or any data trait for
a type of another crate
([`derive_help_kinds`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/derive_help_kinds.rs)).
A missing variant gets a near miss when the enum has a similar one. A builder or extractor in the
wrong place, and a field an optional builder's `set` needs optional, get a `help` naming the
method to call with the `use` its trait needs, since the data traits are not in the prelude
(`` call `downcast_fields` in place of `downcast` on an extractor, with `use cgp::core::field::impls::CanDowncastFields;` in scope ``).
The tree names a builder or an extractor in words, as in
``trait impl `BuildField<Symbol!("host")>` for the builder of `Config` with `host` and `port` set``,
and so do a consumer hop and a provider hop whose context is one. A provider step whose input is a
partial value still shows its generated type, and so does an ordinary trait bound on a builder, as
`` `__PartialApp<IsPresent, IsNothing>: Local<Http>` ``. The defaulted finalize's chain names the
internal `TransformMapDefault` transform. A matcher's provider method called directly through its
path takes the provider class, as ``[CGP-E002] variant `Rectangle` of `Shape` is not extracted``.
The lifetime shape passes through as rustc wrote it. So do an `update_field` without its marker, a
comparison, a `{:?}`, or an `unwrap` of a whole extraction result, a missing import of
`FinalizeExtractResult`, the bound of a plain function on a variant that the enum lacks
([`from_variant_bound_missing_variant`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/from_variant_bound_missing_variant.rs)),
and a field transform without a conversion for a marker
([`transform_map_fields_missing_marker`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/transform_map_fields_missing_marker.rs)).
The headlines of the last two name what is missing.

A builder step's call takes `[CGP-E051]`. The tool recognizes the step by the marker supertrait
that `#[builder]` and `#[cgp_builder]` give its trait. It types the builder a chain produces and
walks the step on it. A call through the step's trait path, as
`BuildDatabase::build_database(App::builder())`, gets the same walk. A step's source may call a
consumer on the builder, which reaches the target's own wiring. A component the target lacks then
reads as missing wiring on the target. A field that a step's source reads too early reads as
``[CGP-E119] field `config` of `App` is not set``. A field that the builder holds with another type
names the target's field type. A chain finalized early keeps `[CGP-E050]` on
`finalize_build`, which names the unset field. Two chains ending in different builders, and an
initializer whose function needs wiring, keep rustc's `E0599`.

An unset field gets a `help` naming each builder step that sets it, as
``set `config` first, with `build_config` `` or, before a finalize,
``set `database` before `finalize_build`, with `build_database` ``. A field set twice gets a `help`
only when at least two steps set it:
``remove one of the steps that set `config`: `build_config` or `build_other_config` ``. Only a step
that gives the field's type is named, and never the step whose own call fails. [The tool's
document](../../../cargo-cgp/implementation/causes/data.md#helps) has the rules.

## Resolving it

Each shape has its own fix, named by the cause:

- **A field set twice**: drop one of the two settings, or one source's copy of the field.
- **A field not set**: set it before the operation, or add a step for it to the builder list.
- **A field the struct lacks**: add it to the struct, or rename it on the side that misspells it.
- **A merged field of another type**: give the field one type in both structs, or set it with
  `build_field` from a converted value.
- **A variant left unextracted**: extract it before finalizing, or add an arm for it to the
  matcher.
- **A cast that does not match**: add the missing variant, align the payload types, or cast to an
  enum whose variants match.
- **A variant extracted twice**: handle the variant where it was first extracted, or extract
  another one from the remainder.
- **A field an optional builder needs optional**: call `to_optional()` on the builder first, or set
  the field with `build_field`.
- **A field an optional builder holds as optional**: run the step or `build_field` before
  `to_optional()`. On the optional builder, set the field with `set` or `set_optional`, and
  finalize with `finalize_optional`, which returns a `Result`, or `finalize_with_default`.
- **A bound on a builder**: implement the trait for every context that a step can run on, since an
  impl for the struct alone does not cover its builder.
- **A builder or an extractor in the wrong place**: call the operation it takes, as the `help`
  names (`downcast_fields` on a remainder).
- **A missing derive**: add the derive the `help` names; `#[derive(CgpData)]` supplies all of them.
- **A missing `Default`**: implement `Default` for the field's type, or set the field before the
  defaulted finalize.
- **A builder step out of order**: call the step that builds the field it reads first. Call the step
  through its trait path, as `BuildDatabase::build_database(builder)`, when plain `cargo check`'s
  method-call error does not name the field. `cargo-cgp` names the unset field in both forms, with
  the step that sets it.
- **A component a step needs**: wire it on the record, whose table the partial record uses.
- **A provider that reads an unbuilt field**: build the field the provider reads before the step.
- **A `UseDyn` component in a step**: call the component after `finalize_build`, on the record.
- **A module step that needs another step's field**: move the function that reads the field to
  another module or a `#[cgp_fn]`.
- **Chains that end in different records**: make every chain build the same set of fields.

## Notes for tooling

The tool types a data operation's value with its [expression
typer](../../../cargo-cgp/implementation/typed-resolution/expression-typer.md), since the emitter
cannot read typeck results (see [Typed resolution: the call-site
anchor](../../../cargo-cgp/implementation/typed-resolution/call-site.md#calls-to-extensible-data-operations)).
The typer reads the value through the calls that built it. A value of a shape the typer does not
read, such as a field access, stays untyped, and so does a tag written with a computed const
argument (`Index<{ 0 + 0 }>`). Such a call passes through as rustc wrote it. So does one with a
misspelled tag through the trait's path, as `BuildField::build_field(…)`, or with the tag as the
argument of a macro of the program
([`misspelled_last_field_in_unread_calls`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/misspelled_last_field_in_unread_calls.rs)).
A call by a name a data operation shares (`builder`, `set`) is read as one only when the data trait
is in scope at the call, as the compiler's own method lookup requires.

## Related

- [Extensible records](../../concepts/extensible-records.md) and
  [extensible variants](../../concepts/extensible-variants.md): the builder and extractor patterns
  these operations implement.
- [`MapType`](../../reference/traits/map_type.md): the presence markers the partial types carry.
- [`HasBuilder`](../../reference/traits/has_builder.md),
  [`ExtractField`](../../reference/traits/extract_field.md), and
  [the casts](../../reference/traits/cast.md): the operations and where each misuse surfaces.
- [`#[derive(CgpData)]`](../../reference/derives/derive_cgp_data.md): the derive that generates the
  partial types and every trait these operations need.
- [Check-trait failure](../checks/check-trait-failure.md): the class a data mistake behind a provider
  reaches through, when a check asserts the component.
