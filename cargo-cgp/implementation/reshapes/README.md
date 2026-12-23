# Diagnostic reshapes

The emitter recognizes each class of CGP mistake rustc reports in its own terms, and rewrites it to
name what the programmer wrote. [The driver](../driver/program.md) explains the emitter as a program, and the
[typed resolver](../typed-resolution/overview.md) handles the wiring failures no stage here claims.

Three rules hold across the reshapes, and a new one should keep them:

- **Recover the mistake from the compiler, not from the error text.** Text may route or pre-filter a
  diagnostic, but a detector confirms it structurally, and CGP's traits are anchored by `DefId` or
  by their generated shape, so a same-named trait cannot drive a rewrite. A detector that cannot
  confirm declines, and rustc's error stands.
- **Mind when the error arrives.** A query run while the compiler is lowering types, or during name
  resolution, can re-enter the diagnostic context and
  [abort the compiler](../rustc-diagnostic-internals.md#re-entering-the-diagnostic-context-lock-was-already-held).
  So each detector reads only what is safe at its error's phase, and several read only HIR.
- **Keep the wording rustc-free.** A detector fills an owned model, and a `plan_*` and `*_help` pair
  in [error processing](../error-processing.md) words it, so the wording is tested without a compiler.

## The stages

Each stage recognizes one class and returns a verdict: continue, drop the diagnostic, or reshape it.
The first that does not continue decides, so the order is part of the behaviour. The stages run in
this order, from `transform_with` in
[`cgp_emitter.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/emitter/cgp_emitter.rs):

1. A misused `#[cgp_impl]`, then a provider header's component key without its parameters, then a provider trait named in `#[uses]`: [a wrong component half](../driver/diagnostic-reshapes.md#reshaping-a-wrong-component-half) and [an unresolved wiring name](../driver/diagnostic-reshapes.md#reshaping-an-unresolved-wiring-name).
2. An overflow that follows from an unresolved wiring name, then a consumer trait used as a wiring key: [an unresolved wiring name](../driver/diagnostic-reshapes.md#reshaping-an-unresolved-wiring-name).
3. [A duplicate-key conflict](wiring-conflicts.md#reshaping-a-duplicate-key-conflict), then [an orphan-rule namespace registration](wiring-conflicts.md#reshaping-an-orphan-rule-namespace-registration), then [an impl beside a `#[cgp_auto_dispatch]` blanket impl](../driver/diagnostic-reshapes.md#reshaping-an-impl-beside-a-cgp_auto_dispatch-blanket-impl).
4. The structural mistakes, in [a check table](check-tables.md) and in [a wiring entry](../driver/diagnostic-reshapes.md#reshaping-a-structural-mistake).
5. An undeclared trait, then a composite step called out of order, then an unimported inner provider: [an undeclared dependency](../driver/diagnostic-reshapes.md#reshaping-an-undeclared-dependency). Then [a getter's owned return](../driver/diagnostic-reshapes.md#reshaping-a-getters-owned-return).
6. [A provider impl written without its macro](../driver/diagnostic-reshapes.md#reshaping-a-provider-impl-written-without-its-macro).
7. An unimported abstract type, then an undeclared requirement: [an undeclared dependency](../driver/diagnostic-reshapes.md#reshaping-an-undeclared-dependency).
8. [A mistake in a rewritten body](../driver/diagnostic-reshapes.md#reshaping-a-mistake-in-a-rewritten-body), then a
   [`?`-operator cascade](../driver/diagnostic-reshapes.md#dropping-a-question-mark-cascade), then a later report of a provider impl
   written without its macro.
9. The [typed resolver](../typed-resolution/overview.md), whose resolution drops [the follow-on of a rejected derive](../driver/diagnostic-reshapes.md#dropping-the-follow-on-of-a-rejected-derive), then the [text rewrite](../driver/diagnostic-reshapes.md#naming-the-traits-behind-a-component-marker).

Three passes run after name resolution rather than as stages, because they need the `TyCtxt` the
`after_expansion` hook provides:
[the wiring entries' name-resolution errors](../driver/diagnostic-reshapes.md#reshaping-an-unresolved-wiring-name),
[a suggestion naming a generated identifier](../driver/diagnostic-reshapes.md#dropping-a-suggestion-that-names-a-generated-identifier),
and
[the help on a misspelled `#[use_type]` import](../driver/diagnostic-reshapes.md#replacing-the-help-on-a-misspelled-use_type-import).

## Tests

- [`tests/ui/wiring/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/wiring) and
  [`tests/ui/lowering/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/lowering):
  each class the stages recognize, cataloged by the [error classes](../../../cgp/errors/README.md).

## Source

- [`emitter/stage/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-driver/src/emitter/stage):
  the stages, one module each.
- [`emitter/pipeline/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-driver/src/emitter/pipeline):
  the `Verdict`, the `Reshape`, and `apply_reshape`.
- [`detect/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-driver/src/detect):
  the class detectors, which fill the rustc-free models.
- [`cargo-cgp-error-processing/src/diagnosis/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-error-processing/src/diagnosis):
  the models and their wording.
