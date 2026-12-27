# The end of the analysis

**The emitter transforms the diagnostics of rustc's analysis once the analysis ends, outside the
diagnostic lock.** rustc emits each diagnostic while it holds its `DiagCtxt`'s lock. A transform
forces queries, so a query that emits would re-enter that lock
([the hazard](../panic-hazards.md#re-entering-the-diagnostic-context-lock-was-already-held)).
The crate is type-checked during the analysis, and nearly every diagnostic the tool rewrites arrives
then.

## The two hooks

rustc's `full_analysis` runs the analysis in two parts: the `required_analysis` query, which
type-checks the crate, and then, for a crate whose type checking reported at most lint errors, the
lint, dead-code, and privacy passes. The `config` hook therefore replaces the query's provider with
a wrapper, through `Config::override_queries`. The session's emitter, a `DeferringEmitter`, queues
every diagnostic that arrives from the moment the wrapper runs the original provider until the queue
is transformed.

**The wrapper transforms the queue of a failing crate, and the `after_analysis` callback the queue
of a crate that type-checks.** When the required analysis reported an error other than a lint's,
`full_analysis` raises a `FatalErrorMarker` right after the query. The `after_analysis` callback
never sees a failing crate, so the wrapper transforms its queue. When the query raises a fatal error
or reports such an error, the wrapper does so in the [canonical order](order.md), with the compiler
still usable. It then resumes the fatal error, or returns for `full_analysis` to raise one. A crate
that type-checks keeps queueing through the passes after the query, and the `after_analysis`
callback transforms the queue once they return. Any other unwind out of the query is a crash, which
the panic hook has already handled. The wrapper resumes that unwind at once. Clippy's late passes
meet the same limit, so they run only on code that type-checks.

## Batches

**The processing runs in batches.** A query a transform forces may emit. That diagnostic finds the
emitter locked, is queued, and is transformed in the next batch. After eight batches (`MAX_ROUNDS`)
the rest is buffered untransformed, so a transform whose queries keep emitting cannot loop. An
unwind out of a transform, such as a fatal error from a query it forced, stops the transforms. That
diagnostic and everything after it are buffered as rustc built them, and the unwind resumes once the
queue is buffered. A fatal error from a query forced outside the transforms, by the check-entry
lookup or the first batch's read, is kept and stops them the same way, before the next diagnostic.

## A warning that the tool causes

**The emitter leaves out one lint that a transform's own question gives rise to.** The walk asks the
solver about the steps of a long lookup, and such a question can go past the recursion limit where
the program does not. rustc then emits `recursion_depth_exceeding_limit` as if the program had
asked. `is_from_own_question` knows it by the thread: the processing of the queue marks its own
(`TransformingHere`), and the lint is dropped only when it arrives there. The locked emitter is no
sign, since another thread can meet it too. Neither is the name, since rustc gives the lint for some
programs itself. It does so while it checks the crate, before the queue is transformed, so that
one stays (`tests/ui/wiring/wiring-cycle/long_lookup_beside_deep_requirement.rs`). Turning the lint
off for the questions would also turn off the solver's second try, which goes with it, and the walk
would get other answers than rustc.

## Outside the analysis

**Outside the analysis, diagnostics stream.** Name resolution's errors, which the `after_expansion`
passes reshape, and anything after the analysis are transformed as they arrive, under rustc's lock,
so the lock hazards still bind them. A diagnostic left in the queue still prints: the panic hook and
the emitter's `Drop` buffer the queue untransformed before they flush. The `Drop` also buffers it
when a fatal error in the passes after the query stops the crate before `after_analysis`.

**The streaming path keeps the lock hazards, in a form that hangs.** When rustc runs thread-safe,
its diagnostic lock blocks on re-entry instead of panicking. A
[re-entry](../panic-hazards.md#re-entering-the-diagnostic-context-lock-was-already-held)
from a diagnostic transformed as it arrives, outside the analysis, would therefore hang the
compilation, where one thread would end it with a contained panic. The resolver's rules against
forcing a query that emits apply to that path too, and the suite's timeout check fails a fixture
that hangs.

## Tests

- [`cargo-cgp-emitter/tests/emitter/deferred.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/emitter/cargo-cgp-emitter/tests/emitter/deferred.rs):
  the processing of the queue: the order taken, the next batch, the cap, an unwind out of a
  transform, a fatal error kept outside the transforms, which stops them, and the check-entry lookup
  and the first batch's read, whose panic is contained and whose fatal error is kept until the queue
  is buffered.
- [`cargo-cgp-emitter/tests/emitter/own_questions.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/emitter/cargo-cgp-emitter/tests/emitter/own_questions.rs):
  the lint that is left out, on a marked thread alone, and the mark after a panic.
- [`cargo-cgp-emitter/tests/emitter/transform.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/emitter/cargo-cgp-emitter/tests/emitter/transform.rs):
  a diagnostic still queued when the session's emitter is dropped, which is emitted as it stands.

## Source

- [`cargo-cgp-emitter/src/deferred.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/emitter/cargo-cgp-emitter/src/deferred.rs):
  the queue and its batches.
- [`cargo-cgp-emitter/src/own_questions.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/emitter/cargo-cgp-emitter/src/own_questions.rs):
  the mark of the thread, and the lint that is left out.
- [`cargo-cgp-emitter/src/deferring_emitter.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/emitter/cargo-cgp-emitter/src/deferring_emitter.rs):
  the session's emitter, which queues or transforms each diagnostic, and buffers what is still
  queued when it is dropped.
- [`callbacks.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/callbacks.rs):
  the wrapped query and the `after_analysis` hook.
