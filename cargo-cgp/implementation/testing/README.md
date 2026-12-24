# Testing

`cargo-cgp` is tested at two levels: fast unit tests over each crate's pure logic, and a UI suite
that compiles example CGP programs through the real tool and compares what it prints with committed
snapshots. Every test lives in its crate's `tests/` directory, so all tests reach a crate through
its public API, and shipped code has no switch for tests
([AGENTS.md](https://github.com/contextgeneric/cargo-cgp/blob/main/AGENTS.md)).

These documents cover the UI suite:

- [UI fixtures](fixtures.md): a fixture's snapshots, its directory, its directives, and blessing.
- [The UI harness](harness.md): the passes and checks, the workers, normalization, and the thread
  modes.

## The layers of testing

The two levels follow the two kinds of logic in the tool:

- **Unit tests** guard the decisions: how to invoke the compiler, and what to do with its text. That
  logic is pure and cheap to test, above all in the rustc-free libraries.
- **The UI suite** guards what happens when a real `cargo` drives a real compiler through the
  driver. Only a run of the whole tool shows that.

## Unit tests

**Each crate builds its unit tests into one test target,** an entry point `tests/<name>_tests.rs`
over a directory `tests/<name>/` with a module for each subject. This matters most for the driver,
whose test binary links the compiler's `rustc_driver` library, a link that every further binary
would repeat. The link needs the `rustc_private` feature, so `driver_tests.rs` has the same
`#![feature(rustc_private)]` as the driver's binary.

**A test pins short output with `assert_eq!`, and rendered output of several lines with an inline
`insta` snapshot,** which shows a dependency tree as it prints. The tests of `cargo-cgp-graph` are
an example.

Argument handling on both sides of the tool is a typical subject, because it is pure and has corner
cases that are easy to get wrong. New argument handling should arrive with a test.

## Tests

Each crate has one target of unit tests, and the UI suite has a target of its own:

- [`crates/cargo-cgp/tests/front_end/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp/tests/front_end):
  the front-end's helpers ([Executable structure](../executable-structure.md#tests),
  [Provisioning](../distribution/provisioning.md#tests),
  [The expand command](../expand-command.md#tests)).
- [`crates/cargo-cgp-driver/tests/driver/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-driver/tests/driver):
  the driver's arguments, the containment of a panic, the flush, and other code that needs the
  compiler's types but no compilation ([The driver](../driver/program.md#tests), and each document
  of [the emitter](../emitter/README.md)). `run.rs` is the exception. It runs the driver's binary,
  which compiles a crate in each output format, since cargo asks for JSON and no UI fixture shows
  the human-readable one.
- [`cargo-cgp-wording-wiring/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-wording-wiring/tests):
  what needs the wording of every cause, over hand-built values: the plan of a resolved failure, and
  each operation over every kind of cause. `codes.rs` holds that no two crates declare one `CGP-E`
  code.
- [`crates/text/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text),
  [`crates/model/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model), and
  [`crates/domain/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain): the
  subject of each [text crate](../architecture.md#the-text-crates), of each
  [model crate](../architecture.md#the-model-crates), and of each
  [domain crate](../architecture.md#the-domain-crates), in the crate's `tests/` directory. Where a
  domain of classes has these files, `plan.rs` holds that a class's plan has a note or a `help` only
  where the class states one, and `signals.rs` holds the similar message that each match of the
  compiler's or a derive's phrasing must refuse. The example in such a crate's README runs as a
  documentation test. It is the only test of two of them: `cargo-cgp-item-names`, which holds
  constants alone, and `cargo-cgp-claim`, whose `FirstTake` the driver's `stages.rs` tests over
  stages.
- [`crates/cargo-cgp-expand/tests/expand/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-expand/tests/expand):
  the resugaring and the selection of items ([The expand command](../expand-command.md#tests)).
- [`crates/cargo-cgp-ui-tests/tests/harness/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-ui-tests/tests/harness):
  the harness's own library ([The UI harness](harness.md#tests)).
- [`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui): the fixtures, which
  the harness runs.
