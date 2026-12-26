# The UI harness

The UI suite runs on a custom test harness, the crate
[`crates/cargo-cgp-ui-tests`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-ui-tests).
Its `ui` target sets `harness = false` and has its own `fn main`, as Clippy's
`tests/compile-test.rs` does. The crate is a member of the workspace, so `cargo test` runs it. It
starts `cargo` and `cargo-cgp` as programs, and links none of the tool's libraries.

A run needs a sibling `cgp` checkout at `../cgp` and a sibling `cgp-crates` checkout at
`../cgp-crates`. The second is needed even for a run of one fixture, because the harness writes out
every auxiliary crate first, and `cgp-test-error-std` depends on it.

## Three passes per fixture

Each fixture goes through three passes. Two record what the compiler says, and one records what the
macros generate:

- **The cgp-stderr pass** runs `cargo-cgp check` and compares its stderr with `<name>.cgp.stderr`.
- **The rust-stderr pass** runs plain `cargo check` and compares its stderr with
  `<name>.rust.stderr`. It records what the user would see without the tool.
- **The expand pass** runs `cargo cgp expand` and compares its **stdout** with `<name>.expand.rs`.
  It is the end-to-end test of [the expand command](../expand-command.md) and of its
  [resugaring](../resugaring.md).

**A fixture that declares `//@json` also runs the JSON pass,** which compares the compiler messages
of `cargo cgp check --message-format=json` with `<name>.cgp.json`. Editors and agents read that
stream, and nothing else tests it. The snapshot keeps the fields that they use. Among them are each
suggestion's end, replacement, and applicability, which an editor turns into a quick fix; the end
tells an insertion from a replacement. The `rendered` text is left out, since `.cgp.stderr` pins it.

A fixture whose compilation stops before expansion finishes has no expansion, and its `.expand.rs`
holds a marker of two comment lines. The harness skips `*.expand.rs` when it collects the fixtures,
since each snapshot would otherwise count as one. Most fixtures with the marker define a name twice
(`E0428`), which rustc treats as fatal once name resolution finishes. In
`tests/ui/pass-through/macro_rules_no_matching_rule.rs` and
`tests/ui/pass-through/unclosed_delimiter.rs`, the compilation stops earlier.

### The checks

A snapshot alone cannot catch a crash that prints nothing, a compiler that hangs, or a rewrite of an
error that the tool should leave alone. These checks do:

- **The status check** requires the tool and plain `cargo check` to agree on whether the fixture
  compiles. One mistake is known that stable rustc rejects and the next solver accepts, a cycle of
  namespace inheritance
  (`tests/ui/wiring/namespace-inheritance-cycle/namespace_inheritance_cycle.rs`). It compiles under
  both commands on the pinned nightly, so the check fails if a later nightly makes them disagree.
- **The expand status check** requires `cargo cgp expand` to fail exactly when its stderr reports an
  error. Expansion stops before type checking, so its status differs from `cargo check`'s, and an
  error that ended in exit 0 would otherwise pass.
- **The pass-through check** requires the tool's stderr for a fixture under `pass-through/` to hold
  the same diagnostics as plain `cargo check`'s, each as many times, in any order. The tool prints
  in its own [canonical order](../emitter/order.md) and the baseline in rustc's, so the check
  compares the sorted blocks between blank lines. It normalizes both sides as the baseline is. A
  fixture whose output still differs declares `//@rewrites-falsely:`, and the check reports that
  marker once the outputs agree.
- **The header check** requires `//@quality:`, and `//@codes:` equal to the codes in the output, for
  every fixture outside `ok/`, `pass-through/`, and `robustness/`. A fixture that gains or loses a
  code then fails, where a bless would hide it.
- **The timeout check** requires every command to end within ten minutes, or within `--timeout`. The
  harness kills a later one with its process group, since cargo's rustc would otherwise keep the
  output pipes open.

## How a fixture is compiled

The harness copies the fixture into a throwaway crate named `ui`, as `src/main.rs`. The crate has
`cgp` as a path dependency, and an empty `[workspace]` table that keeps cargo from adding it to the
repository's workspace. Each pass copies the file again, which updates its modification time and
makes cargo recompile instead of reporting nothing for a cached build.

These rules are easy to break:

- **One crate for each worker.** A cargo build locks its target directory, so parallel fixtures need
  separate ones. Each worker owns `target/ui-harness/worker-<n>/` and builds `cgp` once there. The
  default count of workers is the machine's parallelism, at most 16 and at most the count of
  fixtures, because many builds of `cgp` cost more than they save. Two runs of the harness at once
  share these crates and corrupt each other's results.
- **Two target directories for each worker.** The tool's passes use the worker's `target/`, where
  the tool builds in `target/cgp`, and the rust-stderr pass uses `target-rust/`.
  `RUSTC_WORKSPACE_WRAPPER` is part of cargo's fingerprint, so one shared directory would rebuild
  `cgp` at every switch.
- **`CARGO_TARGET_DIR` set for every pass.** A `build.target-dir` in the user's cargo configuration,
  or an inherited `CARGO_TARGET_DIR`, would otherwise give all workers one directory. Full runs with
  one shared directory have reported success on fixtures that fail.
- **The built front end, unmanaged.** The harness finds `cargo-cgp` by walking up from its own test
  binary, since cargo versions put that binary in different places. It sets `CARGO_CGP_NO_MANAGE`,
  because it runs the driver just built, under the toolchain of `cargo test`. The preflight would
  otherwise look for an installed driver that matches.
- **A plain baseline.** The rust-stderr pass runs without the driver's `-Znext-solver=globally` and
  `--verbose`, so it records rustc's own output under the default trait solver.

### Auxiliary crates

A scenario that spans crates, such as the orphan rule, declares `//@aux-build: <crate>`. The crates
are stored in
[`auxiliary/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-ui-tests/auxiliary),
and the harness copies all of them into `target/ui-harness/aux/` once for each run:

- **Manifests:** a stored manifest is a template with a placeholder for the path of the `cgp`
  checkout, and a second one for `cgp-crates` where a crate needs it, as `cgp-test-error-std` does
  for `cgp-error-std`.
- **One `cgp`:** the crates in `cgp-crates` name `cgp` by Git, so each worker's manifest patches
  that source to the sibling checkout. The build then compiles one `cgp`.
- **Direct dependencies only:** a fixture lists the crates that it uses itself. Cargo reaches an
  auxiliary crate's own auxiliary dependency through the path that it names.
- **The cached build:** the harness rewrites a worker's manifest only when its content changes, so
  an ordinary fixture leaves the cached `cgp` build alone.

A fixture that loses its directive fails on an unresolved import instead of its scenario, which
looks like an ordinary outdated snapshot. A directive that names no stored crate fails the same way.

## Normalization

Normalization makes the output independent of the machine:

- **Paths** become `$CGP`, `$CGP_CRATES`, `$DIR`, `$AUX`, and `$SYSROOT`. `$AUX` is the directory
  of the auxiliary crates, which stands beside the throwaway crate that `$DIR` names. The
  `cgp-crates` checkout is replaced before `cgp`, whose path is a prefix of it.
- **A crash report's** thread id, host, and driver version become `$TID`, `$HOST`, and `$VERSION`.
  Its rustc version stays, so a new toolchain needs a re-bless.
- **Two compiler flags** leave a crash report, because they record how the harness ran. Cargo passes
  `incremental=…` depending on the caller's `CARGO_INCREMENTAL`, which the CI sets to `0`, and the
  [parallel mode](#parallel-runs) sets `threads=…`.
- **Lines without a diagnostic** are dropped: cargo's `could not compile` summary, its
  `process didn't exit successfully` line, which appears only under coverage instrumentation, and
  the notes on a long type's temporary file, which only the baseline prints. The `-q` flag already
  removes cargo's progress lines.
- **In the baseline alone,** each `Chars<…>` list becomes `Chars<..>`, because plain rustc truncates
  it at a depth that varies between runs.

The expand pass normalizes only paths. In an expansion, a raw `Chars<…>` list means that the
resugaring declined, which the snapshot must show. `--print` shows the output without any
normalization.

## Toolchain and determinism

A snapshot holds the compiler's text, so it reproduces only under the toolchain that it was blessed
with. The harness runs under
[`rust-toolchain.toml`](https://github.com/contextgeneric/cargo-cgp/blob/main/rust-toolchain.toml),
and a new toolchain can require a re-bless. An `.expand.rs` changes less often, but still depends on
the compiler's printer and preamble.

**The pin includes the `rust-src` component for this suite alone.** rustc shows the source line in
`core` or `std` under a diagnostic that points there only when the component is present, as in
`tests/ui/pass-through/local_blanket_trait.rs`. `cargo cgp setup` does not install it, since a user
of the tool never runs this suite.

**The baseline runs its front end on one thread, so `.rust.stderr` keeps one order.** From
`nightly-2026-11-14`, rustc type-checks items on several threads by default, and the errors of
different items then arrive in a different order on each run. The rust-stderr pass appends
`-Zthreads=1` to the ambient `RUSTFLAGS` in every mode of the harness. It appends, because setting
the variable replaces the ambient value.

**The snapshots are blessed with `CARGO_INCREMENTAL=0`, which only CI sets, not the harness.** In an
incremental compilation, cargo's default, rustc lays out the labels of a few fixtures differently,
`tests/ui/lowering/undeclared-dependency/undeclared_calls_by_one_macro.rs` among them. Such a
compilation also marks each place with the item around it. A reader that compares places has to
leave that mark out, as those of [the log fields](../reshapes/body-mistakes.md) and of [the headers
of providers](../reshapes/wiring-names.md) do. CI therefore runs their fixtures incrementally too.

## Parallel runs

**Every snapshot of the tool must hold with any thread count, and the harness's modes check that.**
The tool decides and prints in one [canonical order](../emitter/order.md), which is meant to make
its output independent of rustc's threads. `--threads` sets the count for the tool's passes:

- **Without `--threads`:** `-Zthreads=1`, as `cargo test` runs the suite.
- **`--threads N`:** `-Zthreads=N`.
- **`--threads default`:** no count, so rustc takes its built-in default, as a user's check does.
  The driver sets no count of its own
  ([running the front end on threads](../driver/flags.md#running-the-front-end-on-threads)).

The passes share one value of `RUSTFLAGS`, so cargo does not rebuild `cgp` between them. It is the
ambient value, or a fixture's own `//@env: RUSTFLAGS=…` in its place, followed by the thread flag.

`--iterations K` runs each fixture's passes up to K times and reports the first failure, because
output that depends on timing may differ on only some runs. A bless runs once.

**A fixture whose own compiler output varies under threads declares `//@varies-under-threads:`.**
rustc reports an `E0391` query cycle from whichever item a thread reached first, so the cycle's text
differs whatever the tool does. A parallel run skips the `.cgp.stderr` and `.cgp.json` comparisons
of such a fixture and keeps every check. The run on one thread still compares them.
`tests/ui/robustness/fatal_after_buffered_diagnostic.rs` declares it for such a cycle. Two more
declare it for errors that [tie in the canonical order](../emitter/order.md), which keep the order
that rustc's threads give them:
`tests/ui/lowering/undeclared-dependency/self_error_by_two_macro_calls.rs` and
`tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_by_two_macro_calls.rs`.

CI runs the suite on one thread in its UI job, and with `--threads default --iterations 3` in a
second job. The UI job then runs the fixtures under `tests/ui/uncataloged/log-fields/` once more
with `CARGO_INCREMENTAL=1`.

## Comparison with Clippy

The suite follows Clippy's approach: a custom harness that drives a tree of fixtures against
committed snapshots, with a bless step. Clippy's is
[`external/rust/src/tools/clippy/tests/compile-test.rs`](../../../../external/rust/src/tools/clippy/tests/compile-test.rs).
These differences are deliberate:

- **No use of [`ui_test`](https://github.com/oli-obk/ui_test).** That library invokes a compiler on
  each fixture and works out the flags that make a dependency such as `cgp` available. Running the
  tool through `cargo` lets cargo resolve `cgp`, without a large test dependency. The cost is
  cargo's own output, which `-q` quiets.
- **The whole tool instead of the driver.** Clippy's harness runs `clippy-driver`. Running the front
  end tests `cargo-cgp` as a user calls it.
- **More than one snapshot.** Clippy only adds lints, so plain rustc's output is not worth pinning
  there, and it has no `expand` command.

No test runs `cargo-cgp` on this repository's own crates. Many of them use CGP, but a crate that
compiles gives the tool no error to explain.

## Further reading

- [`ui_test`](https://github.com/oli-obk/ui_test): the library that Clippy's harness is built on.
- [`trybuild`](https://docs.rs/trybuild): the general harness for compile-fail snapshots of Rust
  crates.

## Tests

The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui). These tests cover
this document:

- [`crates/cargo-cgp-ui-tests/tests/harness/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-ui-tests/tests/harness):
  the harness's library, with a file for each of its modules. `passes.rs` covers the checks and the
  reduced JSON, `capture.rs` a timeout that ends a command and its children, and `baseline.rs` and
  `tool_env.rs` the `RUSTFLAGS` of each pass.

## Source

- [`crates/cargo-cgp-ui-tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-ui-tests):
  `src/suite.rs` runs the suite, `src/passes/` holds the passes and checks, `src/harness/` the
  commands and the workers' crates, and `src/normalize.rs` the normalization.
