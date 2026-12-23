# UI fixtures

A UI fixture is an example CGP program whose output under the real tool is committed beside it.
This document holds what the author of a fixture needs, and [The UI harness](harness.md) covers how
the suite runs it.

## The snapshots

Each fixture `<name>.rs` under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui) has three committed
siblings: `<name>.cgp.stderr`, the tool's output; `<name>.rust.stderr`, what plain `cargo check`
prints, the "before" to the tool's "after"; and `<name>.expand.rs`, the Rust the fixture's macros
generate. A fixture that compiles has two empty `.stderr` files and still an `.expand.rs`.

The diff between the two `.stderr` files is the tool's work, because the driver renders through the
compiler's own human emitter, so both come out of the same renderer. Their difference includes the
driver's choice of solver and its `--verbose`, not only its rewrites.

**The fixtures live in one directory per error class**, so a fixture moves only when its class
changes, never when its message improves. The directories mirror the
[error catalog](../../../cgp/errors/README.md): `checks/`, `hidden/`, `lowering/`, `wiring/`, and
`data/`, each with one directory per class document, and `uncataloged/<class>/` for mistakes the
catalog lacks. Three directories hold fixtures outside any class: `ok/` for programs that compile,
`pass-through/` for plain Rust errors the tool must leave alone, and `robustness/` for how the tool
degrades when the compilation fails under it. The driver's unit tests pin a panic in its own emitter
instead ([Contained panics](../emitter/containment.md)). Every fixture name is
unique across the tree. `cgp`'s own tests leave post-codegen compile failures to this suite, so
these fixtures are the maintained copy.

**How well the tool presents a fixture's error is a header field, not a directory.** Every error
fixture declares `//@quality: acceptable` (the tool leads with the cause), `usability` (the cause is
present but buried), or `hidden` (the cause is absent), and `//@codes: …` lists the exact
`[CGP-Exxx]` codes its output carries (`none` for an uncoded one). `--list` prints every fixture
with both.

## Directives

A fixture states what the harness must do through **directives**: line comments starting with `//@`.
The seven are `//@aux-build: <crate>`, `//@rewrites-falsely: <reason>`,
`//@varies-under-threads: <reason>` (see [parallel runs](harness.md#parallel-runs)), `//@json`,
`//@env: <KEY>=<VALUE>` (which a `robustness/` fixture uses to crash the compiler on purpose),
`//@quality:`, and `//@codes:`. A misspelled directive would silently do nothing, so the parser
rejects an unknown name, a known name in another comment form such as `// @json`, and a second
`//@codes:`, `//@quality:`, `//@rewrites-falsely:`, or `//@varies-under-threads:`. Commented-out
`@`-path wiring stays legal.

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

A mismatch prints a line diff per failed pass. A missing snapshot is a mismatch, not an empty
snapshot, so deleting one cannot pass unnoticed. Results print as each fixture finishes, so they
come in completion order.

The three snapshots move for different reasons, which makes a diff informative: `.cgp.stderr` when
the tool's diagnostics change, `.rust.stderr` on a toolchain bump or a shift in the fixture's lines,
and `.expand.rs` when a CGP macro's expansion or the resugaring changes.

**Reading a bless diff means telling three causes apart, and two are not about behavior.** Editing a
fixture's `//!` header moves every line below it, so the `.stderr` files fill with
`--> src/main.rs:N:N` changes, and a widened line number shifts a block's gutter by a column. To see
past that, normalize line numbers and gutter padding out of the old and new snapshots and diff what
remains. Re-bless in the same change that edits a header, or a regression hides among the
mismatches. The third cause is a fixture that has stopped testing what it claims, as with a disabled
`//@aux-build:`. A diff whose *content* changes is never blessed without explaining it first.

## Tests

- [The harness's checks](harness.md#three-passes-per-fixture) over every fixture.

## Source

- [`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui): the fixture tree.
