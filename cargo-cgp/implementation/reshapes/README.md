# Diagnostic reshapes

rustc reports a CGP mistake in its own terms. The emitter recognizes the mistake's class, and
rewrites the report to name what the programmer wrote. [The emitter](../emitter/README.md) explains
when a report is transformed and printed, and the [typed resolver](../typed-resolution/overview.md) handles the
wiring failures no stage here claims.

Three rules hold across the reshapes, and a new one should keep them:

- **Recover the mistake from the compiler, not from the error text.** Text may route or pre-filter a
  diagnostic, but a detector confirms it structurally. CGP's traits are matched by `DefId` or by
  their generated shape, so a same-named trait cannot cause a rewrite. A detector that cannot
  confirm declines, and rustc's error stands.
- **Mind when the error arrives.** A query run while the compiler is lowering types, or during name
  resolution, can re-enter the diagnostic context and
  [abort the compiler](../panic-hazards.md#re-entering-the-diagnostic-context-lock-was-already-held).
  So each detector reads only what is safe at its error's phase, and several read only HIR.
- **Keep the wording rustc-free.** A detector fills an owned model, and a `plan_*` function in
  [the rustc-free crate](../architecture.md#the-rustc-free-crates-modules) words it, with a `*_help`
  beside it for most classes. The wording is therefore tested without a compiler. A mistake with a
  code of its own has a struct and functions of its own. An enum such as `WiringConflict` only wraps
  the structs that one stage or detector chooses among.

## The stages

Each stage recognizes one class and returns an `Option<Claim<Reshape>>`. `None` leaves the
diagnostic to the next stage, `Claim::Drop` drops it, and `Claim::Take` reshapes it. The first claim
decides, so the order is part of the behaviour. A detector whose class can restate a mistake
reported elsewhere returns the same type over its model. The stages run in this order, from
`transform_with` in
[`cgp_emitter.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/emitter/cgp_emitter.rs):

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
7. [An unimported abstract type, then an undeclared requirement](undeclared-requirements.md).
8. [A mistake in a rewritten body](body-mistakes.md), then a
   [`?`-operator cascade](../emitter/dropped-suggestions.md#question-mark-cascades), then
   a later report of a provider impl written without its macro.
9. The [typed resolver](../typed-resolution/overview.md), whose resolution drops
   [the follow-on of a rejected derive](rejected-derives.md), then the
   [text rewrite](text-rewrite.md#component-markers).

Three passes run after name resolution rather than as stages, because they need the `TyCtxt` the
`after_expansion` hook provides:
[the wiring entries' name-resolution errors](wiring-names.md),
[a suggestion naming a generated identifier](../emitter/dropped-suggestions.md#generated-identifiers),
and
[the help on a misspelled `#[use_type]` import](undeclared-requirements.md#misspelled-imports).

## Tests

- [`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui):
  each class's document names the directories that hold its fixtures, and the
  [error classes](../../../cgp/errors/README.md) catalog most of them.
- [`tests/error_processing/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-error-processing/tests/error_processing):
  the wording of each class, without a compiler.

## Source

- [`emitter/stage/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-driver/src/emitter/stage):
  the stages, one module each.
- [`emitter/pipeline/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-driver/src/emitter/pipeline):
  the `Reshape` and `apply_reshape`.
- [`claim.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/src/claim.rs):
  `Claim`.
- [`detect/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-driver/src/detect):
  the class detectors, which fill the rustc-free models.
- [`cargo-cgp-error-processing/src/diagnosis/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-error-processing/src/diagnosis):
  the models and their wording.
- [`diagnosis/class_plan.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/src/diagnosis/class_plan.rs):
  each reshape's header, notes, and `help`s in one value, for the stages.
