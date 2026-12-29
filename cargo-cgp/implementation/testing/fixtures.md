# UI fixtures

A UI fixture is an example CGP program whose output under the real tool is committed beside it. This
document holds what the author of a fixture needs, and [The UI harness](harness.md) covers how the
suite runs one.

## The snapshots

Each fixture `<name>.rs` under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui) has three committed
snapshots:

- **`<name>.cgp.stderr`:** the tool's output.
- **`<name>.rust.stderr`:** what plain `cargo check` prints for the same program.
- **`<name>.expand.rs`:** the Rust that the fixture's macros generate.

A fixture that compiles has two empty `.stderr` files and still an `.expand.rs`. A fixture that
declares `//@json` has a fourth snapshot, `<name>.cgp.json`.

The difference between the two `.stderr` files is the tool's work, because both come from the
compiler's own renderer for terminal output. It includes the effect of the driver's `--verbose`, as
well as its rewrites. Both runs use the pinned nightly and so [the same trait
solver](../driver/flags.md#choosing-the-trait-solver).

## Directories

**The fixtures live in one directory for each error class,** so a fixture moves only when its class
changes, never when its message improves:

- **`checks/`, `hidden/`, `lowering/`, `wiring/`, and `data/`** follow the
  [error catalog](../../../cgp/errors/README.md), each with one directory for each class document.
- **`uncataloged/<class>/`** holds mistakes that the catalog lacks.
- **`ok/`** holds programs that compile.
- **`pass-through/`** holds plain Rust errors that the tool must leave alone.
- **`robustness/`** holds how the tool degrades when the compilation fails under it. The unit
  tests of `cargo-cgp-emitter` pin a panic of the tool's own instead
  ([Contained panics](../emitter/containment.md)).

Every fixture name is unique across the tree. `cgp`'s own tests leave the compile failures after
macro expansion to this suite, so these fixtures are the maintained copy.

## Directives

A fixture tells the harness what to do through **directives**, line comments that start with `//@`:

| Directive | Meaning |
| --- | --- |
| `//@quality: <value>` | How well the tool presents the error: `acceptable` when it leads with the cause, `usability` when the cause is present but buried, `hidden` when the cause is absent, and `local` for a [local mistake](https://github.com/contextgeneric/cargo-cgp/blob/main/AGENTS.md#what-the-tool-is-for) whose message stays as it is |
| `//@codes: <codes>` | The exact `[CGP-Exxx]` codes in the tool's output, or `none` |
| `//@aux-build: <crate>` | An [auxiliary crate](harness.md#auxiliary-crates) that the fixture depends on |
| `//@json` | Also pin the JSON messages |
| `//@env: <KEY>=<VALUE>` | A variable for the tool's runs, which a `robustness/` fixture uses to crash the compiler on purpose |
| `//@rewrites-falsely: <reason>` | A `pass-through/` fixture whose output still differs from rustc's |
| `//@varies-under-threads: <reason>` | the output varies in a [parallel run](harness.md#parallel-runs), as rustc's own does |

Every error fixture declares its quality and its codes, apart from those under `pass-through/` and
`robustness/`. The quality is a field and not a directory, so improving a message does not move its
fixture.

The qualities `usability` and `hidden` mark what is still open: a semantic error, a mistake in a
wiring table that is hard to read, or a fault of the tool. A local mistake that the tool words well
stays `acceptable`.

A misspelled directive would do nothing without a warning, so the harness stops on each of these:

- **An unknown name.**
- **A known name in another comment form,** such as `// @json`. A commented-out wiring entry with an
  `@`-path is still allowed.
- **A missing or invalid value.**
- **A second `codes`, `quality`, `rewrites-falsely`, or `varies-under-threads`.**

## Running and blessing

The harness takes its arguments after `--test ui`, so they do not reach the crate's other tests:

```sh
cargo test                                                   # everything
cargo test -p cargo-cgp-ui-tests                             # only the suite
cargo test -p cargo-cgp-ui-tests --test ui -- wiring/        # fixtures whose path contains "wiring/"
cargo test -p cargo-cgp-ui-tests --test ui -- --bless        # rewrite the snapshots
cargo test -p cargo-cgp-ui-tests --test ui -- -j 4           # at most 4 fixtures at once
cargo test -p cargo-cgp-ui-tests --test ui -- --threads 8    # the tool's front end on 8 threads
cargo test -p cargo-cgp-ui-tests --test ui -- --threads default --iterations 3  # rustc's default, 3 runs
cargo test -p cargo-cgp-ui-tests --test ui -- --timeout 120  # kill a command after 2 minutes
cargo test -q -p cargo-cgp-ui-tests --test ui -- --list      # every fixture, its quality and codes
cargo test -q -p cargo-cgp-ui-tests --test ui -- --print foo # raw output of each pass, with its status
```

Set `CARGO_INCREMENTAL=0` for a run of the whole suite and for every bless, since [the snapshots are
made with it](harness.md#toolchain-and-determinism).

A mismatch prints a line diff for each failed pass. A missing snapshot is a mismatch and not an
empty snapshot, so a deleted one cannot pass unnoticed. Results print as each fixture finishes, so
their order varies.

### Reading a bless diff

Each snapshot changes for its own reasons:

- **`.cgp.stderr`:** the tool's diagnostics changed.
- **`.rust.stderr`:** the toolchain changed, or the fixture's lines moved.
- **`.expand.rs`:** a CGP macro's expansion changed, or the resugaring did.

**Tell a change of behavior from two other causes before you bless a diff.** Never bless a diff
whose *content* changed without explaining it first:

- **Moved lines.** An edit of a fixture's `//!` header moves every line below it. The `.stderr`
  files then fill with `--> src/main.rs:N:N` changes, and a wider line number shifts a block's
  gutter by a column. To see the rest, remove line numbers and gutter padding from the old and new
  snapshots, and compare what remains. Re-bless in the same change that edits the header, or a
  regression hides among the mismatches.
- **A fixture that no longer tests what it claims,** such as one whose `//@aux-build:` was removed.

## Tests

- [The harness's passes and checks](harness.md#three-passes-per-fixture), which every fixture goes
  through.

## Source

- [`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui): the fixtures.
- [`crates/cargo-cgp-ui-tests/src/directives.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-ui-tests/src/directives.rs):
  the directives.
