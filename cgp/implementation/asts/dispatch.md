# The dispatch walk

The dispatch walk is the code in `cgp-macro-core`'s `types/dispatch/` module that makes a trait
reach the payload of an extensible enum's current variant, and both
[`#[derive_dispatch]`](attributes/derive_dispatch.md) and
[`#[cgp_auto_dispatch]`](cgp_auto_dispatch.md) generate their dispatch through it. Each macro builds
a `DispatchSpec` from its trait, the walk turns the specification into hidden traits and impls, and
the macro wraps the walk's `DispatchEntry` in the impl that starts the walk: a `UseDispatch`
provider impl for a component, or a blanket impl for a plain trait. For what each macro accepts and
emits, read the reference documents
[reference/attributes/derive_dispatch.md](../../reference/attributes/derive_dispatch.md) and
[reference/macros/cgp_auto_dispatch.md](../../reference/macros/cgp_auto_dispatch.md).

## The module

The module holds every part that the two macros share, and depends on neither macro's code, only on
`cgp-macro-core`'s `exports` and `functions`. The marker pass of `#[derive_dispatch]` in
`types/attributes/derive_dispatch/`, the `UseDispatch` impl in
`types/cgp_component/evaluated/to_dispatch_items.rs`, and `#[cgp_auto_dispatch]`'s stages in
`types/cgp_auto_dispatch/` each depend on it, so the dispatch modules form a tree. Its files hold
one part each:

- **`records.rs`:** `DispatchTarget`, `DispatchForm`, `DispatchPosition`, `DispatchMethodRecord`,
  and `DispatchRecords`, what a macro records about each method.
- **`receiver_records.rs`:** `receiver_records` and `receiver_record`, the records of a plain trait.
- **`find_type.rs`:** `find_dispatched_type`, `DispatchedTypeUse`, `self_projection`, and
  `SelfProjection`.
- **`substitute.rs`:** `dispatched_bounds`, `undispatched_part`, `is_relaxed`,
  `where_predicate_mentions`, `bounds_mention`, and `first_use_in_bounds`.
- **`validate.rs`:** `validate_dispatch`, `DispatchMacro`, `reject_associated_consts`, and
  `associated_const_error`.
- **`spec.rs`:** `DispatchSpec`, `DispatchAssocType`, and `DispatchMethodSpec`, with the
  constructors `for_component` and `for_plain_trait`.
- **`callee.rs`:** `DispatchCallee`, what a matched variant calls.
- **`lifetime.rs`:** `WalkLifetime`, `classify_walk_lifetime`, and `tie_walk_lifetime`, with two
  lifetime visitors. `NameElidedLifetimes` stands in the crate's `visitors/`, since `#[derive_dyn]`
  uses it too.
- **`future.rs`:** `future_output`, which reads an asynchronous method's output.
- **`projections.rs`:** `Projection` and `imported_projections`, the imported types of a component's
  receiver dispatch.
- **`shape.rs`:** the private `TraitShape`, which every generated item reads.
- **`assoc.rs`:** the helper trait of each associated type.
- **`walk.rs`:** the private `MethodWalk`, each method's walk trait with its `Either` and `Void`
  impls.
- **`entry.rs`:** `DispatchEntry` and `DispatchEntryMethod`.
- **`walk_names.rs`:** `WalkNames`, the one source of the parameters that a walk takes for types.
- **`items.rs`:** `DispatchItems`, `build_dispatch_items`, and a component's entry point,
  `to_component_dispatch_items`.

Each public item has one path, `cgp_macro_core::types::dispatch`, from `mod.rs`'s re-exports; the
private `TraitShape` and `MethodWalk`, and the lifetime and projection visitors, stay inside the
module.

## The records

`DispatchRecords` is what a macro learns about its trait before the walk reads it: the target, one
`DispatchMethodRecord` per method, the trait's own associated types, and, under a component's
receiver dispatch, the own names of the types the trait imports with `#[use_type]`. Its invariant
holds one record per method, in order, each at the `Receiver` position exactly when the target is
`Receiver`:

- **`DispatchTarget`:** `Receiver`, or `TypeParam(P)` for a component that dispatches on an argument
  of its type parameter `P`.
- **`DispatchPosition`:** `Receiver`, or `Argument(i)`, the index among all of the method's inputs.
  The receiver counts, so the index is the same in a provider trait, whose context argument takes
  the receiver's place.
- **`DispatchForm`:** `Owned`, `Ref(lifetime)`, or `Mut(lifetime)`, with the lifetime the marked
  borrow writes, which decides the extractor trait the walk uses.

`DispatchRecords::method` finds a method's record by the method's name, so nothing joins the records
and a trait's methods by position.

`#[derive_dispatch]` builds the records in its marker pass. `#[cgp_auto_dispatch]` builds them with
`receiver_records`, which marks every method's receiver with the receiver's form, names the trait's
own associated types, and leaves the imported types empty. Its `receiver_record` rejects a method
without a receiver ("Dispatcher method must have a self argument") and a typed receiver such as
`self: Box<Self>`.

## Validation

`validate_dispatch(item_trait, records, macro_)` rejects trait shapes that a walk cannot serve,
whichever macro recorded the methods. `DispatchMacro`, `DeriveDispatch` or `AutoDispatch`, chooses
each message's wording, so `#[cgp_auto_dispatch]`'s errors never name `#[dispatch]`, and
`#[derive_dispatch]`'s keep the text that its rejection tests pin:

- **An associated const:** rejected through `reject_associated_consts`, since nothing makes the
  variants agree on its value.
- **The dispatched type elsewhere in a method:** in an unmarked argument, the return type, the
  method's generic bounds, or its `where` clause, each found through `find_dispatched_type`. Under
  `#[cgp_auto_dispatch]`, a method's `where Self: Sized` passes, since each step of the walk and
  each payload is sized.
- **The dispatched type in an associated type's bounds:** found through `first_use_in_bounds`.

`find_dispatched_type(ty, target, own_associated_types)` is a `syn::visit::Visit` walker. For a
type parameter target, it finds any path type whose first segment is `P`, so `P::Item` counts. For
the receiver target, it finds `Self` alone as a use of the dispatched type, and `Self::X` or
`<Self as Tr>::X` as a hand-written supertrait type when `X` is not one of the trait's own
associated types, so `Self::Summary` for the trait's own `Summary` passes. `self_projection` reads
both projection forms, with the trait's name for the qualified one; the walk's replacement of the
own types and `#[cgp_auto_dispatch]`'s preprocessing read projections through it.

**Some shapes that a walk cannot serve pass the checks,** by [the rule on simple
macros](https://github.com/contextgeneric/cgp/blob/main/crates/macros/README.md#keep-the-macros-simple).
Both references list them under Known limitations:
[`#[derive_dispatch]`](../../reference/attributes/derive_dispatch.md#known-limitations) and
[`#[cgp_auto_dispatch]`](../../reference/macros/cgp_auto_dispatch.md#known-limitations).
`find_dispatched_type` does not compare the trait of a qualified projection, which is why only
`#[cgp_auto_dispatch]`, with a check of its own, rejects one that shares an own type's name.

## The specification

`DispatchSpec` is the walk's whole input, without an `ItemTrait`. Its fields are private, and its
two constructors establish its invariant: one entry per method of the trait, in order, each with a
marked index inside its signature's inputs and the form that the input at that index takes. It
holds:

- **The prefix and the visibility:** the name after which the hidden traits are named, and their
  visibility, the trait's own.
- **The generics and the parameter:** the trait's generics, and the dispatched parameter, which is
  `P`, a component's context under receiver dispatch, or a plain trait's `__Variants__`.
- **The callee:** a `DispatchCallee`.
- **The associated types:** each with its bounds and its walk parameter, as `DispatchAssocType`.
- **The projections:** a component's imported types under receiver dispatch, from
  `imported_projections`.
- **The methods:** one `DispatchMethodSpec` each, with the method's signature, the position and form
  from its record, and its `#[track_caller]`.

The two constructors read different traits:

- **`for_component`:** reads the provider trait, whose signatures `#[use_type]` has rewritten, and
  the records of the trait as the user wrote it.
- **`for_plain_trait`:** reads the plain trait itself and its records. Each method keeps its own
  signature, with the receiver as the marked input at index 0, so the plain trait needs no rewrite
  into a provider form. The dispatched parameter is `__Variants__`, which the trait's generics do
  not name, so every generic passes to the walk unchanged, apart from each `Self` in the trait's
  `where` clause, which becomes `__Variants__`. A `where Self: Clone` then bounds the enum and,
  through the walk, each payload, as a supertrait does.

`TraitShape::new` reads the specification once into what every generated item shares: the trait's
generics with inline bounds moved to the `where` clause, its other parameters as declared and as
arguments, its predicates split by whether they mention the dispatched parameter, one parameter per
associated type and per projection, and the projections.

`WalkNames` gives each own and each imported type its parameter: `__X__` for `X`, or `__Xn__` with
the least `n` that keeps it apart from every other parameter in the walk's items. These are the
walk's fixed ones, `__Extractor__`, `__Tag__`, `__Value__`, `__Rest__`, and `__Inner__`, the trait's
own, with a component's `__Context__` among them, the dispatched one, and those of the other types.
So `type Value` takes `__Value1__`, and an own `Error` beside an imported one takes `__Error__`, and
the import `__Error1__`.

## The callee

`DispatchCallee` names what a matched variant calls, and every difference between the two macros'
walks goes through it:

| | `Provider { target }` (`#[derive_dispatch]`) | `OwnTrait` (`#[cgp_auto_dispatch]`) |
| --- | --- | --- |
| Target | the receiver or a type parameter | the receiver |
| Walk parameter | `__Inner__` | none |
| Bound on a variant | `__Inner__: AreaCalculator<__Value__>` | `__Value__: HasArea` |
| Call | `<__Inner__ as AreaCalculator<__Value__>>::area(…)` | `<__Value__ as HasArea>::area(…)` |
| Associated type | `<__Inner__ as Provider<…>>::X` | `<__Value__ as Trait<…>>::X` |

`variant_bound` takes the associated-type equalities as an argument, as
`__Inner__: Summarizer<__Context__, __Value__, Summary = __Summary__>`, and `item_path` builds the
path of a method or an associated type. The callee carries the provider's target, so the trait's own
impl under argument dispatch cannot be built.

## The generated items

`build_dispatch_items(spec)` emits one helper per associated type, then one walk per method, and the
entry of the impl that starts the walks. A component's `to_component_dispatch_items` builds the
specification with `for_component` and calls it, and `#[cgp_auto_dispatch]`'s
`to_plain_trait_dispatch` builds it with `for_plain_trait`:

- **The helper** `__CgpDispatchType__{Prefix}__{Type}` has one `Either` impl, which takes the
  associated type from the first variant through the callee's `item_path`, and no `Void` impl, so an
  empty enum lacks an impl of a trait with associated types.
- **The walk** `__CgpDispatchWalk__{Prefix}__{method}` takes the walk lifetime when it has one, the
  trait's parameters other than the dispatched one, the callee's parameters, `__Extractor__`, and
  one parameter per associated type and per projection. Its method, `dispatch`, keeps the method's
  own generics and its inputs in order, with the extractor in the marked input's place, and its
  arguments renamed by position as `__arg_i__`, through `positional_ident`.
- **The walk's `Either` impl** tries one variant: it extracts the variant's field by its tag, and on
  a match calls the callee with the payload and the other arguments unchanged, while on a miss it
  passes the remainder and the same arguments to `__Rest__`. It bounds
  `__Extractor__: ExtractField<__Tag__, Value = …>`, the callee's variant bound, the rest of the list
  at the remainder, each copied bound on the dispatched parameter through `dispatched_bounds`, and
  each projection as `__Value__: Tr<X = __X__>`.
- **The walk's `Void` impl** ends the list with `finalize_extract`, which compiles only once every
  variant is ruled out, so the match is exhaustive without a fallback arm.
- **The entry,** a `DispatchEntry`, holds the trait's generics with the callee's and the associated
  types' parameters, the predicates that bound the dispatched type by `HasFields` and the extractor
  trait of each method's form and its `Fields` by each walk and helper, `type X = __X__;` for each
  associated type, and one `DispatchEntryMethod` per method, whose body calls the walk with the
  marked value's extractor. It leaves the impl header to each macro. The generics drop each
  parameter's default, as `T = u8`, since an impl's generics reject one. The trait keeps its
  defaults.

Every call through a walk names the method's own type and const parameters explicitly, as
`::<T, N>`, through `method_turbofish`, since a parameter that no input names, as `N` in
`fn f<const N: usize>(&self) -> usize`, cannot be inferred. Lifetimes stay implicit, since a
late-bound one cannot be named. Each CGP name in the items is emitted through an `exports` marker,
so the expansion resolves with only `cgp` in scope.

## The names

`walk_trait_ident(prefix, method)` returns `__CgpDispatchWalk__{prefix}__{method}`, and
`assoc_helper_ident(prefix, assoc_type)` returns `__CgpDispatchType__{prefix}__{assoc_type}`. The
prefix is the provider trait's name for a component and the trait's own name for a plain trait, and
both functions are in the module [`names`](../functions/derive/idents.md), so a method `r#type`
gives `…__type`. Each walk name starts with `__CgpDispatchWalk__`, each helper name with
`__CgpDispatchType__`, and a walk's `Either` and `Void` impls are for `cgp`'s own
`Either<Field<…>, …>` and `Void`. `cargo-cgp` recognizes a walk by its prefix and those impls, reads
the method from the part after the trait's name, and descends through the walk to each variant's
cause, as its [walk
document](../../../cargo-cgp/implementation/typed-resolution/walk.md#descending-a-dispatch-walk)
describes. A change to either function therefore changes what `cargo-cgp` matches.

## Behavior and corner cases

**The walk's lifetime is decided once per method.** `classify_walk_lifetime` gives each method one
`WalkLifetime`, from its form, its signature, its position, and its marked index:

- **`Owned`:** the form is owned, so the walk borrows nothing and takes no lifetime.
- **`Fixed(l)`:** the marked input borrows for a lifetime `l` that the method does not declare, such
  as a trait's `'a` in `&'a self` of `CanPrefix<'a>`, or `'static`. The walk keeps `l`, and the
  entry bounds the walk at `l` with `P: 'l`, without `for<'__a__>`.
- **`Quantified`:** the marked input borrows for an elided lifetime or one the method declares. The
  walk names it `'__a__` and takes it as a parameter, and the entry bounds the walk
  `for<'__a__>`.
- **`QuantifiedLifetimeFree`:** as `Quantified`, for an asynchronous method, an `async fn` or one
  that returns `impl Future`, whose signature, once tied to `'__a__`, names `'__a__` only in the
  marked input, as `names_lifetime_outside` decides.

`tie_walk_lifetime` rewrites the walk's signature for a borrowed form. A method lifetime on the
marked borrow, as `'a` in `fn label<'a>(&self, value: &'a T) -> &'a str`, leaves the method's
generics and becomes `'__a__` throughout. Under a borrowed receiver, `NameElidedLifetimes` names
each elided lifetime of the return type, and each `'_` there, `'__a__`, which the receiver's elision
gives it, skipping `Fn(..)` sugar and bare function types, which bind their own. The arguments'
elided lifetimes stay elided, since the walk keeps each method a method, so the compiler reads them
as it reads the trait: each elided input lifetime is distinct, and a borrow returned from `&self`
outlives a shorter-lived argument.

**An async walk over a borrow drops `'__a__` when it can.** A `QuantifiedLifetimeFree` walk takes no
lifetime parameter. Its `Either` impl bounds `<__Extractor__ as ExtractField<__Tag__>>::Value` by
`Borrow<__Value__>`, or `BorrowMut<__Value__>` for `&mut`, and calls the callee with
`borrow(&__value__)` or `borrow_mut(&mut __value__)`. The entry still bounds the walk `for<'__a__>`
over the extractor. With the parameter, rustc cannot prove the dispatched future `Send` (rust-lang
issue 100013). Without it, `Send` follows each variant's future.

**`async` is read from the signature.** A method that is an `async fn`, or whose return type is an
`impl Future`, gets a walk method that returns `impl Future` with an `async move` body that awaits
each call. `future_output` reads the future's `Output` for the walk's signature.

**`#[track_caller]` passes through the walk.** `DispatchMethodSpec` copies the method's
`#[track_caller]`, and the walk trait's `dispatch` declaration takes it, so every walk impl inherits
it. A payload's impl that reads `Location::caller()` therefore sees the dispatched call's location,
not the generated walk's.

**A hidden lifetime in a return type cannot be named.** A return type such as `Cow<str>` under
`&self` carries a lifetime parameter without writing it. The walk then lacks a token to rename, and
its method lacks a borrowed input for the lifetime to come from. The expansion therefore fails with
`E0106`, whose help names `'__a__`. `Cow<'_, str>` compiles, since the walk renames a written `'_`.
The same type in an argument keeps its elided lifetime and compiles.

**A `?Sized` stays where a type may lack a size, and never reaches a payload.** A payload stands in
a `Field`, which needs a size, while the walk's own parameters are sized unless they say otherwise:

- **The dispatched parameter:** `dispatched_bounds` leaves each `?Sized` out of the payload's
  bounds.
- **Another parameter:** a predicate such as `U: ?Sized + From<P>` mentions `P`, so the walk trait
  and its `Void` impl cannot state it. `undispatched_part` gives every item its `U: ?Sized`.
- **An own associated type:** its walk parameter and the helper's type take `?Sized` when the
  trait's type has it.
- **An imported type:** its bounds are out of the macro's sight. `stands_behind_references` gives
  its parameter `?Sized` when every method names it only as the target of a reference. An import
  used in another place, as `Error` in `Result<_, Error>`, may need a size, so it keeps a sized
  parameter.

**The synthetic names use the reserved double-underscore form.** `__Inner__`, `__Extractor__`,
`__Tag__`, `__Value__`, `__Rest__`, `__Variants__`, `'__a__`, and the `__arg_i__` bindings cannot
clash with a trait's own generics or arguments. The parameters that are derived from the names of
types avoid them through `WalkNames`.

## Tests

The shared parts have unit tests in the `dispatch_walk` target of `cgp-macro-tests`:

- [dispatch_walk/walk_lifetimes.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/dispatch_walk/walk_lifetimes.rs)
  checks `classify_walk_lifetime` over the small domain of a marked input's position, form, lifetime
  kind, asynchrony, and the places that name its lifetime, against a model of the rules in
  [Behavior and corner cases](#behavior-and-corner-cases).
- [dispatch_walk/component_specs.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/dispatch_walk/component_specs.rs)
  checks `DispatchSpec::for_component` against its postcondition.
- [dispatch_walk/plain_trait_items.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/dispatch_walk/plain_trait_items.rs)
  checks `DispatchSpec::for_plain_trait` and `to_plain_trait_dispatch` against their
  postconditions.
- [dispatch_walk/receiver_records.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/dispatch_walk/receiver_records.rs)
  checks `receiver_records` and its two rejections.
- [dispatch_walk/validation_wording.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/dispatch_walk/validation_wording.rs)
  checks `validate_dispatch`'s wording for each macro.
- [dispatch_walk/dispatched_type_uses.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/dispatch_walk/dispatched_type_uses.rs)
  classifies each type with `find_dispatched_type`, and reads projections with `self_projection`.
- [dispatch_walk/bound_substitution.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/dispatch_walk/bound_substitution.rs)
  rewrites the trait's bounds on the dispatched type for a payload.

Each macro's own tests check the walk through its expansion, as
[`#[derive_dispatch]`'s](attributes/derive_dispatch.md#tests) and
[`#[cgp_auto_dispatch]`'s](../entrypoints/cgp_auto_dispatch.md#tests) Tests sections index.

## Source

- The module:
  [crates/macros/cgp-macro-core/src/types/dispatch/](https://github.com/contextgeneric/cgp/tree/main/crates/macros/cgp-macro-core/src/types/dispatch/).
- `#[derive_dispatch]`'s callers: the marker pass in
  [types/attributes/derive_dispatch/markers.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/attributes/derive_dispatch/markers.rs),
  and the `UseDispatch` impl in
  [types/cgp_component/evaluated/to_dispatch_items.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/cgp_component/evaluated/to_dispatch_items.rs).
- `#[cgp_auto_dispatch]`'s caller: `to_plain_trait_dispatch` and `to_blanket_impl` in
  [types/cgp_auto_dispatch/blanket_impl.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/cgp_auto_dispatch/blanket_impl.rs).
