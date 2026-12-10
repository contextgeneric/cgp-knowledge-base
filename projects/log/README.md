# The CGP logging backends

The logging backends are three crates, `cgp-log-tracing`, `cgp-log-log`, and `cgp-log-slog`, that
each send a CGP context's log calls to one Rust logging library. Generic code logs through the
magic macros of [`#[handle_log]`](../../cgp/reference/attributes/handle_log.md), which call
[`CanFilterLog` and `CanLog`](../../cgp/reference/components/can_log.md); a backend is what a
context wires to make those calls reach a library.

- **Repository**: <https://github.com/contextgeneric/cgp-crates>, under
  [`crates/log/`](https://github.com/contextgeneric/cgp-crates/tree/main/crates/log)
- **Local checkout**: `../cgp-crates/crates/log`, per
  [sibling-projects.md](../../sibling-projects.md)
- **Branch documented**: `main`
- **Crates**: `cgp-log-tracing`, `cgp-log-log`, and `cgp-log-slog`, all at 0.1.0
- **Tracks**: `cgp` 0.9.0
- **Status**: Complete for what the design covers; each crate has unit and integration tests, and
  `cgp-log-tracing` also has end-to-end tests under `tracing-subscriber`

## What they are

The crates live in the `cgp-crates` repository, which holds CGP's standalone crates in one Cargo
workspace with a directory per family. An application adds the backend for the library it uses as a
separate dependency, and the `cgp` crate depends on none of them or their libraries. The components
they implement, the level types, the log call's detail types, and the providers that need no
library, `IgnoreLog`, `EnableLog`, and `NoCommonLogFields`, belong to `cgp-log` and are documented
under [cgp/](../../cgp/README.md), from the [`CanLog`](../../cgp/reference/components/can_log.md)
reference to the [log providers](../../cgp/reference/providers/log_providers.md); these documents
cover only what the three crates add.

The three crates share one design, set out in [architecture.md](architecture.md). Each exports one
provider that a context wires for both logging components, and a public trait that maps the level
types to its library's level:

| Crate | Library | Provider | Level trait | Filter checks | Logger handle |
|---|---|---|---|---|---|
| [`cgp-log-tracing`](cgp-log-tracing/README.md) | `tracing` | `LogToTracing` | `AsTracingLevel` | the level filters and the callsite's cached interest, then the subscriber | the current dispatcher |
| [`cgp-log-log`](cgp-log-log/README.md) | `log` | `LogToLog` | `AsLogLevel` | the maximum levels, then the logger's `enabled` | the global logger |
| [`cgp-log-slog`](cgp-log-slog/README.md) | `slog` | `LogToSlog` | `AsSlogLevel` | the compile-time maximum level | the context's `HasSlogLogger`, or `HasGlobalSlogLogger` without a receiver |

No project in the ecosystem wires a logging backend yet, so their only users are their tests.

## Which revision these documents describe

These documents describe the crates on `cgp-crates`' `main` branch, built against `cgp` 0.9.0, per
the base's [rule on versions](../../AGENTS.md#document-official-versions). Source links point at
`main`, which is the branch [sibling-projects.md](../../sibling-projects.md) records for this
project.

## Building and testing

The crates are members of the `cgp-crates` workspace: stable Rust 1.89 or later, the 2024 edition,
and the nightly that the workspace's `rust-toolchain.toml` pins for rustfmt. Each depends on the
`cgp` facade, since the magic macros and the components come through it. The workspace's CI runs
rustfmt, Clippy with warnings denied, the tests, the docs with warnings denied, and a check on Rust
1.89; the repository's README lists the commands. Each crate's README shows its wiring as a doctest,
which the test run compiles and runs.

Each crate keeps its tests in its own `tests/` directory, grouped into a unit-test crate and an
integration-test crate, with a test binary of its own for a check that needs a library's global state
to itself. End-to-end tests that run a backend under its library's real implementations sit in
unpublished crates under `crates/tests/`, so a backend crate does not depend on them even as a
dev-dependency. Each crate's `testing.md` says what its tests pin.

## Confirmed gaps

The crates have no open defects. Two repository-wide items remain:

- **End-to-end tests for `log` and `slog`.** Only `cgp-log-tracing` runs under its library's real
  implementations; the `log` and `slog` backends' tests use a capturing logger and capturing drains.
- **Undocumented library interfaces.** `cgp-log-tracing` builds its events through `tracing-core`'s
  hidden `FieldSet::value_set_all`, and `cgp-log-slog` builds `RecordStatic` and `RecordLocation`
  through their hidden public fields and reads `slog`'s hidden `__slog_static_max_level`, so a minor
  release of either library could break them.

Each crate's own `issues.md` lists what is specific to it.

## The catalog

The section follows the [project shape](../writing-guide.md#the-shape-of-a-project-section), with one
subdirectory per crate. The three crates share their roles, so the design and the guide are shared at
the project level, and each crate carries a single `reference.md` in place of a `reference/`
directory.

- [architecture.md](architecture.md): the shared design: the two roles, the trusted logger and
  `RECHECK`, the level traits, the common fields, how each library's handle is reached, and how each
  value kind is recorded.
- [guides/](guides/README.md): choosing a backend and the wiring forms.
- [cgp-log-tracing/](cgp-log-tracing/README.md): `tracing`, with a callsite per log site.
- [cgp-log-log/](cgp-log-log/README.md): the `log` crate's global logger.
- [cgp-log-slog/](cgp-log-slog/README.md): a `slog::Logger` the context holds.

## Public material derived from these documents

These documents feed the crates' own READMEs, which are also their rustdoc front pages, and the
`/cgp` skill's logging-backends reference.
