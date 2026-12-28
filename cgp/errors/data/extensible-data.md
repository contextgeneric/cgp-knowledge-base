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
no slot for.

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
[`HasFieldsRef`](../../reference/traits/has_fields.md) records under its Known issues. An enum that
borrows does not, whether through a lifetime parameter or through a type argument such as
`&'a str`. `UseDispatch`'s walk for a borrowed receiver or argument bounds `ExtractorRef<'__a__>`
the same way, so such an enum dispatches by reference only as `'static`, as
[`#[derive_dispatch]`](../../reference/attributes/derive_dispatch.md#known-issues) records. Each
bound fails the check with a bare `E0477` on the entry, one for each type that borrows.

## The raw diagnostic

The compiler reports the bound the operation could not satisfy, on the generated partial type, so
the message names the operation's trait and the marker list rather than the mistake. This is a
surfaced class in that the cause is encoded in the output, but it is never stated. Its shapes:

- **`E0271` on a builder's marker**: a field set twice or taken while unset reads
  ``type mismatch resolving `<__PartialPerson<…> as UpdateField<…>>::Mapper == IsNothing` ``, with
  ``note: expected this to be `IsNothing` `` on the derive.
- **`E0277` on a partial type**: a missing field reads
  ``the trait bound `__PartialEmployee<IsPresent, IsNothing>: UpdateField<…>` is not satisfied``,
  followed by the `UpdateField` impls that exist, one per declared field; an incomplete match reads
  ``the trait bound `__PartialShape<IsVoid, IsPresent>: FinalizeExtract` is not satisfied``, with a
  help naming the configuration that does implement it; a cast's missing variant reads
  ``the trait bound `Big: FromVariant<Symbol<3, …>>` is not satisfied``.
- **`E0599`**: a finalize too early reads "no method named `finalize_build` found", labelled with the
  partial type, and a missing derive reads "the method `upcast` exists for enum `Small`, but its
  trait bounds were not satisfied", with a note that `HasFields` must be implemented.
- **`E0599` on a builder step's method call**: a step called before the field it reads reads
  ``the method `build_database` exists for struct `__PartialApp<IsNothing, IsNothing, IsNothing>`, but its trait bounds were not satisfied``,
  with ``the trait `ConnectDatabase` must be implemented``, which names the source function's trait
  but not the field. Called through the trait path, `BuildDatabase::build_database(App::builder())`,
  the same mistake is an `E0277` that names the missing `HasField` for `config`, then
  ``required for `__PartialApp<IsNothing, IsNothing, IsNothing>` to implement `ConnectDatabase` ``. A
  step whose component the record does not wire reads, behind a check,
  ``the trait bound `AuditorComponent: cgp::prelude::DefaultNamespace<App>` is not satisfied``, then
  ``required for `App` to implement `IsProviderFor<AuditorComponent, __PartialApp<…>>` ``.
- **`E0308`**: a variant extracted twice is a mismatched argument type, labelled with the two tags'
  lengths (``expected `9`, found `6` ``), because the remainder's only applicable `ExtractField` impl
  is for the other variant. A tag misspelled on the builder of a struct with one field is a mismatch
  of the same kind, since only one `BuildField` impl applies. For `nmae` in place of `name`, two
  names of one length, the label compares two characters (``expected `'a'`, found `'m'` ``).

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
  trait missing from an enum that holds the variant the derive's error covers. A second enum without
  the derive keeps its `[CGP-E003]` beside the derive's error.

A missing derive gets a `help` naming it, the traits one type lacks merged into one attribute
(`` add `#[derive(HasFields, ExtractField)]` to `Shape` ``), and a missing variant gets a near miss
when the enum has a similar one. A builder or extractor in the wrong place, and a field an optional
builder's `set` needs optional, get a `help` naming the method to call with the `use` its trait
needs, since the data traits are not in the prelude
(`` call `downcast_fields` in place of `downcast` on an extractor, with `use cgp::core::field::impls::CanDowncastFields;` in scope ``).
The tree names a builder or an extractor in words, as in
``trait impl `BuildField<Symbol!("host")>` for the builder of `Config` with `host` and `port` set``,
and so do a consumer hop and a provider hop whose context is one. A provider step whose input is a
partial value still shows its generated type, and so does an ordinary trait bound on a builder, as
`` `__PartialApp<IsPresent, IsNothing>: Local<Http>` ``. The defaulted finalize's chain names the
internal `TransformMapDefault` transform. A matcher's provider method called directly through its
path takes the provider class, as ``[CGP-E002] variant `Rectangle` of `Shape` is not extracted``.
The lifetime shape passes through as rustc wrote it.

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
``remove one of the steps that set `config`: `build_config` or `build_other_config` ``. A field step
sets the field that its marker names, with the type of its value. A record step sets each field of
its record. A step whose value has another type than the field is no candidate. Lifetimes are left
out of that comparison, and an associated type counts as the type it stands for. The `help` for an
unset field leaves out the step whose own call fails, which cannot run first. The `help` also leaves
out an initializer, which starts a build. A program's own trait over `BuildField` lacks a marker, so
none of the `help`s names it either.

## Resolving it

Each shape has its own fix, named by the cause:

- **A field set twice**: drop one of the two settings, or one source's copy of the field.
- **A field not set**: set it before the operation, or add a step for it to the builder list.
- **A field the struct lacks**: add it to the struct, or rename it on the side that misspells it.
- **A variant left unextracted**: extract it before finalizing, or add an arm for it to the matcher.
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
typer](../../../cargo-cgp/implementation/typed-resolution/expression-typer.md), since the emitter cannot read
typeck results (see
[Typed resolution: the call-site anchor](../../../cargo-cgp/implementation/typed-resolution/call-site.md#calls-to-extensible-data-operations)).
The typer reads the value through the calls that built it. A value of a shape the typer does not
read, such as a field access, stays untyped, and so does a tag written with a computed const
argument (`Index<{ 0 + 0 }>`). Such a call passes through as rustc wrote it. A call by a name a data
operation shares (`builder`, `set`) is read as one only when the data trait is in scope at the call,
as the compiler's own method lookup requires.

## Backing fixtures

These fixtures pin the class, one group per shape:

- [`data/extensible-data/build_field_twice.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/build_field_twice.rs):
  a `build_field` chain setting `first_name` twice; `[CGP-E050]` over `[CGP-E118]`.
- [`data/extensible-data/build_field_twice_braced_tag.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/build_field_twice_braced_tag.rs)
  and
  [`build_field_twice_computed_tag.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/build_field_twice_computed_tag.rs):
  a tuple struct's field set twice through `Index<{ 0 }>`, `[CGP-E050]` over `[CGP-E118]`, and
  through the computed `Index<{ 0 + 1 }>`, whose tag the tool does not read, so rustc's `E0271`
  stays.
- [`data/extensible-data/builder_field_set_twice.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_field_set_twice.rs):
  a `BuildWithHandlers` list setting `host` twice, behind a check; `[CGP-E118]`.
- [`data/extensible-data/build_from_overlapping_sources.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/build_from_overlapping_sources.rs):
  two `build_from` sources sharing `bar`; `[CGP-E050]` over `[CGP-E118]`.
- [`data/extensible-data/take_field_absent.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/take_field_absent.rs):
  `take_field` on an empty builder; `[CGP-E050]` over `[CGP-E119]`.
- [`data/extensible-data/set_optional_on_core_builder.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/set_optional_on_core_builder.rs):
  `set` on a builder that is not optional; `[CGP-E050]` over `[CGP-E125]`, with the
  `to_optional` `help`.
- [`data/extensible-data/build_field_unknown.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/build_field_unknown.rs):
  `build_field` for a field `Person` lacks; `[CGP-E050]` over `[CGP-E110]`.
- [`data/extensible-data/build_field_misspelled_last_field.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/build_field_misspelled_last_field.rs):
  `build_field` with a misspelled tag on a struct with one field, an `E0308`; `[CGP-E050]` over
  `[CGP-E110]`, with the similar field.
- [`data/extensible-data/build_field_misspelled_last_field_result_mismatch.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/build_field_misspelled_last_field_result_mismatch.rs):
  the same call where a `u32` belongs; the `[CGP-E050]`, and rustc's `E0308` on the result beside
  it.
- [`data/extensible-data/misspelled_last_field_in_other_operations.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/misspelled_last_field_in_other_operations.rs):
  such a tag in `take_field`, in `set` on an optional builder, held by a variable, past the field of
  a tuple struct, without a near miss, and beside a value of another type; one `[CGP-E050]` each.
- [`data/extensible-data/misspelled_last_field_in_unread_calls.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/misspelled_last_field_in_unread_calls.rs):
  such a tag in a call through the trait's path, given to a macro, and as `Symbol!("0")` on a tuple
  struct; rustc's `E0308`s stay (`local`).
- [`data/extensible-data/build_from_field_not_in_target.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/build_from_field_not_in_target.rs):
  a `build_from` source carrying `surname`, which the target lacks; `[CGP-E050]` over
  `[CGP-E110]`.
- [`data/extensible-data/build_from_mistyped_field.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/build_from_mistyped_field.rs):
  a `build_from` source whose `name` has another type; `[CGP-E005]` over `[CGP-E116]`, which name
  the generated builder type and not the field (`usability`).
- [`data/extensible-data/build_and_merge_extra_field.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/build_and_merge_extra_field.rs)
  and
  [`build_and_merge_missing_field.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/build_and_merge_missing_field.rs):
  a `BuildAndMergeOutputs` output carrying a field the target lacks, extra or renamed, behind a
  check; ``[CGP-E001] missing field … on `App` ``.
- [`data/extensible-data/finalize_build_premature.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/finalize_build_premature.rs):
  `finalize_build` with `last_name` unset, an `E0599` "no method named"; `[CGP-E050]` over
  `[CGP-E119]`.
- [`data/extensible-data/builder_missing_field.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_missing_field.rs):
  a `BuildWithHandlers` list without a step for `port`, behind a check; `[CGP-E119]`.
- [`data/extensible-data/extract_field_twice.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/extract_field_twice.rs):
  `Circle` extracted from a remainder that ruled it out, an `E0308`; `[CGP-E050]` over
  `[CGP-E124]`.
- [`data/extensible-data/extract_field_twice_result_mismatch.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/extract_field_twice_result_mismatch.rs):
  the same extraction given to a function of another type; the `[CGP-E050]`, and rustc's `E0308` on
  the argument beside it.
- [`data/extensible-data/data_call_result_unmet_bound.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/data_call_result_unmet_bound.rs):
  a failing `build_field` and `extract_field` given where a `Display` is needed; a `[CGP-E050]`
  each, and rustc's `E0277` on the result beside it.
- [`data/extensible-data/finalize_extract_early.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/finalize_extract_early.rs):
  a remainder finalized with `Circle` left; `[CGP-E050]` over `[CGP-E121]`.
- [`data/extensible-data/matcher_missing_arm_check.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/matcher_missing_arm_check.rs):
  a `MatchWithHandlers` list without an arm for `Rectangle`, behind a check; `[CGP-E121]`.
- [`data/extensible-data/matcher_missing_arm.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/matcher_missing_arm.rs):
  the same matcher's provider method called directly through its path; `[CGP-E002]` over
  `[CGP-E121]`, rustc's repeat dropped.
- [`data/extensible-data/upcast_missing_variant.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/upcast_missing_variant.rs):
  an upcast into `Big`, which lacks `Small`'s `Bar`; `[CGP-E050]` over `[CGP-E120]`.
- [`data/extensible-data/downcast_missing_source_variant.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/downcast_missing_source_variant.rs):
  a downcast into `FooQux`, whose `Qux` the source lacks; `[CGP-E050]` over `[CGP-E120]`.
- [`data/extensible-data/upcast_payload_mismatch.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/upcast_payload_mismatch.rs):
  an upcast whose `Foo` payloads differ; `[CGP-E050]` over `[CGP-E122]`.
- [`data/extensible-data/downcast_on_remainder.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/downcast_on_remainder.rs):
  `downcast` called on a remainder, which needs `downcast_fields`; `[CGP-E050]` over
  `[CGP-E126]`, with the `downcast_fields` `help`.
- [`data/extensible-data/from_variant_wrong_case.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/from_variant_wrong_case.rs):
  `from_variant` by the tag `circle` for `Circle`; `[CGP-E050]` over `[CGP-E120]` with its near
  miss, its two reports merged.
- [`data/extensible-data/extract_field_wrong_case.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/extract_field_wrong_case.rs):
  `extract_field` by the tag `circle` on an extractor; `[CGP-E050]` over `[CGP-E120]` with the near
  miss from the extractor's enum.
- [`data/extensible-data/from_variant_bound_missing_variant.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/from_variant_bound_missing_variant.rs):
  a plain function bounded on a variant `Big` lacks; rustc's headline kept, with its "similar impl"
  help resugared from the fragments rustc splits it into.
- [`data/extensible-data/from_variant_without_derive.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/from_variant_without_derive.rs):
  `from_variant` on an enum that does not derive `FromVariant`; `[CGP-E050]` over `[CGP-E123]` with
  the derive `help`, not a missing variant.
- [`data/extensible-data/derive_help_kinds.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/derive_help_kinds.rs):
  a struct's extractor, an enum's builder, and an upcast from `Option<u64>`; `[CGP-E123]` with no
  derive `help`, since no derive the type could take supplies the trait.
- [`data/extensible-data/borrowed_extractors_finalized_early.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/borrowed_extractors_finalized_early.rs):
  a reference and a mutable reference extractor finalized early; one `[CGP-E121]` block whose chain
  names each extractor by its borrow.
- [`pass-through/build_field_wrong_value_type.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/pass-through/build_field_wrong_value_type.rs):
  `build_field` given a value of the wrong type; rustc's `E0308` is left as rustc wrote it, since no
  field state explains it.
- [`data/extensible-data/has_fields_bound_without_derive.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/has_fields_bound_without_derive.rs):
  a provider bound on `HasFields`, on a context without the derive; `[CGP-E123]` with the derive
  `help`.
- [`data/extensible-data/auto_dispatch_missing_derive.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/auto_dispatch_missing_derive.rs):
  a `#[cgp_auto_dispatch]` call on an enum without the derive; `[CGP-E003]` over two `[CGP-E123]`
  causes, with the derive `help`.
- [`data/extensible-data/auto_dispatch_missing_derive_generic_bound.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/auto_dispatch_missing_derive_generic_bound.rs):
  the same enum reached through a generic bound, with an array argument; `[CGP-E003]` over the two
  `[CGP-E123]` causes, with the derive `help`;
  [`auto_dispatch_missing_derive_repeat_generic_bound.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/auto_dispatch_missing_derive_repeat_generic_bound.rs),
  the same with a repeat expression; and
  [`auto_dispatch_missing_derive_ref_binding_generic_bound.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/auto_dispatch_missing_derive_ref_binding_generic_bound.rs),
  with a `ref` binding.
- [`data/extensible-data/auto_dispatch_struct_variant.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/auto_dispatch_struct_variant.rs):
  a `#[cgp_auto_dispatch]` enum with a struct-like variant; `#[derive(CgpData)]` rejects it, naming
  the variant and a payload struct as the fix, and the derive's error shows alone, without the
  call's follow-on.
- [`data/extensible-data/auto_dispatch_two_field_variant.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/auto_dispatch_two_field_variant.rs):
  the same for a tuple variant of two fields.
- [`data/extensible-data/auto_dispatch_rejected_derive_beside_missing_derive.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/auto_dispatch_rejected_derive_beside_missing_derive.rs):
  a rejected derive on `Shape` beside an enum `Tile` without the derive; the derive's error and
  `Tile`'s `[CGP-E003]` both stay.
- [`data/extensible-data/auto_dispatch_struct_variant_generic_bound.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/auto_dispatch_struct_variant_generic_bound.rs):
  the rejected derive's enum reached through a generic bound, whose follow-on `E0277` is dropped
  too.
- [`data/extensible-data/auto_dispatch_struct_variant_question_mark.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/auto_dispatch_struct_variant_question_mark.rs):
  a fallible method called with `?`; the call has an error type, so no `?` error follows it.
- [`data/extensible-data/auto_dispatch_struct_variant_shared_name.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/auto_dispatch_struct_variant_shared_name.rs):
  a rejected derive on `shapes::Shape` beside `tiles::Shape`; the follow-on names the enum with its
  path, and the drop still matches it.
- [`data/extensible-data/auto_dispatch_rejected_derives_on_several_enums.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/auto_dispatch_rejected_derives_on_several_enums.rs):
  rejected derives on an enum with two bad variants, under `#[derive(CgpVariant)]`, on an enum with
  a type parameter, and in a function; the calls' errors are dropped. `#[derive(HasFields)]` accepts
  such variants, so that enum's call keeps its `[CGP-E003]`.
- [`data/extensible-data/auto_dispatch_rejected_derive_same_name.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/auto_dispatch_rejected_derive_same_name.rs):
  a call on `tiles::Shape`, which lacks the derive, beside a rejected derive on `shapes::Shape`; the
  derive's error and the call's `[CGP-E003]` both show.
- [`data/extensible-data/auto_dispatch_rejected_derive_shared_names.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/auto_dispatch_rejected_derive_shared_names.rs):
  the same for generic enums, for enums in two functions, and for enums in two methods of a trait
  impl.
- [`data/extensible-data/rejected_derive_same_name_in_checks.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/rejected_derive_same_name_in_checks.rs):
  checks on both enums; the failure on the rejected one is dropped, and one that lacks a trait on
  each stays whole.
- [`data/extensible-data/auto_dispatch_rejected_derive_by_macro.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/auto_dispatch_rejected_derive_by_macro.rs):
  a call on an enum without the derive beside a rejected one that the same macro writes; their
  variants share a place, so the call's error is dropped too (`usability`).
- [`data/extensible-data/rejected_derive_beside_other_cause.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/rejected_derive_beside_other_cause.rs):
  a check that also lacks a field, whose `[CGP-E001]` stays with a help for the derive that failed
  (`usability`).
- [`data/extensible-data/builder_step_before_its_field.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_step_before_its_field.rs):
  a step whose source reads `config`, called on an empty builder;
  ``[CGP-E051] field `config` of `App` is not set``, with the help to run `build_config` first.
- [`data/extensible-data/builder_step_before_its_field_qualified.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_step_before_its_field_qualified.rs):
  the same step called through its trait path; the same `[CGP-E051]` over the unset field, with the
  same help.
- [`data/extensible-data/builder_step_on_struct_without_fields.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_step_on_struct_without_fields.rs):
  a step that sets `config` on a struct that declares no field;
  ``[CGP-E051] missing field `config` on `App` ``.
- [`data/extensible-data/builder_step_needs_on_struct_without_fields.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_step_needs_on_struct_without_fields.rs):
  a step on a unit struct that also calls an unwired component and reads a field; `[CGP-E051]` over
  `[CGP-E110]` for each field and the `[CGP-E113]` on `App`, with the `help` to wire it.
- [`data/extensible-data/builder_step_reads_field_not_in_target.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_step_reads_field_not_in_target.rs):
  two steps whose functions read a field that `App` lacks; `[CGP-E051]` over `[CGP-E110]` on `App`,
  the first with its near miss.
- [`data/extensible-data/builder_step_bound_on_builder.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_step_bound_on_builder.rs):
  a step whose function needs an ordinary trait that `App` alone implements; `[CGP-E051]` over the
  `[CGP-E117]` bound on the generated builder type (`usability`).
- [`data/extensible-data/extract_from_enum_without_variants.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/extract_from_enum_without_variants.rs):
  `Circle` extracted from an enum without variants, by value and by reference; one `[CGP-E050]`
  over `[CGP-E120]` for both.
- [`data/extensible-data/builder_step_on_optional_builder.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_step_on_optional_builder.rs):
  a step that sets `port` on a builder that holds it as optional; `[CGP-E051]` over `[CGP-E133]`.
- [`data/extensible-data/builder_step_reads_optional_field.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_step_reads_optional_field.rs):
  a step on an optional builder that reads one field and sets another; `[CGP-E051]` over a
  `[CGP-E133]` for each, one that has to be set and one that has to be unset.
- [`data/extensible-data/optional_builder_fields_in_other_states.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/optional_builder_fields_in_other_states.rs):
  `build_field`, `build_from`, and `take_field` on an optional builder; `[CGP-E050]` over
  `[CGP-E133]`, one block for the two that need the field unset.
- [`data/extensible-data/finalize_build_on_optional_builder.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/finalize_build_on_optional_builder.rs):
  `finalize_build` on an optional builder whose fields `set` has filled; `[CGP-E050]` over
  `[CGP-E133]`, without a step help.
- [`data/extensible-data/partial_values_without_members_lack_data_traits.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/partial_values_without_members_lack_data_traits.rs):
  `into_builder` on the builder of a struct without fields, and `downcast` on the extractor of an
  enum without variants; `[CGP-E050]` over `[CGP-E126]`.
- [`data/extensible-data/builder_step_reads_tuple_field.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_step_reads_tuple_field.rs):
  a step on a tuple struct that reads the field `0` through a getter before it is set;
  ``[CGP-E051] field `0` of `Server` is not set``, with the help to run `build_port` first.
- [`data/extensible-data/builder_step_field_built_twice.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_step_field_built_twice.rs):
  two steps that build `config`; ``[CGP-E051] field `config` of `App` is already set``, with the
  help that names both steps.
- [`data/extensible-data/builder_steps_finalized_early.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_steps_finalized_early.rs):
  a chain of steps finalized with `database` unset;
  ``[CGP-E050] field `database` of `App` is not set``, with the help to run `build_database` before
  `finalize_build`; and
  [`builder_steps_finalized_early_after_try.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_steps_finalized_early_after_try.rs),
  the same after a `?` on a fallible step.
- [`data/extensible-data/builder_module_step_reads_own_field.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_module_step_reads_own_field.rs):
  a module step whose module also reads the field it builds;
  ``[CGP-E051] field `config` of `App` is not set``, without a step help: the only step that sets
  `config` is `build_default_config`, whose own call fails.
- [`data/extensible-data/builder_step_missing_wiring.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_step_missing_wiring.rs):
  a step whose source needs a component the record does not wire. The partial record's lookup
  forwards to `App`, and ``[CGP-E051] missing wiring for `AuditorComponent` on `App` `` names the
  entry to add, with the help to wire it.
- [`data/extensible-data/builder_step_provider_reads_unbuilt_field.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_step_provider_reads_unbuilt_field.rs):
  a step whose provider reads a field not yet built;
  ``[CGP-E051] field `name` of `Page` is not set``, through consumer and provider hops that name the
  builder in words, without a step help.
- [`data/extensible-data/builder_step_use_dyn_on_partial.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_step_use_dyn_on_partial.rs):
  a step that calls a `UseDyn` component after building its field; `[CGP-E051]` names the trait
  object's unmet `DynGreeter` bound over the partial record, with a help that dyn providers are not
  supported on a partial context (`usability`).
- [`data/extensible-data/builder_step_mixed_causes.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_step_mixed_causes.rs):
  a step whose source reads an unset field and needs a component the target lacks. The causes
  differ in kind, so the `[CGP-E051]` headline keeps the class sentence with its count of causes.
  The unset field reads as `[CGP-E119]`, without a step help, since none of the steps sets it.
- [`data/extensible-data/extractor_consumer_missing_wiring.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/extractor_consumer_missing_wiring.rs):
  a consumer called on an enum's extractor, whose enum does not wire it. The extractor forwards to
  `Shape`, and ``[CGP-E001] missing wiring for `DescriberComponent` on `Shape` `` names the entry.
- [`data/extensible-data/cgp_builder_composite_field_set_twice.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/cgp_builder_composite_field_set_twice.rs):
  a `#[cgp_builder]` composite whose chain sets `config`, called on a builder that holds it;
  ``[CGP-E051] field `config` of `App` is already set``, through the composite's chain.
- [`data/extensible-data/builder_chains_diverge.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_chains_diverge.rs):
  two `#[use_builder]` chains that end in different partial records; the definition compiles, and
  the call's `E0599` names a `BuildCache` `Output` bound, passed through.
- [`data/extensible-data/build_from_source_without_has_fields.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/build_from_source_without_has_fields.rs)
  and
  [`upcast_source_without_has_fields.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/upcast_source_without_has_fields.rs):
  a `build_from` or `upcast` source without `HasFields`; `[CGP-E050]` over `[CGP-E123]` with the
  derive `help`.
- [`data/extensible-data/build_with_default_without_default.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/build_with_default_without_default.rs)
  and
  [`finalize_with_default_without_default.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/finalize_with_default_without_default.rs):
  a defaulted build or finalize whose unset `port` has no `Default`; `[CGP-E050]` over the
  `[CGP-E117]` bound `Port: Default`.
- [`data/extensible-data/transform_map_fields_missing_marker.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/transform_map_fields_missing_marker.rs):
  a field transform without a conversion for one marker; rustc's headline, which names it, kept.
- [`data/extensible-data/fields_ref_for_all_lifetimes.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/fields_ref_for_all_lifetimes.rs):
  a bound on a borrowed field view for every lifetime, on an enum with a lifetime; an `E0477` passed
  through.
- [`data/extensible-data/dispatch_borrowing_enum_by_ref.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/dispatch_borrowing_enum_by_ref.rs):
  an enum with a lifetime parameter dispatched through `&self` and checked for every lifetime; two
  `E0477`s, for `Borrowed<'a>` and `Word<'a>`, passed through.
- [`data/extensible-data/builder_step_source_owned_implicit.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_step_source_owned_implicit.rs):
  a builder step whose source reads a non-`Copy` field through a bare owned `#[implicit]`;
  `[CGP-E051]` leads with the `[CGP-E131]` field `config` of `App`, with a help to borrow it as
  `&Config` or clone it.
- [`data/extensible-data/builder_step_source_owned_field_of_other_type.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_step_source_owned_field_of_other_type.rs):
  a builder step whose source reads a `u16` field as `#[implicit] port: u32`; `[CGP-E051]` over the
  `[CGP-E112]` mismatch on `App`, the struct the builder builds.
- [`data/extensible-data/record_step_field_set_twice.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/record_step_field_set_twice.rs):
  a record step that inserts a field already set by a field step;
  ``[CGP-E051] field `database` of `App` is already set``, through `CanBuildFrom`, with the help
  that names the field step and the record step.
- [`data/extensible-data/record_step_source_reads_unbuilt_field.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/record_step_source_reads_unbuilt_field.rs):
  a record step whose source reads an unbuilt field;
  ``[CGP-E051] field `config` of `App` is not set``, with the help to run `build_config` first.
- [`data/extensible-data/record_step_field_not_in_target.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/record_step_field_not_in_target.rs):
  a record step whose record holds a field missing from the target;
  ``[CGP-E051] missing field `logger` on `App` ``, through `CanBuildFrom`.
- [`data/extensible-data/initializer_step_without_error_type.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/initializer_step_without_error_type.rs):
  an initializer step whose function raises an error on a context without an error type; rustc's
  `E0599` names `App: ErrorTypeProvider<App>` (`usability`).
- [`data/extensible-data/hand_written_build_field_trait_field_set.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/hand_written_build_field_trait_field_set.rs):
  the program's own blanket trait over `BuildField`, called on a builder whose field is set;
  ``[CGP-E003] field `config` of `App` is already set``, without a step help.
- [`data/extensible-data/builder_step_reads_present_field_of_other_type.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_step_reads_present_field_of_other_type.rs):
  a builder step that reads a set field as the wrong type; `[CGP-E051]` over the `[CGP-E112]` type
  mismatch, which names `App`'s field type `Settings`.
- [`data/extensible-data/builder_step_hint_other_field_type.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_step_hint_other_field_type.rs):
  a step called before its field is set, beside a step that sets a field of that name with another
  type, a step that sets another field of the same type, and an initializer; the help names
  `build_config` alone.
- [`data/extensible-data/builder_step_hint_borrowed_value.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_step_hint_borrowed_value.rs):
  two steps that give a `&'a str`, for a `String` field and for a `&'a str` one; the help names the
  second alone.
- [`data/extensible-data/builder_step_hint_associated_type.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_step_hint_associated_type.rs):
  a step and a field that name `String` through an associated type; each step has its help.
- [`data/extensible-data/builder_step_hint_generic_value.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_step_hint_generic_value.rs):
  steps that give a `Vec<T>`, any `T`, and a `(T, T)`; the help names only those that some `T` makes
  the field's type.
- [`data/extensible-data/builder_steps_set_an_unset_field.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_steps_set_an_unset_field.rs):
  a step and a `take_field` that read `config` before a field step or a record step sets it; one
  coalesced ``[CGP-E051] field `config` of `App` is not set``, whose help names both steps.
- [`data/extensible-data/downcast_on_let_else_remainder.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/downcast_on_let_else_remainder.rs):
  a downcast on the remainder of an earlier downcast, taken by `let … else`; `[CGP-E050]` says that
  the extractor does not implement `HasExtractor`.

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
- [`E0277`](../error_codes/e0277.md), [`E0271`](../error_codes/e0271.md),
  [`E0599`](../error_codes/e0599.md), and [`E0308`](../error_codes/e0308.md): the Rust error codes
  this class is reported under.
