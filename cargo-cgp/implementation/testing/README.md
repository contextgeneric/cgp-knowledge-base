# Testing

`cargo-cgp` is tested at two levels: fast unit tests over each crate's pure logic, and a UI snapshot
suite, a custom Rust harness in the style of Clippy's, that compiles example CGP programs through the
real tool. Every test lives in its crate's `tests/` directory, so all tests reach a crate through its
public API, and no test-only switch exists in shipped code
([AGENTS.md](https://github.com/contextgeneric/cargo-cgp/blob/main/AGENTS.md)).

## The layers of testing

Testing splits along the seam between the tool's two kinds of logic. Deciding how to invoke the compiler
and what to do with its text is pure and cheap to test, so unit tests guard it, above all in the two
rustc-free libraries. The behavior of actually invoking the compiler appears only when a real `cargo`
drives a real compiler through the driver, so the UI suite guards it by running the whole tool and
snapshotting what it prints.

## Unit tests

**Each crate builds its unit tests into one test target**, an entrypoint `tests/<name>_tests.rs` over a
directory `tests/<name>/` with a module per subject. This matters most for the driver, whose test binary
links the compiler's `rustc_driver` dylib, a link every extra binary would repeat. That link needs the
`rustc_private` feature, so `driver_tests.rs` carries the same `#![feature(rustc_private)]` gate as the
driver binary.

**A test pins short output with `assert_eq!` and multi-line rendered output with an `insta` snapshot.** A
rendered dependency tree spans many lines, and an inline snapshot shows it as it prints. The
error-processing crate's graph tests are the worked example.

Argument handling on both sides of the tool is a typical subject, because it is pure, with corner cases
that are easy to get wrong. New argument-handling behavior should arrive with a test.

The rustc-free crate's tests are under
[`crates/cargo-cgp-error-processing/tests/error_processing/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-error-processing/tests/error_processing):

- [`postprocess/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-error-processing/tests/error_processing/postprocess):
  the text transforms ([Post-processing](../post-processing.md#tests)).
- [`shape.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/tests/error_processing/shape.rs),
  [`syntax.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/tests/error_processing/syntax.rs),
  and
  [`naming.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/tests/error_processing/naming.rs):
  the spelling and reading rules.
- [`rewrite/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-error-processing/tests/error_processing/rewrite):
  the wiring-message rename over a hand-built name map.
- [`diagnosis/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-error-processing/tests/error_processing/diagnosis),
  [`coalesce.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/tests/error_processing/coalesce.rs),
  [`causes.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/tests/error_processing/causes.rs),
  and
  [`group.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/tests/error_processing/group.rs):
  the plan, the wording, and the cause sets, over hand-built `Resolved` values.
- [`graph.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/tests/error_processing/graph.rs)
  and
  [`tree.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/tests/error_processing/tree.rs):
  the graph and the renderer.
- [`wiring.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/tests/error_processing/wiring.rs),
  [`orphan.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/tests/error_processing/orphan.rs),
  [`structural.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/tests/error_processing/structural.rs),
  [`overflow.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/tests/error_processing/overflow.rs),
  [`cgp_impl_misuse.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/tests/error_processing/cgp_impl_misuse.rs),
  [`undeclared.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/tests/error_processing/undeclared.rs),
  [`unimported.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/tests/error_processing/unimported.rs),
  [`requirement.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/tests/error_processing/requirement.rs),
  and
  [`wiring_name.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/tests/error_processing/wiring_name.rs):
  the wording of each reshape.
- [`class_plan.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/tests/error_processing/class_plan.rs):
  each reshape class's header, notes, and `help`s landing in their own lists.
- [`delegate_leaf_shape.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/tests/error_processing/delegate_leaf_shape.rs):
  the `DelegateComponent` leaf's shape over every combination of its facts, over a stand-in that
  counts its reads of the solver-backed fact.
- [`dedup.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/tests/error_processing/dedup.rs),
  [`signals.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/tests/error_processing/signals.rs),
  [`candidates.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/tests/error_processing/candidates.rs),
  [`byte_range.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/tests/error_processing/byte_range.rs),
  [`order.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/tests/error_processing/order.rs),
  and
  [`internal_error.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/tests/error_processing/internal_error.rs):
  the smaller modules. `signals.rs` includes the near-miss each phrasing must not match, and a
  reworded footer the rebuild must decline on.

## Documents

- [UI fixtures](fixtures.md): a fixture's snapshots, its directory, its directives, and blessing.
- [The UI harness](harness.md): the passes and checks, the workers, normalization, and the thread
  modes.

## Tests

Every crate has one unit-test target, and the UI suite has its own. These are the targets, with the
document listing each one's tests:

- [`crates/cargo-cgp/tests/front_end/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp/tests/front_end):
  the front-end's helpers ([Executable structure](../executable-structure.md#tests),
  [Distribution](../distribution/provisioning.md#tests),
  [The expand command](../expand-command.md#tests)).
- [`crates/cargo-cgp-driver/tests/driver/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-driver/tests/driver):
  the driver's arguments, panic containment, flush, and other code that needs a compiler's types but
  no compilation ([The driver](../driver/program.md#tests), and each document of [the emitter](../emitter/README.md)).
- [`crates/cargo-cgp-error-processing/tests/error_processing/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-error-processing/tests/error_processing): the
  wording, tree, and text transforms ([above](#unit-tests)).
- [`crates/cargo-cgp-expand/tests/expand/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-expand/tests/expand): the resugaring and item selection
  ([The expand command](../expand-command.md#tests)).
- [`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui): the fixtures, run by the harness's passes.
