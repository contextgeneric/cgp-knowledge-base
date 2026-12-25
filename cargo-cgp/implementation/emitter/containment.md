# Contained panics

**A panic in the driver's own code never costs the user their diagnostics.** The emitter runs
compiler code as a diagnostic arrives or at the end of the analysis. It renders from `Drop`, while
the thread unwinds from rustc's fatal-error abort. A bug in either would lose the output or abort
the process, so both run under `catch_unwind`:

- **A panic in a transform** buffers that diagnostic as rustc built it, with a note naming the panic
  and the issue tracker, and the compilation goes on.
- **A panic in the flush** emits every buffered diagnostic as rustc built it, each resolution with
  the same note, in the canonical order.
- **A `FatalErrorMarker` unwind** is rustc aborting rather than a panic of the driver's, so
  containment lets it continue (`tests/ui/robustness/fatal_after_buffered_diagnostic.rs`).

## Compiler crashes

**A crash elsewhere in the compiler keeps rustc's output order.** Plain rustc prints errors before a
later ICE report, and the emitter's buffer would put them after it. The driver therefore wraps
rustc's ICE hook, installed with cargo-cgp's tracker as the bug-report URL. A panic the emitter is
containing is recorded for the note and printed nowhere. On any other panic, the emitter first emits
its buffer, and after it the diagnostics still queued during the analysis, and rustc's hook then
runs. They go out untransformed, without the flush's rendering, because a second panic inside a
panic hook aborts the process (`tests/ui/robustness/ice_after_buffered_diagnostic.rs`).

**The hook finds the buffer from whichever thread crashes.** Under the parallel front end, a crash
can come on any of rustc's threads, while the emitter is installed on one. The emitter therefore
registers its output, and the transforming half that processes the analysis's queue, in a
[`cargo-cgp-emitter/src/registry.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/emitter/cargo-cgp-emitter/src/registry.rs).
The registration is process-wide while rustc runs thread-safe, through rustc's `FromDyn`, which
makes a value its threads share sendable only in that mode. Otherwise it sits in a thread-local
slot, since the compiler runs on the one thread that registered it.

## A closed stdout

**A closed stdout ends the driver quietly, with rustc's code for a failed print.** Some of rustc's
output goes through `println!`, such as the LLVM line of `-vV`. That panics when stdout's reader is
gone, as in `cargo-cgp-driver <rustc> -vV | head -1`. rustc's own build keeps the default `SIGPIPE`
action (`-Zon-broken-pipe=kill`), so the closed pipe ends rustc before any panic. The driver is an
ordinary cargo binary, whose runtime ignores `SIGPIPE`. The wrapped hook therefore recognizes std's
"failed printing to stdout" panic with a broken pipe, emits the buffer as before a crash, and exits
with code 1 and no report. That is the code rustc's `safe_print` gives a print it cannot finish. The
driver's own answers in direct mode, `--help` and `--version`, end successfully on a closed stdout
instead, as the front-end's `expand` does.

## Testing the fallbacks

**The fallback is tested through its own functions, since a program that makes the emitter panic is
a defect to fix.** One such program is known, a missing field on an enum
(`tests/ui/checks/check-trait-failure/fields/enum_context_field.rs`). `transform_or_original` and
`render_or_untransformed` take the step as a closure, and the unit tests pass one that panics. The
shipped driver carries no switch that makes it panic, and must not gain one.

## Tests

The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui). These tests cover
this document:

- [`cargo-cgp-emitter/tests/emitter/containment.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/emitter/cargo-cgp-emitter/tests/emitter/containment.rs):
  `contain`, both fallbacks with a panicking step, and the recognition of a closed stdout's panic.
- [`cargo-cgp-emitter/tests/emitter/transform.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/emitter/cargo-cgp-emitter/tests/emitter/transform.rs):
  a panic in a stage, which costs no diagnostic.
- [`cargo-cgp-plan/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-plan/tests):
  the note after a contained panic.
- [`cargo-cgp-emitter/tests/emitter/registry.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/emitter/cargo-cgp-emitter/tests/emitter/registry.rs):
  a registration found from another thread while rustc runs thread-safe, replaced by a later one,
  and gone once its owner drops it.
- `tests/ui/robustness/`: a fatal error and a compiler crash after a buffered diagnostic. The crash
  fixture sets `RUSTFLAGS=-Ztreat-err-as-bug=2`, `RUST_BACKTRACE=0`, and `RUSTC_ICE=0`. Its snapshot
  holds rustc's own version, so a toolchain bump re-blesses it, while the host triple and the driver
  version are normalized to `$HOST` and `$VERSION`, so another machine or a release's version change
  does not.

## Source

- [`cargo-cgp-emitter/src/containment.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/emitter/cargo-cgp-emitter/src/containment.rs),
  [`cargo-cgp-emitter/src/fallback.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/emitter/cargo-cgp-emitter/src/fallback.rs),
  [`cargo-cgp-emitter/src/output.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/emitter/cargo-cgp-emitter/src/output.rs),
  and
  [`cargo-cgp-emitter/src/registry.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/emitter/cargo-cgp-emitter/src/registry.rs):
  the containment, the fallbacks, and the buffer that the panic hook finds.
- [`cargo-cgp-plan`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-plan):
  the note after a contained panic.
