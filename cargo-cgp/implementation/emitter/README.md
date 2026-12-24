# The emitter

This directory documents how the driver's emitter handles a diagnostic apart from recognizing its
class, which [Diagnostic reshapes](../reshapes/README.md) covers.

**The emitter wraps the one the compiler would have built.** `install` rebuilds the compiler's
`default_emitter` for the active format, since `DiagCtxt::set_emitter` replaces the session's
emitter with no way to recover it. Only `emit_diagnostic` differs. It edits the `DiagInner` in
place, so the change reaches a JSON diagnostic's `children` and regenerated `rendered` field and a
human diagnostic's text alike.

**Each output format has a context of its own.** `JsonCgpEmitter` and `HumanCgpEmitter` are CGP
contexts that fix the abstract type `InnerEmitter` to the compiler's emitter for JSON and for
human-readable output. Both take every other provider, the list of the stages included, from one
table, `SharedEmitterComponents`. Cargo always asks for JSON, so only a direct run of the driver
uses the other context.

**`EmitterCore` holds the state that every diagnostic shares:** the buffer, the de-duplication
ledger, the spans of the failures recognized so far, and the facts about the crate. Its methods
record, de-duplicate, and buffer a finished diagnostic without the compiler or the inner emitter, so
a test runs them on a core of its own. The post-processing before them belongs to the context, which
wires the component that asks the compiler about the crate. The memory of the stages and of the
resolver sits beside the core, in an `EmitterMemory`. Each context dereferences to it, so a stage
reads its fields as the context's own.

**The transform and the flush are generic over the context,** as the traits `CanTransform` and
`CanFlush`. Any context that holds the core has them once it wires the stages, what the emitter asks
the compiler, the context of [the post-processing](../post-processing.md), and how a cause is worded
and merged. A test therefore runs both on a context with one stage and an emitter that records. Rust
allows no `Drop` for every context, so each context writes the one that calls the flush, and a
context without it would lose its diagnostics. `DeferringEmitter`, which the session holds, wraps
any such context and registers it for the panic hook and for the queue.

The rest of its work has a document for each subject:

- [The end of the analysis](deferral.md): when the queue of the analysis's diagnostics is
  transformed.
- [The canonical order](order.md): the one order in which diagnostics are decided and printed.
- [De-duplicating and coalescing](merging.md): how one mistake at many sites becomes one block.
- [Contained panics](containment.md): how a panic keeps the diagnostics it interrupts.
- [Dropped suggestions](dropped-suggestions.md): the `?` cascade, the suggestions that name a
  generated identifier or splice after an attribute, and the `--explain` footer.

## Tests

- [`tests/driver/pipeline.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/tests/driver/pipeline.rs):
  what `apply_reshape` writes under each span policy.
- [`tests/driver/placement.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/tests/driver/placement.rs):
  how a finished diagnostic is held until the flush.
- [`tests/driver/emitter_core.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/tests/driver/emitter_core.rs):
  which spans the core records for the `?` cascade, and which headline for a declined failure.
- [`tests/driver/transform.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/tests/driver/transform.rs):
  the transform and the flush on a context of the test's own: the spans of a reshaped error, a panic
  in a stage, a diagnostic still queued at the end of the session, and the calls that the session's
  emitter only forwards.
- [`tests/driver/run.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/tests/driver/run.rs):
  a direct run of the driver, which prints an edited error in each output format.
- [`tests/driver/postprocess.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/tests/driver/postprocess.rs):
  the edits of a diagnostic's messages and span labels over the driver's list of passes.

## Source

- [`src/emitter/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-driver/src/emitter):
  `deferring_emitter.rs` for the emitter that the session holds, `transform.rs` and
  `flush_diagnostics.rs` for the orchestration, `emitter_core.rs` for the shared state,
  `edit_buffer.rs` for a stage's edits of the buffer, `deferred.rs` for the queue of the analysis's
  diagnostics, `order.rs` for the canonical order, `stage/` for the stages, `pipeline/` for what
  reads and writes rustc's diagnostic for them, `flush/` for the rendering, `containment.rs`,
  `fallback.rs`, `output.rs`, and `registry.rs` for panics, `repeats.rs` for repeated errors,
  `buffer.rs` for the diagnostics held until the flush, `placement.rs` for how each is held, and
  `edit/` for the `DiagInner` edits, with the rustc phrasings they key on in the rustc-free
  [`cargo-cgp-signals`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-signals)
  and in the crate of each class's domain, under
  [`crates/domain/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain).
- [`src/emitter_context/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-driver/src/emitter_context):
  `json_emitter.rs` and `human_emitter.rs` for the contexts, `memory.rs` for what both remember,
  `wiring.rs` for the table they share, with the order of the stages, `install.rs` for their
  installation, and the providers that ask the compiler for them.
