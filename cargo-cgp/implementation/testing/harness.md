# The UI harness

The suite is a **custom test harness written in Rust**, in its own crate,
[`crates/cargo-cgp-ui-tests`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-ui-tests),
whose `ui` target sets `harness = false` and provides its own `fn main`, the same shape as Clippy's
`tests/compile-test.rs`. It is a full workspace member, so `cargo test` runs it. It shells out to
`cargo` and `cargo-cgp` rather than linking the tool's libraries, and it expects a sibling `cgp`
checkout at `../cgp` and a sibling `cgp-crates` checkout at `../cgp-crates`, since the harness
materializes every auxiliary crate at the start of a run, `cgp-test-error-std` among them.

## Three passes per fixture

Each fixture runs three passes, in
[`passes`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-ui-tests/src/passes): two about what the compiler *says* and one about
what the macros *generate*.

- **The cgp-stderr pass** runs `cargo-cgp check` end to end and compares its stderr with
  `<name>.cgp.stderr`.
- **The rust-stderr pass** runs plain `cargo check`, with `-Zthreads=1` appended to the ambient
  `RUSTFLAGS`, and compares its stderr with `<name>.rust.stderr`. It records the "before", so
  nothing cross-checks it.
- **The expand pass** runs `cargo cgp expand` and compares its **stdout** with `<name>.expand.rs`.
  It shows the generated code beside the error about it, and it is the end-to-end coverage of
  [the expand command](../expand-command.md) and its [resugaring](../resugaring.md).

Five checks hold each fixture to more than its snapshots, because a snapshot alone cannot catch a
crash that prints nothing, a compiler that hangs, or a rewrite of an error the tool should leave
alone:

- **The status check** requires the tool and plain `cargo check` to agree on whether the fixture
  compiles. The known case of the next solver accepting a mistake, a namespace inheritance cycle,
  compiles under both on the pinned nightly (only stable rejects it), so
  `namespace_inheritance_cycle` fails this check if a later nightly makes them disagree.
- **The expand status check** requires `cargo cgp expand` to fail exactly when its stderr reports an
  error. Expansion stops before type-checking, so its status differs from `cargo check`'s, and a
  compile error ending in exit 0 would otherwise pass.
- **The pass-through check**, for fixtures under `pass-through/`, requires the tool's stderr to
  hold the same diagnostics as plain `cargo check`'s, each as many times, in any order, both
  normalized as the baseline is. The tool prints in its own
  [canonical order](../emitter/order.md) while the baseline keeps
  rustc's, so the check compares the blocks between blank lines as a multiset. A fixture whose
  output still differs declares `//@rewrites-falsely: <reason>`, and the check reports the marker
  once the outputs agree.
- **The header check**, for every fixture outside `ok/`, `pass-through/`, and `robustness/`,
  requires a `//@quality:` and a `//@codes:` list equal to the codes in the output, so a fixture
  that gains or loses a code fails instead of being re-blessed unnoticed.
- **The timeout check** requires every command to finish within its deadline, ten minutes unless
  `--timeout` sets another. A command past it is killed with its process group, since cargo's rustc
  child would otherwise keep the output pipes open, and the fixture fails naming the command. A
  compiler that hangs under threads would otherwise stall the whole run.

A fixture that declares `//@json` also runs **the JSON pass**, which compares the compiler messages
of `cargo cgp check --message-format=json` with `<name>.cgp.json`. Editors and agents read this
stream, and nothing else exercises it. The snapshot keeps the fields a consumer uses, among them
each suggestion span's end, replacement, and applicability, which an editor turns into a quick fix,
the end telling an insertion from a replacement, and leaves out the `rendered` text the
`.cgp.stderr` pins.

The expand pass normalizes less, deliberately: only absolute paths. The `Chars<…>` collapse absorbs
how rustc truncates a list in a *diagnostic*, but in an expansion a raw list means the resugaring
declined, which the snapshot must show.

A fixture whose compilation stops before expansion finishes has no expansion, so its snapshot holds
a two-line comment marker. Most fixtures holding it define a name twice (`E0428`), which rustc treats
as fatal once name resolution finishes; `macro_rules_no_matching_rule` and `unclosed_delimiter` stop
earlier. The collector skips `*.expand.rs`, or a
snapshot would be collected as a fixture.

## How a fixture is compiled

The harness copies the fixture into a throwaway crate named `ui` as `src/main.rs`, with `cgp` as a
path dependency and an empty `[workspace]` table so cargo does not fold it into the repository's
workspace. Re-copying before each pass bumps the mtime, which forces cargo to recompile rather than
serve a cached build with nothing to say.

These constraints shape the harness and are easy to break:

- **Workers:** a cargo build holds an exclusive lock on its target directory, so parallel checks
  need separate ones. Each worker owns a crate under `target/ui-harness/worker-<n>/`, which builds
  `cgp` once per worker. The default count is the machine's parallelism, capped at 8 and the fixture
  count, because many parallel `cgp` builds cost more than they save. Two harness runs at once share
  these crates and corrupt each other's results.
- **Two target directories per worker:** the harness sets `CARGO_TARGET_DIR` for every pass: the
  worker's `target/` for the tool's passes, where the tool builds in `target/cgp`, and `target-rust/`
  for the rust-stderr pass. The two differ because `RUSTC_WORKSPACE_WRAPPER` is part of cargo's
  fingerprint, so a shared directory would rebuild `cgp` on every alternation. Setting the variable
  keeps a `build.target-dir` in the user's cargo configuration, or an inherited `CARGO_TARGET_DIR`,
  from giving all workers one build directory. With one shared directory, full runs reported
  success on fixtures that fail.
- **Auxiliary crates:** a cross-crate scenario such as the orphan rule declares
  `//@aux-build: <crate>`. The harness copies the crate from
  [`auxiliary/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-ui-tests/auxiliary)
  into `target/ui-harness/aux/` once per run, writing its manifest from a template whose `cgp`
  dependency is a placeholder for the sibling checkout's path, and rewrites a worker's manifest
  only when its dependency set changes, so ordinary fixtures never disturb the cached `cgp` build.
  A template may also name the sibling `cgp-crates` checkout through a second placeholder, as
  `cgp-test-error-std` does for `cgp-error-std`. The crates in `cgp-crates` name `cgp` by Git, so
  every worker's manifest patches that Git source to the sibling `cgp` checkout, and the build
  compiles a single `cgp`.
  A fixture lists only the crates it uses directly, since cargo reaches an auxiliary crate's own
  auxiliary dependency through the materialized sibling it names by path. The rejection
  of `// @aux-build:` matters here: a dropped directive leaves a fixture that fails on an unresolved
  import instead of its scenario, which reads as ordinary staleness.
- **The built front-end:** the harness walks up from its own test binary until an ancestor holds
  `cargo-cgp`, because cargo versions put test executables in different places. It sets
  `CARGO_CGP_NO_MANAGE`, since it drives the freshly built driver under the toolchain `cargo test`
  selected, which the preflight would otherwise look for as an installed, matching driver.
- **The baseline's compiler:** the rust-stderr pass runs plain `cargo check`, so it records rustc's
  own output under the default trait solver, without the driver's `-Znext-solver=globally` or
  `--verbose`.

Normalization makes output independent of the machine. The `-q` flag removes cargo's progress lines.
The `normalize` module rewrites paths to `$CGP`, `$CGP_CRATES`, `$DIR`, and `$SYSROOT`, handling
the `cgp-crates` checkout first, since the `cgp` checkout's path is its prefix. It replaces a crash
report's thread id, host triple, and driver version with `$TID`, `$HOST`, and `$VERSION`, and drops
cargo's `could not compile` summary and the note about a long type's temp file, which only the
baseline prints, since it lacks `--verbose`. It also drops two flags from a crash report's compiler
flags that record how the harness ran: `incremental=…`, because whether cargo passes it depends on
the caller's `CARGO_INCREMENTAL`, which the workspace's CI sets to `0`, and `threads=…`, which the
[parallel mode](#parallel-runs) sets. The crash report keeps rustc's own version, so a toolchain
bump still re-blesses it. The baseline alone also collapses each `Chars<…>` spine to `Chars<..>`,
because plain rustc truncates it at a depth that varies between runs. `--print` shows the raw
output.

## Toolchain and determinism

A snapshot reproduces only under the toolchain it was blessed with, because it contains the
compiler's text. The harness runs under
[`rust-toolchain.toml`](https://github.com/contextgeneric/cargo-cgp/blob/main/rust-toolchain.toml),
so a toolchain bump can require a re-bless, and a `.stderr` diff after one is expected. An
`.expand.rs` is steadier but still depends on the compiler's printer and preamble.

The pin covers components as well as the date, and `rust-src` is there only for this suite: rustc
shows the `core` or `std` source line under a diagnostic pointing into the standard library only
when that component is present, so `pass-through/local_blanket_trait` renders differently without
it. `cargo cgp setup` deliberately does not install it, since a user of the tool never runs this
suite.

**The baseline runs its front end on one thread, so `.rust.stderr` keeps one order.** From
`nightly-2026-11-14`, rustc type-checks items on several threads by default, and errors from
different items then arrive in a different order on each run. The rust-stderr pass appends
`-Zthreads=1` to the ambient `RUSTFLAGS`, since setting the variable replaces the ambient value, in
every mode of the harness: the baseline records rustc's output, whose order under threads is not
the tool's to fix.

## Parallel runs

**Every snapshot of the tool must hold with any thread count, and the harness's modes check it.**
The tool decides and prints in one
[canonical order](../emitter/order.md), so its output is meant
not to depend on how many threads rustc used. `--threads` sets the thread count of the tool's
passes. They share one `RUSTFLAGS` value, so cargo does not rebuild `cgp` between them: the ambient
value, or a fixture's own `//@env: RUSTFLAGS=…` in its place, followed by the thread flag.

- **No `--threads`:** `-Zthreads=1`, the suite as `cargo test` runs it.
- **`--threads N`:** `-Zthreads=N`.
- **`--threads default`:** no thread count, so rustc takes its built-in default, as a user's check
  does.

`--iterations K` runs each fixture's passes up to K times and reports the first iteration that
fails, because output that depends on thread timing may differ on only some runs; a bless runs
once. A parallel run also needs the [timeout check](#three-passes-per-fixture), since a compiler
that deadlocks under threads would otherwise stall every worker.

**A fixture whose own compiler output varies under threads says so.** rustc reports an `E0391`
query cycle from whichever item a thread reached first, so the cycle's text differs between
parallel runs whatever the tool does. Such a fixture declares
`//@varies-under-threads: <reason>`, and a parallel run skips its `.cgp.stderr` and `.cgp.json`
comparisons while keeping every check; the one-thread run still compares them.
`robustness/fatal_after_buffered_diagnostic` is the one such fixture.

The driver sets no thread count of its own
([running the front end on threads](../driver/flags.md#running-the-front-end-on-threads)), so the
harness's flag decides. CI runs the suite on one thread in its UI job, and with
`--threads default --iterations 3` in a second job.

## Comparison with Clippy

The suite follows Clippy's approach: a custom harness with `harness = false`, driving a tree of
`tests/ui/*.rs` fixtures against committed snapshots with a bless step. Read
[`external/rust/src/tools/clippy/tests/compile-test.rs`](../../../../external/rust/src/tools/clippy/tests/compile-test.rs)
beside this crate. These differences are deliberate:

- **Hand-rolled, not [`ui_test`](https://github.com/oli-obk/ui_test).** `ui_test` invokes a compiler
  on each fixture and computes the flags that make a dependency such as `cgp` available. Driving the
  tool through `cargo` lets cargo resolve `cgp`, without a large test dependency, at the cost of
  cargo's own output, quieted with `-q`.
- **The whole tool, not the driver.** Clippy's harness drives `clippy-driver`. Driving the front-end
  exercises `cargo-cgp` as a user invokes it.
- **Three snapshots, not one.** Clippy only adds lints, so it has no "before" worth pinning, and it
  has no `expand` command.

One gap has nothing to do with the harness: no dogfood test runs `cargo-cgp` on this repository's
own crates. These crates do not use CGP, so such a test would find little.

## Further reading

These harnesses share this suite's workflow of compiling each fixture and diffing a committed snapshot:

- [`ui_test`](https://github.com/oli-obk/ui_test): the library Clippy's harness is built on.
- [`trybuild`](https://docs.rs/trybuild): the general compile-fail snapshot harness for Rust crates.

## Tests

The harness's own library has these tests, under
[`crates/cargo-cgp-ui-tests/tests/harness/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-ui-tests/tests/harness):

- [`aux.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-ui-tests/tests/harness/aux.rs): a fixture's declared auxiliary crates.
- [`baseline.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-ui-tests/tests/harness/baseline.rs): the rust-stderr pass's one-thread `RUSTFLAGS`.
- [`capture.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-ui-tests/tests/harness/capture.rs): a command's output and status, and a timeout that ends the command and its children.
- [`cgp_code.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-ui-tests/tests/harness/cgp_code.rs): the form of a `CGP-Exxx` code.
- [`directives.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-ui-tests/tests/harness/directives.rs): reading each directive, and rejecting the malformed and repeated ones.
- [`fixtures.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-ui-tests/tests/harness/fixtures.rs): discovery, and the no-expansion marker.
- [`normalize.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-ui-tests/tests/harness/normalize.rs): the rewrites, the dropped lines and flags, and the spine collapse.
- [`options.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-ui-tests/tests/harness/options.rs): option and filter parsing, the thread modes, and the rejected values.
- [`passes.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-ui-tests/tests/harness/passes.rs): the header, status, expand status, timeout, and pass-through checks, the pass-through's blocks in any order, and the JSON reduction.
- [`paths.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-ui-tests/tests/harness/paths.rs): the upward search for the built front-end.
- [`snapshot.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-ui-tests/tests/harness/snapshot.rs): a missing snapshot, blessing, and the line diff.
- [`tool_env.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-ui-tests/tests/harness/tool_env.rs): the tool passes' `RUSTFLAGS` in each thread mode, beside a fixture's own.

## Source

- [`crates/cargo-cgp-ui-tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-ui-tests):
  the harness: `tests/ui.rs` and the `src/` modules `suite`, `options`, `paths`, `fixtures`,
  `directives`, `harness`, `passes`, `runner`, `aux`, `normalize`, `snapshot`, `blocks`, and
  `cgp_code`.
