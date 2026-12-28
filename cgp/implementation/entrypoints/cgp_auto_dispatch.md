# `#[cgp_auto_dispatch]`: implementation

`#[cgp_auto_dispatch]` takes a plain trait with one impl per payload type and appends the code that
makes the trait work on every extensible enum of those payloads: the hidden helper and walk traits
of [the dispatch walk](../asts/dispatch.md), and a blanket impl of the trait for a fresh enum
parameter that starts the walks. This document covers how the macro is built; for the accepted
syntax and the full expansion, read the reference document
[reference/macros/cgp_auto_dispatch.md](../../reference/macros/cgp_auto_dispatch.md).

## Entry point

The macro is the `cgp_auto_dispatch` function in
[cgp-macro-lib/src/cgp_auto_dispatch.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-lib/src/cgp_auto_dispatch.rs),
forwarded from the proc-macro shim in `cgp-macro` and re-exported by `cgp-core`'s prelude, which
`cgp::prelude` includes. It rejects any attribute argument ("`#[cgp_auto_dispatch]` takes no
arguments"), parses the body as a `syn::ItemTrait`, builds an `ItemCgpAutoDispatch`, runs
`preprocess()?.eval()?`, and emits the `EvaluatedCgpAutoDispatch`'s `to_items()`. The stages live in
`cgp-macro-core`'s `types/cgp_auto_dispatch/` and are documented in the
[`cgp_auto_dispatch` AST stack](../asts/cgp_auto_dispatch.md).

The macro is additive: the trait itself is unchanged, so the per-payload impls the user writes still
satisfy it directly. Everything the macro produces is emitted *after* the trait: the helper and walk
traits with their impls, then the blanket impl.

## Pipeline

The pipeline is three stages:

- **`preprocess`** rejects the shapes the macro cannot dispatch, in order: a trait `where` clause
  that names one of the trait's own associated types, then, at the first item that has one, an
  associated const, an associated type with generic parameters or a `where` clause, an item other
  than a method or an associated type, a method with a missing or typed receiver, and a method that
  projects a type on `Self` through another trait than its own; and last a trait without methods.
- **`eval`** calls `to_plain_trait_dispatch`, which records every method's receiver with
  `receiver_records`, rejects the remaining shapes with `validate_dispatch` in
  `#[cgp_auto_dispatch]`'s wording, builds the walk's specification with
  `DispatchSpec::for_plain_trait`, generates the walks with `build_dispatch_items`, and wraps their
  entry in the blanket impl with `to_blanket_impl`.
- **`to_items`** returns the trait, the walks' items, and the blanket impl, in that order.

The rejections each report through `Error::new_spanned` on the offending item:

- **A trait `where` clause on an own associated type:** "`#[cgp_auto_dispatch]` cannot serve a trait
  `where` clause that names the trait's own associated type `Unit`; bound the associated type
  itself, as `type Unit: …`", since the enum's impl would bound its own type and overflow the trait
  solver (`E0275`).
- **An associated const:** "`#[cgp_auto_dispatch]` cannot serve a trait with an associated const,
  since nothing makes the variants agree on its value", the shared `associated_const_error`.
- **An associated type with generics or a `where` clause:** "`#[cgp_auto_dispatch]` cannot serve an
  associated type with generic parameters or a `where` clause", since its helper trait would have to
  take them.
- **Any other item:** "Only methods and associated types are allowed in a dispatch trait".
- **A missing receiver:** "Dispatcher method must have a self argument", from `receiver_record`.
- **A typed receiver** such as `self: Box<Self>`: "Dispatcher method receiver must be `self`,
  `&self`, or `&mut self`", from `receiver_record`.
- **A projection through another trait:** `<Self as Other>::X`, which names a supertrait's type even
  beside an own `X`: "the method `other`'s signature projects a supertrait's associated type on
  `Self`, which `#[cgp_auto_dispatch]` cannot require each payload to share".
- **A trait without methods:** "`#[cgp_auto_dispatch]` needs at least one method, since only a
  method makes it require the trait of each variant's payload". The blanket impl's bounds on the
  payloads all come from the methods' walks, so without one it would cover any type with
  `HasFields` that meets the trait's own bounds. Serving such a trait would take a walk without a
  method, which bounds each payload and compares the associated types.

`validate_dispatch` then rejects `Self` outside the receiver, in an argument, a return type, or a
method's bounds other than `where Self: Sized`, and a supertrait's type projected as `Self::X`, with
the messages the [dispatch walk's Validation](../asts/dispatch.md#validation) describes.

## Generated items

The specification's callee is `DispatchCallee::OwnTrait`, so the walks lack the `__Inner__`
parameter that a component's walks take. Each walk's `Either` impl bounds `__Value__: Trait<…>` and
calls `<__Value__ as Trait<…>>::method(…)` on the matched payload. The specification's dispatched
parameter is `__Variants__`, which the trait's generics do not name, so the walks take the trait's
parameters unchanged.

`to_blanket_impl` writes `impl<__Variants__, …> Trait<…> for __Variants__` around the walks'
`DispatchEntry`:

- **Generics:** `__Variants__` first, then the entry's: the trait's generics and one parameter per
  associated type, with the entry's predicates, which bound `__Variants__` by `HasFields` and the
  extractor trait of each method's receiver and its `Fields` by each walk and helper.
- **Supertraits:** `__Variants__: Supertraits` when the trait has any, since implementing the trait
  for every `__Variants__` would otherwise need each supertrait to hold for every type.
- **Items:** `type X = __X__;` for each associated type, then each method with the trait's own
  signature, its arguments rebound by position as `__arg_i__` without `mut`, and a body that calls
  the method's walk on `<__Variants__ as HasFields>::Fields` with the receiver's extractor.
- **Safety and spans:** the impl takes the trait's `unsafe`, and its boundary tokens are re-spanned
  onto the trait identifier with `override_item_span`, so an error on the impl points at the trait.

For `fn area(&self) -> f64;` the blanket impl reads:

```rust
impl<__Variants__> HasArea for __Variants__
where
    __Variants__: HasFields + HasExtractorRef,
    for<'__a__> <__Variants__ as HasFields>::Fields: __CgpDispatchWalk__HasArea__area<
        '__a__,
        <__Variants__ as HasExtractorRef>::ExtractorRef<'__a__>,
    >,
{
    fn area(&self) -> f64 {
        <<__Variants__ as HasFields>::Fields as __CgpDispatchWalk__HasArea__area<'_, _>>::dispatch(
            HasExtractorRef::extractor_ref(self),
        )
    }
}
```

Every CGP name in the expansion, the extractor traits, `HasFields`, `Either`, `Field`, `Void`,
`ExtractField`, and `FinalizeExtract`, is emitted through an `exports` marker, so the expansion
resolves with only `cgp` in scope.

## Behavior and corner cases

**A trait `where` clause bounds the enum and each payload.** `DispatchSpec::for_plain_trait` renames
each `Self` in the trait's `where` clause to `__Variants__`. The blanket impl then carries the bound
for the enum, and the walk, which copies the predicates that mention the dispatched parameter with
`__Value__` in its place, carries it for each payload, as a supertrait would be.

**A method's `where Self: Sized` passes.** `validate_dispatch` accepts exactly that bound under
`#[cgp_auto_dispatch]`, since each step of the walk and each payload is a sized type, and rejects
`Self` in a method's other bounds.

**Own associated types are named either way.** A method may name an associated type as `Self::Unit`
or `<Self as HasUnit>::Unit`, and the walk replaces both with the type's parameter. A projection
through another trait names that trait's type, so preprocessing rejects it, as it rejects a
supertrait's `Self::Error`.

The walk's lifetime cases, its handling of `async` methods and `#[track_caller]`, and its explicit
method arguments are the [dispatch walk's Behavior and corner
cases](../asts/dispatch.md#behavior-and-corner-cases).

## Failure modes

**A payload without the trait fails at the call, not at its cause.** The blanket impl's walk bound
holds only when every variant's payload implements the trait, and the macro cannot see the enum's
variants, so a missing payload impl surfaces where the enum's method is called. The compiler reports
`E0277` with a headline on `HasFields` for the payload, since it tries the blanket impl for the
payload, and notes that name the walk's step for the variant:

```rust
impl HasArea for Circle { /* … */ }   // but no impl for Rectangle
let _ = Shape::Circle(Circle).area();  // E0277: `Rectangle: HasFields` is not satisfied
```

This is the [hidden unsatisfied dependency](../../errors/hidden/unsatisfied-dependency.md) class,
pinned by the `cargo-cgp` fixture
[`hidden/unsatisfied-dependency/auto_dispatch_missing_variant_impl.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/auto_dispatch_missing_variant_impl.rs).
`cargo-cgp` reads the walk's step and names the payload and its variant as `[CGP-E130]`.

**A hand-written impl of the trait for an extensible enum conflicts with the blanket impl** with
`E0119` when every payload implements the trait, since the blanket impl then covers the enum. When a
payload lacks the impl, the coherence check sees the walk's bound fail, and the two impls do not
overlap. An impl for a foreign payload or for `Nil` conflicts whatever the payloads, since an
upstream crate may yet implement `HasFields` and the extractor traits for that type. The macro
cannot see the other impls in the crate, so the compiler's coherence check reports each conflict:

```rust
impl HasArea for Shape { /* … */ }  // E0119, when every payload of Shape implements HasArea
impl HasArea for u64 { /* … */ }    // E0119, upstream crates may add `HasFields` for `u64`
```

**A return type that hides its lifetime fails in the walk.** A return type such as `Cow<str>` under
`&self` carries a lifetime parameter without writing it. The walk then lacks a token to rename, and
its method lacks a borrowed input for the lifetime, so the compiler reports `E0106`, whose help
names the generated `'__a__`. Whether a path hides a lifetime is recoverable only from the type's
definition, which the macro cannot see. Writing the lifetime out as `Cow<'_, str>` avoids the error,
and the same type in an argument compiles.

## Snapshots

The expansion is pinned in the `auto_dispatch` target, which owns this macro's snapshots, each with
a `Shows:` claim:

- [auto_dispatch/self_only.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/auto_dispatch/self_only.rs):
  an owned receiver: a walk without a lifetime, over `HasExtractor`, and a blanket impl without
  `for<…>`.
- [auto_dispatch/self_ref_only.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/auto_dispatch/self_ref_only.rs):
  a shared receiver: a walk over `'__a__` and `HasExtractorRef`, and a `for<'__a__>` bound.
- [auto_dispatch/self_mut_only.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/auto_dispatch/self_mut_only.rs):
  the same over `HasExtractorMut`.
- [auto_dispatch/multi_args_ref.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/auto_dispatch/multi_args_ref.rs):
  arguments after the receiver passed on by position, with the method's `'a` renamed to `'__a__`.
- [auto_dispatch/self_ref_return_explicit_ref.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/auto_dispatch/self_ref_return_explicit_ref.rs):
  a method lifetime on the receiver and the return renamed to the walk's.
- [auto_dispatch/elided_lifetimes.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/auto_dispatch/elided_lifetimes.rs):
  an elided return tied to `'__a__`, with the arguments' lifetimes left elided.
- [auto_dispatch/generics.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/auto_dispatch/generics.rs):
  the trait's parameters as the walk's, and an owned receiver whose return borrows an argument.
- [auto_dispatch/async_self_ref_only.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/auto_dispatch/async_self_ref_only.rs):
  an async walk without `'__a__`, returning a future and reading the payload through `Borrow`.
- [auto_dispatch/supertrait.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/auto_dispatch/supertrait.rs):
  the supertrait as a bound on `__Variants__`.
- [auto_dispatch/associated_types.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/auto_dispatch/associated_types.rs):
  the helper trait, its parameter in the walk, and `type Unit` in the blanket impl.
- [auto_dispatch/method_generics.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/auto_dispatch/method_generics.rs):
  the walk's method keeping its type and const parameters, the calls that name them, and a variant
  bound that names none of them.

`raw_method_name.rs` has no snapshot: its runtime test is the check that the walk's name compiles
for a method named `r#type`.

## Tests

The behavioral tests in the `auto_dispatch` target of `cgp-tests` cover each receiver form, the
walk's reach over the variant list, the lifetime handling, the new shapes, and the concerns of the
blanket impl:

- [auto_dispatch/shape.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/auto_dispatch/shape.rs):
  a realistic `Shape` enum with a `&self` reader (`area`) and a `&mut self` mutator (`scale`).
- [auto_dispatch/self_only.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/auto_dispatch/self_only.rs),
  [auto_dispatch/self_ref_only.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/auto_dispatch/self_ref_only.rs),
  [auto_dispatch/self_mut_only.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/auto_dispatch/self_mut_only.rs):
  the by-value, `&self`, and `&mut self` forms without further arguments.
- [auto_dispatch/multi_args.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/auto_dispatch/multi_args.rs),
  [auto_dispatch/multi_args_ref.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/auto_dispatch/multi_args_ref.rs),
  [auto_dispatch/multi_args_owned_self.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/auto_dispatch/multi_args_owned_self.rs):
  the argument-taking forms.
- [auto_dispatch/argument_order.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/auto_dispatch/argument_order.rs):
  two arguments of one type that reach the payload in their order, through every step of the walk,
  under each receiver form.
- [auto_dispatch/variant_positions.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/auto_dispatch/variant_positions.rs):
  the one variant of a single-variant enum, and the first, middle, and last variants of a
  three-variant enum, under each receiver form.
- [auto_dispatch/variant_tags.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/auto_dispatch/variant_tags.rs):
  two variants of one payload type, which a walk step must tell apart by the tag.
- [auto_dispatch/self_ref_return_implicit_ref.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/auto_dispatch/self_ref_return_implicit_ref.rs),
  [auto_dispatch/self_ref_return_explicit_ref.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/auto_dispatch/self_ref_return_explicit_ref.rs):
  a reference return type with an elided versus an explicit lifetime.
- [auto_dispatch/named_lifetimes.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/auto_dispatch/named_lifetimes.rs):
  a method's own lifetime on its receiver, which becomes `'__a__`, and a trait lifetime parameter,
  which stays a parameter of the walk.
- [auto_dispatch/elided_lifetimes.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/auto_dispatch/elided_lifetimes.rs):
  a borrow returned from `&self` outliving a shorter-lived argument, references nested in
  `Option`, a by-value `self` whose elided return takes its argument's lifetime, and a `Fn(&str)`
  argument.
- [auto_dispatch/borrowing_enum.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/auto_dispatch/borrowing_enum.rs):
  an enum that borrows a local value, dispatched by `&'a self` for a trait lifetime parameter.
- [auto_dispatch/multi_methods.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/auto_dispatch/multi_methods.rs):
  a trait mixing `&self`, `&mut self`, and `self` methods over one enum.
- [auto_dispatch/generics.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/auto_dispatch/generics.rs):
  a generic trait (`CanCall<T>`) whose per-variant impls add their own bounds, a trait with a
  lifetime and a const parameter (`CanScale<'a, N>`), and a trait whose parameters have defaults
  (`CanCount<T = u8, const N: usize = 1>`), called at its defaults and at explicit arguments.
- [auto_dispatch/method_generics.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/auto_dispatch/method_generics.rs):
  methods with their own type and const parameters, a const parameter that no input names, a type
  parameter beside an `impl Trait` argument and an early-bound lifetime, and an `async` method with
  a const parameter.
- [auto_dispatch/associated_types.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/auto_dispatch/associated_types.rs):
  an associated type shared by every payload, a bounded one, and both projection forms.
- [auto_dispatch/where_self.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/auto_dispatch/where_self.rs):
  a trait-level `where Self: Clone`, a bound on a supertrait's type, and a method's
  `where Self: Sized`.
- [auto_dispatch/supertrait.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/auto_dispatch/supertrait.rs):
  a dispatch trait whose supertrait is another dispatch trait.
- [auto_dispatch/default_method.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/auto_dispatch/default_method.rs):
  a method with a default body, used by one payload and overridden by the other.
- [auto_dispatch/caller_location.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/auto_dispatch/caller_location.rs):
  a `#[track_caller]` method whose payload reads `Location::caller()` through the blanket impl and
  the walk.
- [auto_dispatch/async_self_only.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/auto_dispatch/async_self_only.rs),
  [auto_dispatch/async_self_ref_only.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/auto_dispatch/async_self_ref_only.rs),
  [auto_dispatch/async_self_mut_only.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/auto_dispatch/async_self_mut_only.rs),
  [auto_dispatch/async_multi_args.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/auto_dispatch/async_multi_args.rs),
  [auto_dispatch/async_multi_args_ref.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/auto_dispatch/async_multi_args_ref.rs),
  [auto_dispatch/async_multi_args_owned_self.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/auto_dispatch/async_multi_args_owned_self.rs),
  [auto_dispatch/async_generics.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/auto_dispatch/async_generics.rs):
  the same shapes stacked with [`#[async_trait]`](async_trait.md).
- [auto_dispatch/async_send.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/auto_dispatch/async_send.rs):
  the dispatched future is `Send` when each variant's future is, under each receiver form.
- [auto_dispatch/nested_enum_payload.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/auto_dispatch/nested_enum_payload.rs):
  a payload that is itself an extensible enum, which implements the trait through the same blanket
  impl.
- [auto_dispatch/boxed_recursive_payload.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/auto_dispatch/boxed_recursive_payload.rs):
  an enum that holds itself through `Box`, whose boxed payload calls the trait on the enum.
- [auto_dispatch/consumer_traits_in_scope.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/auto_dispatch/consumer_traits_in_scope.rs):
  a module that imports the extractor traits the walk calls and a trait whose method `dispatch`
  every type implements, pinning that the walk's calls are qualified.
- [auto_dispatch/method_name_in_scope.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/auto_dispatch/method_name_in_scope.rs):
  a free function named after a method, and two dispatch traits that share a method name in one
  module.
- [auto_dispatch/raw_method_name.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/auto_dispatch/raw_method_name.rs):
  a method named `r#type`.
- [auto_dispatch/cross_module.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/auto_dispatch/cross_module.rs):
  a `pub` and a `pub(crate)` trait declared in one module, their payloads and enum in another, and
  the call in a third.
- [auto_dispatch/without_prelude.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/auto_dispatch/without_prelude.rs):
  the macro invoked by path in a module without `cgp::prelude::*` that declares its own items named
  like the expansion's.
- [auto_dispatch/types.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/auto_dispatch/types.rs)
  is the shared fixture the shape tests import: the `FooBar` enum, derived with `CgpVariant`, over
  the unit structs `Foo` and `Bar`.

The `generated_docs` module of `cgp-tests`' library holds a dispatch trait with an argument and an
associated type, which the `msrv` job builds, and `cgp-no-std-tests` builds one with a method type
parameter and an associated type without `std`. The shared walk's unit tests, `plain_trait_items.rs`
and `receiver_records.rs` among them, are in the `dispatch_walk` target, which
[the dispatch walk's Tests](../asts/dispatch.md#tests) indexes.

The failure cases pin each rejection and its message with `assert_macro_rejects_with`:

- [parser_rejections/cgp_auto_dispatch.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/parser_rejections/cgp_auto_dispatch.rs)
  covers a method without a `self` receiver, an associated const, a typed receiver, an attribute
  argument, a generic associated type, an associated type's `where` clause, an item other than a
  method or an associated type, `Self` in an argument, a return type, and a method's bounds, a
  supertrait's type projected on `Self`, a trait `where` clause on an own associated type, and
  `<Self as Other>::Unit` beside an own `Unit`.

The cross-crate cases are `cargo-cgp` fixtures backed by two auxiliary crates:
[`ok/cross_crate_dispatch_enum.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/ok/cross_crate_dispatch_enum.rs)
implements and dispatches traits declared in another crate over its own payloads and enum, and
[`ok/cross_crate_dispatch_payloads.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/ok/cross_crate_dispatch_payloads.rs)
spreads the traits, the payloads, and two enums over three crates.
[`ok/auto_dispatch.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/ok/auto_dispatch.rs)
pins the fully expanded code in its `.expand.rs`.
[`ok/auto_dispatch_shared_method_name.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/ok/auto_dispatch_shared_method_name.rs)
compiles two traits in one module that share two method names.
[`ok/auto_dispatch_cow_argument.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/ok/auto_dispatch_cow_argument.rs)
compiles a `Cow<str>` argument with its lifetime elided.

## Source

- Entry point: `cgp_auto_dispatch` in
  [cgp-macro-lib/src/cgp_auto_dispatch.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-lib/src/cgp_auto_dispatch.rs),
  forwarded from the proc-macro shim in
  [cgp-macro/src/lib.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro/src/lib.rs).
- The stages: [the `cgp_auto_dispatch` AST stack](../asts/cgp_auto_dispatch.md), in
  [cgp-macro-core/src/types/cgp_auto_dispatch/](https://github.com/contextgeneric/cgp/tree/main/crates/macros/cgp-macro-core/src/types/cgp_auto_dispatch/).
- The walk they share with `#[derive_dispatch]`: [the dispatch walk](../asts/dispatch.md), in
  [cgp-macro-core/src/types/dispatch/](https://github.com/contextgeneric/cgp/tree/main/crates/macros/cgp-macro-core/src/types/dispatch/).
