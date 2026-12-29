# `#[cgp_auto_dispatch]`: implementation

`#[cgp_auto_dispatch]` leaves its trait as it is, and appends the hidden traits of
[the dispatch walk](../asts/dispatch.md) with a blanket impl that starts the walks. Most of the work
is the walk's, which the macro shares with
[`#[derive_dispatch]`](../asts/attributes/derive_dispatch.md). This document has what belongs to
this macro alone. The [reference](../../reference/macros/cgp_auto_dispatch.md) has the accepted
syntax, the messages, and the expansion.

## Pipeline

The types in `types/cgp_auto_dispatch/` of `cgp-macro-core` take the trait through three stages:

- **`ItemCgpAutoDispatch::preprocess`** refuses first, before the shared checks of the walk: a
  method that `receiver_record` cannot read, a projection through another trait, an associated type
  with parameters or a `where` clause, and the two shapes [below](#checks-of-this-macro-alone).
- **`PreprocessedCgpAutoDispatch::eval`** calls `to_plain_trait_dispatch`. It records each method's
  receiver, runs `validate_dispatch` with the wording of this macro, builds the walks from
  `DispatchSpec::for_plain_trait`, and wraps their entry with `to_blanket_impl`.
- **`EvaluatedCgpAutoDispatch::to_items`** gives the trait, the hidden items, and the blanket impl.

The callee of the walk is `DispatchCallee::OwnTrait`, so a matched variant calls the trait's method
on the payload itself. The walk then needs no parameter for a provider.

### Checks of this macro alone

Two shapes of a trait are refused because of the blanket impl:

- **A `where` clause of the trait that names an own associated type:** the enum's impl would bound
  its own type, which overflows the trait solver (`E0275`). As a bound on the type itself, it works.
- **A trait without methods:** each bound on a payload comes from a method's walk. Without one, the
  blanket impl would cover every type with `HasFields` that meets the trait's own bounds. Serving
  such a trait would take a walk without a method.

A qualified projection through another trait needs a check here, because the shared
`find_dispatched_type` [compares the name of the type alone](../asts/dispatch.md#validation).

## The blanket impl

`to_blanket_impl` writes `impl<__Variants__, …> Trait<…> for __Variants__` around the walks'
`DispatchEntry`, which has the generics, the predicates, the associated types, and the bodies. It
adds what only a blanket impl needs:

- **The supertraits:** `__Variants__: Supertraits`. The impl covers every type, so each supertrait
  would otherwise have to hold for every type.
- **The trait's `unsafe`.**
- **The span:** `override_item_span` puts the boundary tokens on the trait's name, so an
  [error on the impl](../README.md#spans) points there.

The macro sees neither the enum nor the other impls of the trait. So it leaves two mistakes to the
compiler: a payload that lacks the trait, which fails where the enum's method is called, and an impl
by hand that the blanket impl also covers. The reference has
[both errors](../../reference/macros/cgp_auto_dispatch.md#known-issues), and `cargo-cgp` explains
them.
