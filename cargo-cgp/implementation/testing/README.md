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
  logic is pure and cheap to test, above all in the rustc-free libraries. Code that reads the
  compiler can be tested at this level too, on a small program that the test compiles itself
  ([Tests on the compiler](#tests-on-the-compiler)).
- **The UI suite** guards what happens when a real `cargo` drives a real compiler through the
  driver. Only a run of the whole tool shows that. Cargo asks for JSON, so no fixture shows what the
  driver prints in the human-readable format. The driver's own tests run its binary in both formats,
  in `run.rs`.

## Unit tests

**Each crate builds its unit tests into one test target,** an entry point `tests/<name>_tests.rs`
over a directory `tests/<name>/` with a module for each subject. This matters most for a crate that
links the compiler, whose test binary links the compiler's `rustc_driver` library, a link that every
further binary would repeat. The link needs the `rustc_private` feature, so the entry point of each
test target that links the compiler has the same `#![feature(rustc_private)]` as the driver's
binary.

**A test pins short output with `assert_eq!`, and rendered output of several lines with an inline
`insta` snapshot,** which shows a dependency tree as it prints. The tests of `cargo-cgp-graph` are
an example.

**A match of a phrasing is tested with the similar message that it must refuse.** Where a domain of
classes keeps its matches in `signals.rs`, its tests have a file of that name for them.

**The tests of `cargo-cgp-wording-wiring` cover what needs the wording of every cause and class.**
Among them, `codes.rs` finds a `CGP-E` code that two crates declare, and `classes.rs` holds that
every class of mistake has a plan and a provider of `help`s.

**The example in the README is the only test of three crates.** `cargo-cgp-item-names` holds
constants alone. The `FirstTake` of `cargo-cgp-claim` runs in the tests of `cargo-cgp-stage` and
`cargo-cgp-leaf-case`, over lists of their own. The reader of `cargo-cgp-stage-testing` is plain on
reading.

**CI tests the crates that link no compiler on the oldest supported Rust and on stable too.** The
text, model, and domain crates, `cargo-cgp-expand`, and the three crates of the front-end promise to
build there, and the other jobs on Linux use the pinned nightly alone. `cargo install` builds the
front-end with the user's own Rust, so without this job a newer library function would break the
first install command unseen. The oldest version comes from `rust-version` in the root `Cargo.toml`.
The job takes the text, model, and domain crates from their directories, so a new one joins by its
place.

**The front-end's three crates also run their tests on macOS and Windows,** where it has code of its
own. The driver is neither built nor run there. A test whose expected paths are those of a Unix
system has `#![cfg(unix)]`, so the launch, the preflight's run, and `expand` are tested on a mock
under Linux and macOS alone.

Argument handling on both sides of the tool is a typical subject, because it is pure and has corner
cases that are easy to get wrong. New argument handling should arrive with a test.

## Tests of the stages

**[`cargo-cgp-stage-testing`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-stage-testing)
gives the tests of the stages one diagnostic.** `TestDiag` holds what a stage can read of a
diagnostic as plain data, over the test's own type of a place in the source. `ReadTestDiag` answers
every question that a stage asks about it. A test names only the parts that its stage reads, and
takes the others from the default.

The rest is the test's own. Rust lets a crate wire only its own types, so each crate has its own
context for its stages. It also has the program that answers the facts of their decisions.

A new question about a diagnostic, in `cargo-cgp-stage`, needs its provider for `ReadTestDiag`, and
a field when `TestDiag` does not hold the answer.

## Tests on the compiler

**`cargo-cgp-rustc-testing` gives a test what only the compiler can build,** in one of these forms:

- **`with_source`** gives a source map that holds one file, and a function that makes a span over a
  range of its bytes. No compilation runs, so it suits code that reads or edits a diagnostic, which
  a test builds by hand.
- **`with_tcx`** compiles a source in the test's own process and runs a check with its `TyCtxt`, for
  code that asks the compiler about a program.
- **`with_subject`** does so for a test about one type, which the source names `Subject`. The check
  gets that type beside the `TyCtxt`, and `trait_named` and `bound_on` find a trait by its name and
  build a bound on it.
- **`with_resolved_tcx`** compiles up to the end of name resolution, for code that reads a program
  with a type error, such as a failing call.
- **`with_expanded_tcx`** compiles as far, for code that asks about a name that does not resolve.
- **`place_of`** finds the place of a text that stands once in a program, for code that reads a
  caret, and **`last_place_of`** that of a text that stands several times. **`definition_of`** finds
  a definition by its path.

**A source of any of these compilations can use `cgp`,** which the crate has cargo build. It passes
the `.rmeta` of each library on to the compiler, because the `.rlib` beside it holds only a stub of
the metadata. The build takes `--frozen`, so a test neither uses the network nor changes
`Cargo.lock`.

**The check of `with_tcx` runs once the analysis has ended without an error, so its source must
compile.** The call panics for any other source, since a test whose check never ran would pass. The
check of `with_resolved_tcx` runs before type checking, so its source can hold a mistake that the
tool reports, and the call panics when a name does not resolve. Neither runs the tool on a mistake,
so the report itself needs a UI fixture. The check of `with_expanded_tcx` runs beside the errors of
name resolution, which the compiler prints, and only a source that does not expand makes that call
panic.

**A test that asks a provider wires a small context for it,** in `support.rs` or in the test itself.
The context holds the compiler handle and the providers that the test needs. The tests of
`cargo-cgp-rustc-context` ask the tool's whole context instead. A test of a cause there classifies
an unmet obligation, which the helper in `causes.rs` builds from the names of its trait and types.

**A test context wires the compiler's types by one path.** It joins `DefaultNamespace` and has the
entry `@cargo_cgp.facts.types: RustcFactTypes<'tcx>`, as [the compiler's
context](../architecture.md#the-compilers-context) does. A context that needs one or two types may
wire them directly instead. A test without the compiler can wire the same path to
`UseType<&'static str>`, where one plain type stands for them all. Where the types differ, it wires
each one below the path, as `@cargo_cgp.facts.types.TyTypeProviderComponent: UseType<TestTy>`.

**One entry can answer a whole domain,** such as `@cargo_cgp.getters: AnswerFromProgram` in a test
over plain values, or `@cargo_cgp.getters: GetterReaders` in a test of the readers.

**The compilations use the pinned nightly's [trait
solver](../driver/flags.md#choosing-the-trait-solver),** as a check does, so a test states the
answers that the tool gets.

**The compilations of one process run one at a time,** since the compiler and the emitter's queue
keep state that belongs to the process. Each runs on two threads, because rustc also fixes once for
the process whether it runs on threads. A compilation on one thread would panic in a process where a
test has set the thread-safe mode, as the test of the emitter's registry does. For the same reason,
a test that needs the other mode cannot share a process with either call. The check itself runs on
one thread, so the runs under threads of the UI suite are what covers the emitter under the parallel
front end.
