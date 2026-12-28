# `#[cgp_builder]`: implementation

`#[cgp_builder]` turns a function that calls builder steps into a composite builder by checking the
function, turning its `#[use_builder]` chains into impl parameters and `where` predicates, and
building the trait and its blanket impl with the builder `#[cgp_fn]` shares. This document covers
how that works internally; for the accepted syntax and the complete expansion a user sees, read the
reference document [reference/macros/cgp_builder.md](../../reference/macros/cgp_builder.md).

## Entry point

The macro is driven by the thin `cgp_builder` function in
[cgp-macro-lib/src/cgp_builder.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-lib/src/cgp_builder.rs),
which parses the item into a `syn::ItemFn` and the attribute into an optional trait-name `Ident`,
then runs one stage:

```rust
let items = ItemCgpBuilder { ident, item_fn }.to_items()?;
```

`cgp-macro` exports the attribute, and `cgp::prelude` and `cgp::macro_prelude` re-export it beside
`cgp_fn`. `#[use_builder]` and `#[finalize]` are inert attributes that the macro consumes, so
`cgp-macro` does not export them.

## Pipeline

`ItemCgpBuilder::to_items` in `types/cgp_builder/item.rs` runs these steps in order:

1. **Checks:** `reject_excluded_attributes` rejects each CGP attribute a composite does not take,
   from the `REJECTED_ATTRIBUTES` table with its reason; `reject_implicit_arguments` rejects an
   `#[implicit]` argument; `reject_borrowing_receiver` rejects a borrowing or typed receiver.
2. **Attributes:** `FunctionAttributes::parse` reads `#[use_type]`, the `#[use_builder]` chains, one
   per attribute, and `#[finalize]`, and keeps the other attributes raw.
3. **Chains:** `BuilderChains::new` checks the chains once, so later helpers take a value whose
   invariant holds: at least one chain, and every chain's last step either named with one shared
   name or unnamed, in which case the last output is `__Last__`. A last output without a name is
   then rejected unless the composite has `#[finalize]`.
4. **Predicates:** `chain_step_names` names each step's output and merges the steps that chains
   share, `chain_predicates` binds each step's `Output` from `Self` to the next name,
   `chain_params` lists the names once each, and `shared_type_predicates` adds each `#[use_type]`
   import's bound on every name.
5. **Finalize:** with `#[finalize]`, `finalize_target` reads the success type, turning
   `Self::Target` into `<Self as PartialData>::Target` with `Self: PartialData`, the last output
   gets `FinalizeBuild<Target = ...>`, and `finalize_block` wraps the body.
6. **Items:** the signature's success type becomes `Self::Output` through
   `ReturnShape::with_success`, and a `BlanketTraitBuilder` emits the trait with the supertrait
   `IsCompositeBuilderStep`, `type Output`, and the method, and the impl with the names as impl
   generics and the predicates as extra predicates.

## Generated items

The macro emits two items: the trait, which carries the function's visibility, a generated doc
naming the composite, `type Output`, and the method with the function's doc, or a generated one;
and the blanket impl over `__Context__`. Raw attributes such as `#[async_trait]`, `#[cfg]`, and
`#[allow]` go on both. The builder's `strip_patterns` drops `mut` from a `mut self` receiver in the
trait's declaration, which a method without a body may not carry (`E0642`), while the impl keeps it.

## Behavior and corner cases

- **One chain per attribute:** `FunctionAttributes::parse` pushes each `#[use_builder]` as its own
  `BuilderChain`, so repeated attributes declare branches rather than a longer chain.
- **Hidden names:** `step_name` gives an unnamed step before the last `__Chain{c}Step{s}__`, from
  its chain and position, and a chain's last step takes the last output.
- **Merged steps:** `chain_step_names` keys each step by its input and its trait path's tokens, and
  merges the steps with one key into one name when at most one of them is named: that name, or the
  first step's hidden name. A last output counts as named, `__Last__` included. Each pass merges one
  key's steps, and passes repeat until nothing changes, so the steps after a merged step merge as
  well. Two or more different names with one key stay apart, and the hidden steps beside them take
  one hidden name.
- **Shared predicates:** `push_unique` drops a predicate whose tokens an earlier chain already
  added, such as a first step that two chains share.
- **Step arguments:** `with_output_binding` appends `Output = Name` inside the step path's last
  angle brackets, as `BuildLabel<T, Output = Built>`, and creates them when the path has none.
- **Shared types:** `shared_type_predicates` resolves the `#[use_type]` imports on `Self` with
  `resolved_specs_for` and binds every imported type without arguments of its own, equality pins
  included. An import `in` another context does not add a bound.
- **The finalize body:** a sync body runs as `(move || -> R { body })()` and an async one as
  `async move { body }.await`, where `R` is the success type's wrapper around the last output;
  The wrapper then maps `finalize_build` over a `Result` or applies it to a plain value, naming
  it through `cgp::macro_prelude`'s `FinalizeBuild`.

## Failure modes

The macro leaves these cases to the compiler. It cannot see which fields a step builds, which
chains the body calls, or whether the chains' outputs can agree:

- **Chains that end in different partial records** compile at the definition, and every call fails
  with an `E0599` that names the composite's trait but not the cause.
- **A success type that names an earlier step's output** compiles, and so does one that names no
  output, such as a tuple around the last one or a concrete type. `to_items` takes it as
  `type Output` whatever it is, and the predicates of the steps that the body leaves out stay.
- **A body that calls its steps out of order** fails at the definition with `E0599` on the type
  parameter `__Context__`, and rustc suggests a bound on it.
- **Two different names on a shared step** bound `__Context__` by that step's trait with both
  names, so the definition fails with `E0284`.
- **A last step beside another chain's intermediate step** merges the intermediate output into the
  last one. The longer chain's next step then bounds the last output by its own trait with that
  output as `Output`, as `Built: BuildDatabase<Output = Built>`. The definition compiles, and every
  call fails with an `E0599` on the composite's method.

The reference's [Known issues](../../reference/macros/cgp_builder.md#known-issues) describe them for
users, and its
[Checks at the definition](../../reference/macros/cgp_builder.md#checks-at-the-definition) describe
the success type. `cargo-cgp`'s fixtures pin two of them: diverging chains in the
[extensible-data class](../../errors/data/extensible-data.md), and the body out of order in the
[undeclared-dependency class](../../errors/lowering/undeclared-dependency.md).

## Snapshots

The `builder_functions` target of `cgp-tests` owns the `snapshot_cgp_builder!` snapshots:

- [builder_functions/composite_chain.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/builder_functions/composite_chain.rs):
  `expand_build_config_and_database`, a two-step chain with named outputs and the shared-error
  bounds.
- [builder_functions/composite_branches.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/builder_functions/composite_branches.rs):
  `expand_build_in_either_order`, two chains with a shared first step, hidden middle names, and one
  last name; and `expand_build_either_way`, two chains whose unnamed first step merges into one
  `__Chain0Step0__` that both continue from.
- [builder_functions/composite_finalize.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/builder_functions/composite_finalize.rs):
  `expand_load_app`, an initializer composite under `#[finalize]`, with `__Last__`, the
  `FinalizeBuild` bound, and the closure.

## Tests

The behavioral tests compare each composite with its steps called by hand:

- [composite_chain.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/builder_functions/composite_chain.rs):
  a chain over inputs that every step accepts and that each step rejects, a plain step between
  fallible ones, a composite of composites with `mut self` and a `where` bound on its output, a
  concrete-error composite without `#[use_type]`, a generic composite over a generic step, a
  concrete success type finished under a `where` bound, and a concrete step error converted through
  a `From` bound.
- [composite_branches.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/builder_functions/composite_branches.rs):
  each branch of a two-chain composite, chains of different lengths that meet at one output, the
  same chains under sync and async `#[finalize]`, and each branch of two chains that share an
  unnamed first step.
- [composite_finalize.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/builder_functions/composite_finalize.rs):
  an initializer composite under `#[finalize]`, `return` and `?` in sync and async finalizing
  bodies, and `Self::Target` composites, sync and async, on two contexts.
- [module_step.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/builder_functions/module_step.rs):
  a composite whose `#[use_type]` imports a module type.
- The unit tests of the helpers, in `cgp-macro-tests`' `builder_parsing` target:
  [builder_chains.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/builder_parsing/builder_chains.rs)
  for `BuilderChains::new`, and
  [chain_predicates.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/builder_parsing/chain_predicates.rs)
  for `chain_predicates`, which it checks against a model of the merge rule over every shape of one
  or two chains of one to three steps, for `chain_step_names` on a shared unnamed step, a named step
  beside an unnamed one, two different names, a cascade, steps after different inputs, a step that
  three or four chains share, and a last step beside an intermediate, and for
  `with_output_binding` and the shared-type bounds.

`cgp-tests`' `generated_docs` module and `cgp-no-std-tests`, with and without `alloc`, each hold a
composite, the latter a finalizing one. The rejections are pinned in
[parser_rejections/cgp_builder.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/parser_rejections/cgp_builder.rs),
each with its message: borrowing and typed receivers, each excluded attribute, an `#[implicit]`
argument, a missing or empty `#[use_builder]`, differing last names, mixed named and unnamed last
steps, and an unnamed last step without `#[finalize]`, with a test that runs the macro on the near
miss of each.

## Source

- Entry point: `cgp_builder` in
  [cgp-macro-lib/src/cgp_builder.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-lib/src/cgp_builder.rs).
- Pipeline:
  [cgp-macro-core/src/types/cgp_builder/](https://github.com/contextgeneric/cgp/tree/main/crates/macros/cgp-macro-core/src/types/cgp_builder/).
- Chain parsing:
  [cgp-macro-core/src/types/attributes/builder.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/attributes/builder.rs).
- The return shape:
  [cgp-macro-core/src/types/builder/return_shape.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/builder/return_shape.rs).
- Trait and impl builder:
  [cgp-macro-core/src/types/blanket_trait/builder.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/blanket_trait/builder.rs).
- Snapshot macro: `snapshot_cgp_builder!`, as [snapshot_macros.md](snapshot_macros.md) lists.
