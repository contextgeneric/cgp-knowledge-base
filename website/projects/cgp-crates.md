# The `cgp-crates` project in the Projects section

The public section for the six backend crates, which connect CGP's errors and logs to common Rust
libraries. It has nine pages: an overview with the setup for `anyhow` and `tracing`, a page for each
of the two families, and a page for each crate.

- **Planned URL** — `https://contextgeneric.dev/docs/projects/cgp-crates/`
- **Ports** — [projects/error/](../../projects/error/README.md) and
  [projects/log/](../../projects/log/README.md)
- **Repository** — [`cgp-crates`](https://github.com/contextgeneric/cgp-crates), under
  `crates/error/` and `crates/log/` on `main`
- **Status** — Draft: no page written

## The readers

Two readers come here, and the first is by far the more common, by the author's account:

- **A developer who wants errors and logs to work** arrives from a tutorial or from *Modular error
  handling*. The overview answers in one screen: two dependencies, two wiring entries, a function,
  and what it prints.
- **A developer who uses another library,** such as `eyre` or `slog`, arrives by its name. The
  crate's page answers alone, without the pages above it.

The section is the one place on the site that shows all six libraries, by the rule on [default
backends](../../communication-strategy/messaging.md#default-backends). The two concept pages on
errors and on logging show a second library, because the choice is their subject. Every other page
uses `anyhow` and `tracing`, and links here for the rest.

## The pages

The nine pages stand in two directories below the overview. The pages for `anyhow` and `tracing`
come first in each, and are written first:

| Page | File | Internal source |
| --- | --- | --- |
| Overview | `index.md` | the READMEs of both families |
| Error backends | `error-backends/index.md` | [architecture.md](../../projects/error/architecture.md) and [choosing a backend](../../projects/error/guides/choosing-a-backend.md) |
| `cgp-error-anyhow` | `error-backends/cgp-error-anyhow.md` | [its README](../../projects/error/cgp-error-anyhow/README.md) and reference |
| `cgp-error-eyre` | `error-backends/cgp-error-eyre.md` | [its README](../../projects/error/cgp-error-eyre/README.md) and reference |
| `cgp-error-std` | `error-backends/cgp-error-std.md` | [its README](../../projects/error/cgp-error-std/README.md) and reference |
| Logging backends | `logging-backends/index.md` | [architecture.md](../../projects/log/architecture.md) and [choosing a backend](../../projects/log/guides/choosing-a-backend.md) |
| `cgp-log-tracing` | `logging-backends/cgp-log-tracing.md` | [its README](../../projects/log/cgp-log-tracing/README.md) and reference |
| `cgp-log-log` | `logging-backends/cgp-log-log.md` | [its README](../../projects/log/cgp-log-log/README.md) and reference |
| `cgp-log-slog` | `logging-backends/cgp-log-slog.md` | [its README](../../projects/log/cgp-log-slog/README.md) and reference |

### The overview

1. **The setup:** `parse_port` on a context `App`, with the dependencies, the two entries after
   `namespace DefaultNamespace;`, the subscriber in `main`, and the output. Code comes within about
   100 words.
2. **What a backend is:** a crate that an application adds beside `cgp`, and that `cgp` itself does
   not depend on. The function that raises and logs names none of them.
3. **The crates:** a table with the library, the crate, and the wiring entry of each of the six.
4. **Where the ideas are explained:** the concept pages *Modular error handling* and *Modular
   logging*, and the two groups of the reference.

### The two family pages

Each has the form of a [group page](../writing-guides/reference.md#the-group-page) of the reference.
It holds what its three crates share, so that the crate pages stay short:

- **Error backends:**
  - **Which backend to use:** `anyhow` unless the application already uses another, `eyre` for its
    report handlers, and the boxed standard error for a library or `no_std`. An application whose
    errors form a closed set is often better served by its own enum, without a backend.
  - **What the one entry covers:** standard errors and the messages of `#[handle_error]`.
  - **Another source type:** the table that routes a `String`, a type with only `Debug`, and a
    borrowed detail to a provider, with the wiring per type.
  - **Wiring mistakes:** a `String` sent to the raise provider, two backends in one context, and a
    borrowed detail, from [debugging](../../projects/error/guides/debugging.md), each with its
    program and the output of `cargo cgp check`. The other mistakes belong to the compile-errors
    page.
- **Logging backends:**
  - **Which backend to use:** the one for the library that the application already has, and
    `tracing` otherwise.
  - **What the one entry covers:** the filter, both loggers, and an empty set of common fields, with
    the form that takes a provider of the fields.
  - **Turning off a level:** the wiring by paths, and why it cannot stand beside the one entry.
  - **When the logger has to check again:** the parameter `RECHECK`, in a few sentences.
  - **Reading the log in a test:** a logger that writes into a field, and the trap with a capturing
    subscriber under `tracing`.

### A crate page

A crate page has one form, so that a reader of one can use another:

1. **Summary:** the library that the crate connects, and a link to the family page.
2. **The dependency and the wiring entry.**
3. **A function and what it prints,** from the crate's README, whose example is a doctest.
4. **What is particular to the library:**
   - `anyhow`: what `{}`, `{:#}`, and `downcast_ref` show.
   - `eyre`: the report handler that the crate installs, the `Location:` section, and `set_hook` at
     the start of `main`.
   - The standard error: the chain through `source()`, and when `{:#}` prints all of it.
   - `tracing`: the filters of a subscriber, and that a rejected call evaluates no field.
   - `log`: the maximum level and the logger's `enabled`, and the fields as key-values, which
     `env_logger` prints with its feature `kv`.
   - `slog`: the logger in a field of the context, the getter for functions without a receiver, and
     that the filter knows only the compile-time level.
5. **The providers:** a table with each public item, and one line on it. An item gets a page of its
   own later, if readers ask for one. The helpers that a crate publishes for its tests stay out.

Each page names Context-Generic Programming in its opening, as every page does.

## What stays out

- **An architecture page.** The family pages say what a user needs of the design. The dispatch on
  kinds, the callsite map, and the level traits are for maintainers, and stay in this base.
- **A limitations page.** The crates are small, and a limit stands beside the form that it limits.
  One claim is unverified, that `cgp-error-anyhow` and `cgp-error-std` build for a target without
  `std`. The pages say only that the crates declare `no_std`.
- **The workflow for contributors,** such as testing against a local change to the crates.

## Prerequisites

The code needs no change. Two things come before a page:

- **A quoted run in the records.** Only
  [cgp-error-anyhow](../../projects/error/cgp-error-anyhow/README.md#what-it-provides) has a program
  with its output. The records of the other five need the example of the crate's README with what it
  prints, such as the eyre report with its `Location:` section, and the boxed error with `{}` and
  with `{:#}`.
- **The release of the crates.** The dependency on each page names a version on crates.io, which the
  crates get with `cgp` 0.9.0. Until then the pages stand on the website's `v0.9.0` branch.

## Links into the section

- **The concept pages** *Modular error handling* and *Modular logging* link the overview, and name
  the other backends in the section on the choice.
- **The tutorial on errors and logging** ends with the one link for another backend.
- **The groups** *Error handling* and *Logging* of the reference link their family page.
- **The index of the Projects section** names these crates as the ones that any application can use,
  apart from the experiments.

No post presents the crates, so none gets a notice.

## Maintaining it

The crates of a family are near copies of one design, so a change to one usually reaches all three.
Revise the crate pages of a family together, and keep what they share on the family page. A new
backend gets a page and a row in the tables of its family and of the overview.
