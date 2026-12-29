# The `cgp_auto_dispatch` AST stack

The `cgp_auto_dispatch` stack is the AST types `#[cgp_auto_dispatch]` moves through:
`ItemCgpAutoDispatch`, `PreprocessedCgpAutoDispatch`, and the `EvaluatedCgpAutoDispatch`
intermediate representation (IR). Data flows in one direction: a `syn::ItemTrait` becomes
`ItemCgpAutoDispatch`, which `preprocess`es into `PreprocessedCgpAutoDispatch`, whose `eval` builds
the IR through [the dispatch walk](dispatch.md). The [entrypoint
document](../entrypoints/cgp_auto_dispatch.md) covers what the macro emits; this document covers the
types and the functions that connect them to the walk.

## `ItemCgpAutoDispatch`

`ItemCgpAutoDispatch` is the raw input stage: the annotated trait. Its `preprocess` checks that every
trait item is a method or an associated type that the macro can dispatch:

- **`check_where_clause`** rejects a trait `where` predicate that names one of the trait's own
  associated types, found by the `OwnTypeFinder` visitor through `self_projection`.
- **Each method** goes through `receiver_record`, which rejects a missing or typed receiver, and
  `check_projections`, whose `OtherTraitProjection` visitor rejects `<Self as Other>::X` through a
  trait other than the annotated one.
- **Each associated type** goes through `check_associated_type`, which rejects generic parameters
  and a `where` clause.
- **An associated const** fails with the shared `associated_const_error`, and any other item with
  "Only methods and associated types are allowed in a dispatch trait".
- **A trait without methods** fails after the items, at its name.

`syn` already rejects a receiver after a method's first input, so `preprocess` does not check for it.

## `PreprocessedCgpAutoDispatch`

`PreprocessedCgpAutoDispatch` holds the checked trait. Its `eval` calls `to_plain_trait_dispatch`,
which runs, in order:

- **`receiver_records`** for the trait's `DispatchRecords`: every method at its receiver with the
  receiver's form, the trait's own associated types, and an empty list of imported types.
- **`validate_dispatch`** with `DispatchMacro::AutoDispatch`, which rejects `Self` outside the
  receiver and a supertrait's type projected on `Self`, in this macro's wording.
- **`DispatchSpec::for_plain_trait`**, the walk's specification, with `__Variants__` as the
  dispatched parameter and `DispatchCallee::OwnTrait` as the callee.
- **`build_dispatch_items`**, the helpers, the walks, and their `DispatchEntry`.
- **`to_blanket_impl`**, which wraps the entry in `impl<__Variants__, …> Trait<…> for __Variants__`,
  adds `__Variants__: Supertraits` when the trait has any, takes the trait's `unsafe`, and re-spans
  the impl's boundary tokens onto the trait identifier with `override_item_span`.

## `EvaluatedCgpAutoDispatch`

`EvaluatedCgpAutoDispatch` is the IR: the trait, emitted unchanged; the hidden helper and walk
traits with their impls; and the blanket impl. Its `to_items` returns them in that order.
