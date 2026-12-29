# The emitter

This directory documents how the emitter handles a diagnostic apart from recognizing its class,
which [Diagnostic reshapes](../reshapes/README.md) covers.

**The emitter wraps the one the compiler would have built.** `install` rebuilds the compiler's
`default_emitter` for the active format, since `DiagCtxt::set_emitter` replaces the session's
emitter with no way to recover it. Only `emit_diagnostic` differs. It edits the `DiagInner` in
place, so the change reaches a JSON diagnostic's `children` and regenerated `rendered` field and a
human diagnostic's text alike.

**Each output format has a context of its own.** `JsonCgpEmitter` and `HumanCgpEmitter` are CGP
contexts that fix the abstract type `InnerEmitter` to the compiler's emitter for JSON and for
human-readable output. Both take every other provider, the list of the stages included, from the
namespace `CgpEmitterWiring`, which each joins. Rust rejects an entry of a context for a component
that the namespace binds, so a provider that must differ between the formats leaves the namespace.
Cargo always asks for JSON, so only a direct run of the driver uses the other context.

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
