# The CGP error backends

The error backends are three small crates, `cgp-error-anyhow`, `cgp-error-eyre`, and
`cgp-error-std`, that each fix a CGP context's abstract error type to one concrete type and supply
the providers that raise errors into it and add detail to it. Generic code is written against
`HasErrorType`, `CanRaiseError`, and `CanWrapError`; a backend is what a context wires to make those
traits concrete.

- **Repository**: <https://github.com/contextgeneric/cgp-crates>, under
  [`crates/error/`](https://github.com/contextgeneric/cgp-crates/tree/main/crates/error)
- **Local checkout**: `../cgp-crates/crates/error`, per
  [sibling-projects.md](../../sibling-projects.md)
- **Branch documented**: `main`
- **Crates**: `cgp-error-anyhow`, `cgp-error-eyre`, and `cgp-error-std`, all at 0.8.0
- **Tracks**: `cgp` 0.9.0
- **Status**: Small and complete for what they cover; tested by each crate's own tests and by the
  unpublished `cgp-error-tests`

## What they are

The crates live in the `cgp-crates` repository, beside the logging backends, and are not part of the
`cgp` crate: an application adds the one it wants as a separate dependency, and nothing in `cgp`
depends on them. So they are documented
here as a project of their own rather than under [cgp/](../../cgp/README.md), which documents the
traits they implement. The traits, the in-tree generic providers such as `RaiseFrom` and
`DebugError`, and the idea of treating the error type as a wiring decision all belong to
[modular error handling](../../cgp/concepts/modular-error-handling.md) and the
[error providers reference](../../cgp/reference/providers/error_providers.md); these documents cover
only what the three crates add.

The three crates share one design, set out in [architecture.md](architecture.md). Each exports a
provider that sets the error type, a provider that raises a standard error without formatting it
and a formatted message of `#[handle_error]` as its text, and two providers that format any `Debug`
or `Display` value into a message, where the last three also wrap a detail onto an existing error.
Each also exports an aggregate provider that wires the type provider and the raise provider to every
error component under `@cgp.core.error`, so a context in `DefaultNamespace` wires a backend in one
entry, as `@cgp.core.error: UseAnyhowError`:

| Crate | Error type | Aggregate | Type provider | Raise | Format with `{:?}` | Format with `{}` | `no_std` |
|---|---|---|---|---|---|---|---|
| [`cgp-error-anyhow`](cgp-error-anyhow/README.md) | `anyhow::Error` | `UseAnyhowError` | `UseAnyhowErrorType` | `RaiseAnyhowError` | `DebugAnyhowError` | `DisplayAnyhowError` | yes |
| [`cgp-error-eyre`](cgp-error-eyre/README.md) | `eyre::Report` | `UseEyreError` | `UseEyreErrorType` | `RaiseEyreError` | `DebugEyreError` | `DisplayEyreError` | no |
| [`cgp-error-std`](cgp-error-std/README.md) | `Box<dyn core::error::Error + Send + Sync>` | `UseBoxedStdError` | `UseBoxedStdErrorType` | `RaiseBoxedStdError` | `DebugBoxedStdError` | `DisplayBoxedStdError` | yes |

`cgp-error-anyhow` is the one the ecosystem uses: [hypershell](../hypershell/README.md), the
[cgp-serde](../cgp-serde/README.md) tests, and the [cgp-examples](../cgp-examples/README.md)
`builder` crate all wire it, as do the front-end of [`cargo-cgp`](../../cargo-cgp/README.md) and
three worked examples. No project in the ecosystem wires
`cgp-error-eyre` or `cgp-error-std`, so their only users are the tests.

## Which revision these documents describe

These documents describe the crates on the `cgp-crates` repository's `main` branch, per the base's
[rule on versions](../../AGENTS.md#document-official-versions). Source links point at `main`, which
is the branch [sibling-projects.md](../../sibling-projects.md) records for this project.

## Building and testing

The crates are members of the `cgp-crates` workspace, so they build with it: stable Rust 1.89 or
later, the 2024 edition, and the toolchain pinned in the workspace's `rust-toolchain.toml`. Each
depends on the `cgp` facade, as an application does, so the example in each crate's README runs as
the crate's doctest and stays the only copy of its example. Each crate's own tests live in its
`tests/` directory, and the tests that run all three backends side by side live in the unpublished
`crates/tests/cgp-error-tests`. Each crate's `testing.md` says what they pin. CI runs them with the
rest of the workspace, and checks each backend in a build of its own.

These documents were verified against the `cgp-crates` source on `main` at commit `368dedb`, with
`rustc` 1.98.1, built against the `cgp` change that adds the error components with a context, and
every command of the repository's CI passes: rustfmt, Clippy with `-D warnings`, the tests with each
README's two doctests, each backend alone, the docs, and the check on Rust 1.89. One claim could not
be checked by building: that `cgp-error-anyhow` and `cgp-error-std` compile for a target without
`std`, because no such target was installed. The `no_std` column above therefore rests on the
crates' source and on anyhow declaring itself `no_std`, and the repository's CI does not build any
crate for a bare-metal target either.

## Confirmed gaps

The crates have no open defects. One repository-wide housekeeping item remains:

- **No bare-metal build.** Nothing builds `cgp-error-anyhow` or `cgp-error-std` for a target without
  `std`, so their `no_std` status is not checked in CI.

Each crate's own `issues.md` lists what is specific to it.

## The catalog

The section follows the [project shape](../writing-guide.md#the-shape-of-a-project-section), with one
subdirectory per crate. Because the three crates are near copies of each other, the design and the
guides are shared at the project level rather than repeated in each crate, and each crate carries a
single `reference.md` in place of a `reference/` directory.

- [architecture.md](architecture.md): the shared design: the four roles and the aggregate, how each
  maps onto the error components, the raise role's kind dispatch, what a backend adds over the
  generic providers, the `Send + Sync + 'static` bounds, the namespace paths the components register
  under, and the feature and `no_std` facts.
- [guides/](guides/README.md): choosing a backend and routing each source type, and debugging the
  wiring mistakes a backend invites.
- [cgp-error-anyhow/](cgp-error-anyhow/README.md): `anyhow::Error` as the context's error.
- [cgp-error-eyre/](cgp-error-eyre/README.md): `eyre::Report` as the context's error.
- [cgp-error-std/](cgp-error-std/README.md): a boxed standard error, with the `StringError` and
  `WrapError` types.

## Public material derived from these documents

These documents feed the crates' own READMEs, which are also their rustdoc front pages on docs.rs,
the `/cgp` skill's
[error backends](https://github.com/contextgeneric/cgp-skills/blob/main/cgp/references/error-backends.md)
reference, and the website pages that name the backends: the modular-error-handling concept page,
and the reference pages for `CanRaiseError`, `CanWrapError`, `HasErrorType`, and the error
providers. The website records for those pages are in
[website/pages/reference.md](../../website/pages/reference.md). It also feeds the index of the
planned [error backends project section](../../website/projects/error-backends.md).
