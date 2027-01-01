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
  end-to-end tests under its library's real implementations: `tracing-subscriber`, `env_logger`, and
  `slog-term`

## What they are

The crates live in the `cgp-crates` repository, which holds CGP's standalone crates in one Cargo
workspace with a directory per family. An application adds the backend for the library it uses as a
separate dependency, and the `cgp` crate depends on none of them or their libraries.

These documents cover only what the three crates add. `cgp-log` and `cgp-log-extra` hold what the
crates implement and build on: the components, the level types, and the log event and its parts.
They also hold the four providers that work without a library, `IgnoreLog`, `EnableLog`,
`NoCommonLogFields`, and `LogWithoutContext`. [cgp/](../../cgp/README.md) documents them, from the
[`CanLog`](../../cgp/reference/components/can_log.md) reference to the [log
providers](../../cgp/reference/providers/log_providers.md).

The three crates share one design, set out in [architecture.md](architecture.md). Each exports one
provider that a context wires as its log filter and both of its loggers, an aggregate provider that
wires that provider and the common fields at `@cgp.core.log` in one entry, and a public trait that
maps the level types to its library's level:

| Crate | Library | Provider | Aggregate provider | Level trait | Filter checks | Logger handle |
|---|---|---|---|---|---|---|
| [`cgp-log-tracing`](cgp-log-tracing/README.md) | `tracing` | `LogToTracing` | `LogToTracingComponents` | `AsTracingLevel` | the level filters and the callsite's cached interest, then the subscriber | the current dispatcher |
| [`cgp-log-log`](cgp-log-log/README.md) | `log` | `LogToLog` | `LogToLogComponents` | `AsLogLevel` | the maximum levels, then the logger's `enabled` | the global logger |
| [`cgp-log-slog`](cgp-log-slog/README.md) | `slog` | `LogToSlog` | `LogToSlogComponents` | `AsSlogLevel` | the compile-time maximum level | the context's `HasSlogLogger`, or `HasGlobalSlogLogger` without a receiver |

The ecosystem's projects do not wire a logging backend yet, so the crates' tests are their only users.

## Which revision these documents describe

These documents describe the crates on `cgp-crates`' `main` branch, built against `cgp` 0.9.0, per
the base's [rule on versions](../../AGENTS.md#document-official-versions). Source links point at
`main`, which is the branch [sibling-projects.md](../../sibling-projects.md) records for this
project.

## Building and testing

The crates are members of the `cgp-crates` workspace: stable Rust 1.89 or later, the 2024 edition,
and the nightly that the workspace's `rust-toolchain.toml` pins for rustfmt. Each depends on the
`cgp` facade, since the magic macros and the components come through it. The workspace's CI runs
rustfmt, Clippy with warnings denied, the tests, a check of each backend in a build of its own, the
docs with warnings denied, and a check on Rust 1.89; the repository's README lists the commands. A
workspace build takes a feature such as `cgp`'s `alloc` from any backend, so only the build of each
backend alone catches a feature that its own manifest lacks. Each crate's README shows its wiring as
a doctest, which the test run compiles and runs.

Each crate keeps its tests in its own `tests/` directory, grouped into a unit-test crate and an
integration-test crate, with a test binary of its own for a check that needs a library's global state
to itself. End-to-end tests that run a backend under its library's real implementations sit in
unpublished crates under `crates/tests/`, so a backend crate does not depend on them even as a
dev-dependency. Each crate's `testing.md` says what its tests pin.

## Confirmed gaps

The crates lack open defects. One repository-wide item remains:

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

- [architecture.md](architecture.md): the shared design: the two roles, the aggregate providers, the
  trusted logger and `RECHECK`, the level traits, the common fields, how each library's handle is
  reached, and how each value kind is recorded.
- [guides/](guides/README.md): choosing a backend and the wiring forms.
- [cgp-log-tracing/](cgp-log-tracing/README.md): `tracing`, with a callsite per log site.
- [cgp-log-log/](cgp-log-log/README.md): the `log` crate's global logger.
- [cgp-log-slog/](cgp-log-slog/README.md): a `slog::Logger` the context holds.

## Public material derived from these documents

These documents feed the crates' own READMEs, which are also their rustdoc front pages, and the
`/cgp` skill's
[logging backends](https://github.com/contextgeneric/cgp-skills/blob/main/cgp/references/log-backends.md)
reference, and the overview and the page on the logging backends of the planned
[`cgp-crates` project section](../../website/projects/cgp-crates.md).
