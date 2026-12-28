# Diagnostic reshapes

rustc reports a CGP mistake in its own terms. The emitter recognizes the mistake's class, and
rewrites the report to name what the programmer wrote. [The emitter](../emitter/README.md) explains
when a report is transformed and printed, and the [typed resolver](../typed-resolution/overview.md) handles the
wiring failures no stage here claims.

Four rules hold across the reshapes, and a new one should keep them:

- **Recover the mistake from the compiler, not from the error text.** Text may route or pre-filter a
  diagnostic, but a decision confirms it structurally. CGP's traits are matched by `DefId` or by
  their generated shape, so a same-named trait cannot cause a rewrite. A decision that cannot
  confirm the mistake declines, and rustc's error stands.
- **Mind when the error arrives.** A query run while the compiler is lowering types, or during name
  resolution, can re-enter the diagnostic context and [abort the
  compiler](../panic-hazards.md#re-entering-the-diagnostic-context-lock-was-already-held). So each
  decision asks only what is safe to read at its error's phase, and several are answered from HIR
  alone.
- **Keep the wording rustc-free.** A decision fills an owned model, and providers in the crate of
  the class's [domain](../architecture.md#the-domain-crates) word it. The wording is therefore
  tested without a compiler. A mistake with a code of its own has a struct and providers of its own.
- **Add no reshape for a local mistake.** Many of the present ones word a mistake inside one
  definition. They stay, and
  [a new one is for a semantic error](../../README.md#what-the-tool-is-for).

Two providers word a class, and each holds its texts:

- **A planner,** such as `PlanRedirectCollision`, provides `CanPlanClass`. It gives the header and
  the notes as one `ClassPlan`, and says which of rustc's spans stay.
- **A helper,** such as `HelpRedirectCollision`, provides `CanHelpClass`. It gives the `help`s that
  name the fix, and an empty list where the tool can state none. A class that never has a fix takes
  `NoClassHelp`.

**A new `help` changes the `help`s alone.** A `ClassPlan` has no place for one, so a header and a
note cannot depend on it. A context that wires no helper still plans every class, which a check in
`cargo-cgp-wording-wiring` holds.

**A provider registers itself for its class.** The planner has
`#[default_impl(RedirectCollision in DefaultImpls1<ClassPlannerComponent>)]`, and the helper the
same for `ClassHelperComponent`. `SharedWordings` takes in every registration with one loop for each
question, so a new class needs no line there. Two kinds of class keep one: those that never have a
fix, for `NoClassHelp`, and an enum such as `WiringConflict`. The enum only wraps the structs that
one stage or decision chooses among, and the table sends it to the providers of its variant's
struct.

Without a registration, the `check_components!` of the emitter's contexts fails, because it checks
the list of stages and each stage needs both providers of its class. The error names the class and
the question, as in `GetterReturnsNonCopy: DefaultImpls1<ClassPlannerComponent, SharedWordings>`. A
check in `cargo-cgp-wording-wiring` lists every class and finds the same.

## The stages

Each stage recognizes one class, or drops the consequences of one, and returns an
`Option<Claim<Reshape>>`. `None` leaves the diagnostic to the next stage, `Claim::Drop` drops it,
and `Claim::Take` reshapes it. The first claim decides, so the order is part of the behaviour. A
decision whose class can restate a mistake reported elsewhere returns the same type over its model.

**A stage is a CGP provider.** It implements the `Stage` component, and the emitter's wiring in
[`cargo-cgp-emitter-context/src/wiring.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/emitter/cargo-cgp-emitter-context/src/wiring.rs)
gives `FirstTake` a type-level list of them in the order they run. These rules hold for a stage:

- **It has no state.** What it remembers between diagnostics is a field of the context's memory,
  behind an accessor trait, so two stages can share it. The drop of a macro-less provider's
  consequences reads what the report of such a provider records.
- **It may collect first.** `collect_stage` runs over the analysis's queue before any of it is
  transformed, for every stage in the list's order. A stage uses it when a consequence can arrive
  before its cause.
- **It gates before it queries.** The code, and the message where the code alone admits too much,
  admit the diagnostic before the stage asks the compiler anything, by the rule above on when an
  error arrives. A stage whose decision runs over [facts](../architecture.md#the-compilers-context)
  builds their context only then.
- **It edits the buffer through `CanEditBuffer`,** which locks the output for one edit. A stage runs
  its queries before the edit, never inside it.
- **It returns its edits as data.** A `Reshape` holds the class's plan, its `help`s, and which spans
  stay. A stage asks its context for the reshape of the class it found, through `reshape_class`. No
  stage gives an editor fix. Only the pass over [unresolved wiring names](wiring-names.md) adds one,
  as a `Suggestion`, and it leaves out the `help`s there, since the fix carries what they name.

The first stage only records the span of a variant that a derive rejected, for
[the resolver's drop](rejected-derives.md). The others run in this order:

1. A misused `#[cgp_impl]`, then a provider header's component key without its parameters, then a
   provider trait named in `#[uses]`:
   [a wrong component half](trait-misuse.md#a-wrong-component-half) and
   [an unresolved wiring name](wiring-names.md).
2. An overflow that follows from an unresolved wiring name, then a consumer trait used as a wiring
   key: [an unresolved wiring name](wiring-names.md).
3. [A duplicate-key conflict](wiring-conflicts.md#duplicate-keys), then
   [an orphan-rule namespace registration](wiring-conflicts.md#orphan-registrations),
   then [an impl beside a `#[cgp_auto_dispatch]` blanket impl](dispatch-overlaps.md).
4. The structural mistakes, in [a check table](check-tables.md) and in
   [a wiring entry](entry-generics.md).
5. [An undeclared trait](undeclared-traits.md), then
   [a composite step called out of order](builder-mistakes.md), then
   [an unimported inner provider](undeclared-traits.md). Then [a getter's owned return](getters.md).
6. [A provider impl written without its macro](trait-misuse.md#provider-impls-without-the-macro).
7. [An unimported abstract type, then an undeclared requirement, then a type that only the
   requirement makes well-formed](undeclared-requirements.md).
8. [A mistake in a rewritten body](body-mistakes.md), then [a module type that is not open, then one
   without its context](module-types.md), then a
   [`?`-operator cascade](../emitter/dropped-suggestions.md#question-mark-cascades).

**Only some places in the list matter.** These stages have to come before another one, since both
claim one diagnostic. The list has a comment on each:

- **A misused `#[cgp_impl]` comes before the reports on what stands in the impl.** An error in an
  impl whose header names the wrong trait follows from the header. The stages of a generic
  `#[default_impl]`, of a wrapped foreign error, and of a module type that is not open would report
  it on its own.
- **A header that derives another struct comes before a missing macro.** Both leave a provider
  without its marker impl. The second stage passes over the headers that `#[cgp_impl]` writes, so
  the two meet on a header under [`#[cgp_provider]`](wiring-names.md).
- **An undeclared trait comes before an unimported inner provider.** One macro of the program can
  write a call on the context and one on an inner provider at one place. Only the first stage reads
  which type the error is on.

The first stage claims nothing and has to see every diagnostic, so it stays first. No other two
stages are known to claim one diagnostic. A new stage can therefore go anywhere after the first,
unless it takes an error that a present one takes too. It then needs a comment in the list and a
test in
[`stage_order.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/emitter/cargo-cgp-emitter-context/tests/emitter_context/stage_order.rs).

A diagnostic that no stage claims goes to the [typed resolver](../typed-resolution/overview.md). A
resolution that only restates [a rejected derive](rejected-derives.md) is dropped. When the resolver
declines, a check that only restates
[a provider impl without its macro](trait-misuse.md#provider-impls-without-the-macro) is dropped,
and otherwise the [text rewrite](text-rewrite.md#component-markers) runs.

Four passes run after name resolution rather than as stages, because they need the `TyCtxt` the
`after_expansion` hook provides:
[the wiring entries' name-resolution errors](wiring-names.md),
[a provider header whose key lacks its lifetimes](wiring-names.md),
[a suggestion naming a generated identifier](../emitter/dropped-suggestions.md#generated-identifiers),
and
[the help on a misspelled `#[use_type]` import](undeclared-requirements.md#misspelled-imports).
`run_after_expansion` builds one [`RustcCx`](../architecture.md#the-compilers-context) and runs all
of them.

## Tests

- [`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui): each class's
  document names the directories that hold its fixtures, and the
  [error classes](../../../cgp/errors/README.md) catalog most of them.
- [`cargo-cgp-stage/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-stage/tests):
  `FirstTake` over lists of stages of the test's own.
- [`crates/domain/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain): the
  wording of each class, in the tests of its domain's crate, without a compiler. So are the stages
  with their decisions.
- [`crates/rustc/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc):
  what the compiler answers to the decisions of each class, in the tests of the crate that reads for
  its domain.
- [`cargo-cgp-wording-wiring/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-wording-wiring/tests):
  that every class has a plan without its `help`s, and a provider of `help`s (`classes.rs`).
- [`cargo-cgp-emitter-context/tests/emitter_context/stage_order.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/emitter/cargo-cgp-emitter-context/tests/emitter_context/stage_order.rs):
  each pair of stages that claim one diagnostic, run alone and then in the whole list.

## Source

- [`cargo-cgp-emitter`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/emitter/cargo-cgp-emitter):
  `question_mark.rs`, the stage of a `?`-operator cascade, and `read_diag_inner.rs`, which reads
  rustc's diagnostic for a stage. The other stages are in the crate of each class's domain.
- [`cargo-cgp-rustc-resolver`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/emitter/cargo-cgp-rustc-resolver):
  the resolver's step, and the drop of a failure that restates a rejected derive's error.
- [`cargo-cgp-stage`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-stage):
  the `Stage` component with the impls that let `FirstTake` run a list of stages, the components a
  stage reads a diagnostic, edits the buffer, and builds its fact context through, and the
  `Reshape`.
- [`cargo-cgp-rustc-diag`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-diag):
  `apply_reshape`, which writes a reshape into rustc's diagnostic.
- [`cargo-cgp-emitter-context/src/wiring.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/emitter/cargo-cgp-emitter-context/src/wiring.rs):
  the list of the stages.
- [`cargo-cgp-claim`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-claim):
  `Claim` and `FirstTake`.
- [`crates/rustc/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc):
  the readers that answer the facts of the stages' decisions, in a crate for each class's domain.
- [`crates/domain/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain):
  the models and their wording, in the crate of each class's domain, and the stages with their
  decisions.
- [`cargo-cgp-plan`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-plan):
  `ClassPlan`, and the `CanPlanClass` and `CanHelpClass` components.
- [`cargo-cgp-wording-wiring`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-wording-wiring):
  the planner and the helper that each class is wired to.
