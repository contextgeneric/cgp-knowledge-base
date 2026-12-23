# Architecture

`cargo-cgp` is four shipped crates and a test harness, split so that only one crate links the
compiler and the logic that needs no compiler can be tested on any toolchain. This document is the
map: the crates, the flow of a diagnostic through the driver, and the module layers inside it. Each
subsystem's own document holds the detail.

## The crates

The crates form a small tree, with the compiler's internal libraries linked only at one node. These
are the crates and what each one holds:

- **`cargo-cgp`:** the front-end, the cargo subcommand a user runs. It provisions the driver,
  launches cargo with the driver wired in, and forwards cargo's output. It depends on no other crate
  here, so `cargo install` builds it on stable Rust
  ([Executable structure](executable-structure.md), [Distribution](distribution/README.md)).
- **`cargo-cgp-driver`:** the `rustc` replacement cargo calls for each workspace crate. It runs the
  real compiler in-process through `rustc_driver`, and it is the one crate that needs the pinned
  nightly ([The driver](driver/program.md)).
- **`cargo-cgp-error-processing`:** the rustc-free half of the diagnostics: the root-cause model and
  its wording, the dependency tree, the text transforms, and the spelling rules
  ([its modules](#the-rustc-free-crates-modules),
  [Dependency-graph rendering](dependency-graph-rendering.md)).
- **`cargo-cgp-expand`:** the rustc-free half of `cargo cgp expand`, which resugars the source the
  compiler printed ([The expand command](expand-command.md)). It calls the error-processing crate's
  spelling rules, so a name is spelled the same in an expansion and in a diagnostic.
- **`cargo-cgp-ui-tests`:** the snapshot harness, which is not shipped
  ([The UI harness](testing/harness.md)).

The line between the driver and the rustc-free crates follows one rule: compiler state is read into
an owned, `String`-only model at the edge, and the wording, the plan, and the tree built from that
model live outside the compiler's linkage. The wording of an error therefore gets unit tests that need
no compiler, while whole-program fixtures pin the code that reads the compiler. A decision can cross
the line the same way when its inputs reduce to plain answers: the driver answers them through a
trait, and the decision lives in the rustc-free crate, as the shape of a `DelegateComponent` leaf
does ([Provider problems](causes/providers.md#leaves)).

## The flow of a diagnostic

Every transformation runs inside the driver, in three steps, because only the driver can reach the
live `TyCtxt`. A front-end that saw only cargo's serialized output could not name the traits behind
a component marker or re-run a check obligation, so the front-end plays no part beyond launching
cargo and letting its output stream through.

**Configure** adds two flags to each workspace crate's check, each changing how the compiler
produces diagnostics rather than rewriting what it built. `-Znext-solver=globally` reaches the
missing leaf bound the default solver may stop short of
([choosing the trait solver](driver/flags.md#choosing-the-trait-solver)), and `--verbose` stops rustc
compressing the deep `Symbol` and `Cons` types a CGP error carries
([un-eliding the diagnostic](driver/flags.md#un-eliding-the-diagnostic),
[rustc diagnostic internals](rustc-diagnostic-internals.md)). A flag the invocation already sets wins.
The driver sets no thread count, so rustc runs its front end on its default threads, or on the
count the invocation sets
([running the front end on threads](driver/flags.md#running-the-front-end-on-threads)). Expand
mode adds neither flag, because it stops before analysis.

**Transform** runs in
[`emitter/transform.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/emitter/transform.rs),
over the emitter's context for the active output format, which receives each diagnostic before any
inner emitter sees it. A diagnostic that arrives during rustc's analysis, where the crate is
type-checked, is queued and transformed once the analysis ends, with no compiler lock held. One that
arrives before or after the analysis, such as name resolution's, is transformed as it arrives
([transforming at the end of the analysis](emitter/deferral.md)). It tries a type-level list of
stages, each a CGP provider that recognizes one class of mistake or its consequence. A stage claims
the diagnostic, to drop it or to reshape it, or leaves it to the next one ([Diagnostic
reshapes](reshapes/README.md)). A diagnostic no stage claims goes to the [typed
resolver](typed-resolution/README.md), which replaces a wiring failure with its root-cause tree.
When the resolver declines, a text rewrite names the traits behind any wiring notes it recognizes.
Either way the [post-processing chain](post-processing.md) then runs, so in a crate that loads CGP a
diagnostic the tool did not rewrite still shows the constructs the chain recognizes in [their
surface spelling](resugaring.md). A rewritten diagnostic that repeats one already reported is
dropped here, which is why one wiring mistake surfacing at many sites shows once, at its
`check_components!` entry when it has one ([one order](emitter/order.md)).

The name-resolution errors of a wiring entry are the exception to reshaping them as they arrive.
They arrive before the compiler can read the entries they sit in, so the emitter buffers them as
rustc wrote them, and the driver's `after_expansion` callback rewrites them in the buffer once
resolution is over.

**Render** happens at the end of the compilation, because deciding a block's final form needs every
diagnostic. The emitter buffers each result, and its `Drop` flushes the buffer: it puts the buffer
in one canonical order, by each diagnostic's primary span, so the output does not depend on the
order rustc produced it in ([one order](emitter/order.md)),
coalesces failures that share a root cause, renders each `root cause:` note against what earlier
blocks drew, and rebuilds the "detailed explanations" footer. The result goes to the inner emitter,
the one the compiler's `default_emitter` would build for the active error format, so JSON and human
output both come from the compiler's own renderers. A fixture's `.cgp.stderr` and its plain
`.rust.stderr` share a renderer for that reason, and their difference is purely the tool's work.

A panic in the transform or the flush falls back to the diagnostics rustc built, so a panic in the
tool does not lose an error
([containing the driver's own panics](emitter/containment.md)).

## The driver's modules

The driver's modules import in one direction, which keeps each part readable and testable without
the parts above it. These are the top-level modules:

- **`args`, `callbacks`, `run`, `help`, `version`, `config`:** the program: its arguments, the
  compiler callbacks, and the names it compares against.
- **`emitter`:** the stages, the transform, the buffer, the flush, and the containment, generic over
  the context that holds the emitter's state.
- **`emitter_context`:** the contexts, `JsonCgpEmitter` and `HumanCgpEmitter`, one for each output
  format, with the memory and the wiring that they share. The wiring lists the stages in order. The
  module also holds their installation on the compiler session, the providers of what the emitter
  asks the compiler, and `NamePassCx`, the context of
  [the pass over name resolution's errors](reshapes/wiring-names.md).
- **`detect`:** the class detectors the stages call. Each confirms one mistake from compiler state
  and fills a rustc-free model, without the resolver's walk.
- **`resolve`:** the typed resolver, and the `query` layer the detectors share with it.
- **`component_map`:** the name map behind the text rewrite.
- **`expand`:** expand mode.

The emitter asks what it needs to know of the crate, of a check entry, and of a diagnostic's root
causes through CGP components of its own: `CanReadCrateFacts`, `CanPreferCheckEntry`, and
`CanResolveDiagnostic`. A test can therefore answer them without a compiler. Only the stages, the
resolver's step, and the passes after expansion call `detect` and `resolve` by name.

Inside `resolve`, a module imports only modules earlier in this order:

1. `query`, `cache`, and `ctx`: the compiler readers and solver helpers, the cache, and
   `ResolveCtx`.
2. `data`: the extensible-data traits and the partial-value reader.
3. `label`: the structured node for each obligation.
4. `classify`: each leaf's decision and its fix facts.
5. `walk`: the descent to the leaves.
6. `call_site`: the anchors that re-read a failing call.
7. `anchor`: the span-matching anchors.
8. `overflow`: the `E0275` analysis.
9. `anchors`: the ordered list of anchors `resolve` tries.

The detectors import the `query` layer and one another, never the rest of the resolver, so a
detector cannot depend on the walk. A detector that builds a fix also imports the emitter's
`Suggestion`, the type of a structured suggestion. No test in the repository enforces these orders,
so a reviewer must check a new import against them.

## The rustc-free crate's modules

[`cargo-cgp-error-processing`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-error-processing)
is a crate of its own so that its logic can be tested without the compiler. It links no compiler
internals, so it builds and its tests run on any toolchain. A unit test runs a transform over a
hand-built input, without cargo or a `cargo-cgp` process. The driver calls the crate from its
emitter, and the crate depends on neither executable. Move logic here when a plain-data boundary
allows it.

These are its modules:

| Module | Holds | Documented in |
| --- | --- | --- |
| [`postprocess`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-error-processing/src/postprocess) | The final text pass over each message | [Post-processing](post-processing.md) |
| [`shape`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-error-processing/src/shape) | `Struct!` and `Enum!` spellings, shared by the text and typed resugaring so they cannot disagree | [Resugaring](resugaring.md#struct-and-enum) |
| [`rewrite`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-error-processing/src/rewrite) | The wiring-message rename and `ComponentNameMap` | [The text rewrite](reshapes/text-rewrite.md#component-markers) |
| [`diagnosis`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-error-processing/src/diagnosis) | The `Resolved` model, its wording, the shape decision of a `DelegateComponent` leaf, and the plan and models of each reshape | [The transformed diagnostic](typed-resolution/output.md), [Root causes](causes/README.md), [Diagnostic reshapes](reshapes/README.md) |
| [`tree`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/src/tree.rs) | The `cargo tree`-style renderer the graph expands into | [Dependency-graph rendering](dependency-graph-rendering.md) |
| [`dedup`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/src/dedup.rs) | The `DedupLedger` | [De-duplicating and coalescing](emitter/merging.md) |
| [`byte_range`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/src/byte_range.rs) | The anchors' span decisions over plain ranges | [The anchors](typed-resolution/anchors.md) |
| [`order`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/src/order.rs) | The canonical order the emitter decides and prints diagnostics in | [The canonical order](emitter/order.md) |
| [`claim`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/src/claim.rs) | `Claim`, what a stage or a detector makes of an input that is its own | [Diagnostic reshapes](reshapes/README.md#the-stages) |
| [`signals`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/src/signals.rs) | The stable rustc phrasings the emitter keys on, reads names out of, or writes back | Below this table |
| [`candidates`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/src/candidates.rs) | The implementor list cut back to rustc's length | [The injected flags](driver/flags.md#un-eliding-the-diagnostic) |
| [`syntax`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-error-processing/src/syntax) | Telling a string literal from code, and spelling a name | [Resugaring](resugaring.md) |
| [`naming`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/src/naming.rs) | The reserved names CGP macros invent, and a generated lifetime written as `'_` | [Dropped suggestions](emitter/dropped-suggestions.md#generated-identifiers) |
| [`code`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/src/code.rs) | The `CGP-E` constants | [error-code.md](../error-code.md) |

**The dependence on rustc's phrasing sits in `signals`.** Each phrasing that the emitter matches,
reads a name out of, or writes back, such as the rebuilt footer lines, is one pure function. When a
nightly rewords a message, the fix and its test are in one place.

## The resolve context

`ResolveCtx` carries the compiler handle and a borrow of the [dependency
cache](cached-dependency-resolution.md) through the anchors and the walk as one value, and its
lifetimes explain its shape. The emitter's context is built at session setup, before any `TyCtxt`
exists, so it cannot name `'tcx`. During emission the compiler handle is reachable only through
`rustc_middle::ty::tls::with_opt`, for a lifetime bounded by that closure, so the borrow checker
forbids storing it. The state therefore splits in two:

- **`ResolveCache`:** owned, free of compiler lifetimes, and kept on the emitter for the whole
  compilation.
- **`ResolveCtx`:** a `Copy` value holding the `TyCtxt` and a borrow of the cache, built per diagnostic
  inside the closure.

Reusing the cache across closures is sound because one crate's compilation has one `GlobalCtxt`, so
every entry yields a handle to the same compiler state, and the cache's keys are compiler-free and
its values owned.

`ResolveCtx` is also the context on which the resolver
[merges causes](dependency-graph-rendering.md#one-cause-per-distinct-leaf). It wires the leaf type
and what the resolver asks about a cause: the reconciling of two routes, whether the cause is a type
without the required impl, and the omission of a builder step from its `help`.

A step that never reads the cache, such as a detector, takes the `TyCtxt` alone.

## Comparison with Clippy

Clippy is also a diagnostic tool built on this integration, but it adds diagnostics where
`cargo-cgp` rewrites the ones rustc built. Both work inside the compilation and let cargo carry the
output out unchanged, so neither processes output in its front-end. Clippy registers lint passes and
keeps the compiler's default emitter, while `cargo-cgp` wraps that emitter in one that edits each
diagnostic first. The
[driver's comparison](driver/program.md#comparison-with-clippy) gives the detail.

## Tests

The UI snapshot suite covers this document's own concern: every fixture's `.cgp.stderr` holds the
output the whole tool, front-end and driver printed. Each subsystem's document lists its own tests.

- [`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui): the fixtures,
  compiled through the tool and compared with their snapshots
  ([The UI harness](testing/harness.md)).

## Source

The crates are listed above, and these are the entry points into the flow:

- [`crates/cargo-cgp/src/launch/command.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp/src/launch/command.rs):
  the wrapped cargo command.
- [`crates/cargo-cgp-driver/src/run.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/run.rs):
  the driver's entry point, with its flags.
- [`crates/cargo-cgp-driver/src/emitter/transform.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/emitter/transform.rs):
  the transform of one diagnostic and the buffering.
- [`crates/cargo-cgp-driver/src/emitter_context/wiring.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/emitter_context/wiring.rs):
  the stage list.
- [`crates/cargo-cgp-driver/src/emitter/deferred.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/emitter/deferred.rs):
  the queue of the analysis's diagnostics and the code that transforms it.
- [`crates/cargo-cgp-driver/src/emitter/flush/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-driver/src/emitter/flush):
  the flush.
- [`crates/cargo-cgp-driver/src/resolve/anchors.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/resolve/anchors.rs):
  the anchor list.
- [`crates/cargo-cgp-driver/src/resolve/ctx.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/resolve/ctx.rs):
  `ResolveCtx`.
