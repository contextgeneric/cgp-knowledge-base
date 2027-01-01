# The `cgp-crates` project in the Projects section

The public section for the six backend crates, which connect CGP's errors and logs to common Rust
libraries. It has nine pages: an overview with the setup for `anyhow` and `tracing`, a page for each
of the two families, and a page for each crate.

- **URL** — `https://contextgeneric.dev/docs/projects/cgp-crates/`
- **Ports** — [projects/error/](../../projects/error/README.md) and
  [projects/log/](../../projects/log/README.md)
- **Repository** — [`cgp-crates`](https://github.com/contextgeneric/cgp-crates), under
  `crates/error/` and `crates/log/` on `main`
- **Status** — Current: all nine pages written, checked against `cgp-crates` at `cd131a6`, and
  waiting on the website's `v0.9.0` branch for the release
- **How it was made** — written by an agent from the two project sections; level one of the four in
  [ai-disclosure.md](../../communication-strategy/ai-disclosure.md)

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
come first in each:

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
  - **Wiring mistakes:** a `String` sent to the raise provider, and two backends in one context,
    from [debugging](../../projects/error/guides/debugging.md), each with its program and the first
    line of the output of `cargo cgp check`. The other mistakes belong to the compile-errors page.
  - **Borrowed details:** the section gives the rule without the message, which names no type at a
    call. It does not offer the formatting providers as the wrapper, because they reject the
    messages of `#[handle_error]`.
- **Logging backends:**
  - **Which backend to use:** the one for the library that the application already has, and
    `tracing` otherwise.
  - **What the one entry covers:** the filter, both loggers, and an empty set of common fields, with
    the form that takes a provider of the fields.
  - **Turning off a level:** why its entries cannot stand beside the one entry. The table itself is
    on the group page *Logging* of the reference, which owns it, and this page links it.
  - **When the logger has to check again:** the parameter `RECHECK`, in a few sentences.
  - **Reading the log in a test:** a logger that writes into a field, and the trap with a capturing
    subscriber under `tracing`.

### A crate page

A crate page has one form, so that a reader of one can use another:

1. **Summary:** the library that the crate connects, and a link to the family page.
2. **The dependency and the wiring entry.**
3. **A function and what it prints:** `parse_port` on the error pages, and `serve`, the function of
   the reference's group *Logging*, on the logging pages. Each crate's record holds the run that the
   page quotes.
4. **What is particular to the library:**
   - `anyhow`: what `{}`, `{:#}`, and `downcast_ref` show.
   - `eyre`: the report handler that the crate installs, the `Location:` section, and `set_hook` at
     the start of `main`.
   - The standard error: the chain through `source()`, and when `{:#}` prints all of it.
   - `tracing`: the filters of a subscriber, that a rejected call evaluates no field, and that a
     field named `message` stands beside the message of the line.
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

## The release

The pages wait for the release of the crates. Each page adds its crate with `cargo add`, which takes
the version on crates.io, and the crates get that version with `cgp` 0.9.0. The commands name no
version, since the error crates and the logging crates have numbers of their own.

## Links into the section

- **The concept pages** *Modular error handling* and *Modular logging* link the overview, and name
  the other backends beside the link.
- **The tutorial on errors and logging** ends with the one link for another backend.
- **The groups** *Error handling* and *Logging* of the reference link their family page, and the
  page of the crate that their example uses. *Crates, features, and imports* and the glossary's
  entry *backend* link the section too.
- **The index of the Projects section** names these crates as the ones that any application can use,
  apart from the experiments.

No post presents the crates, so none gets a notice.

## Checking the pages

The pages have no file in the website's `example-code` crate, like those of every project. To check
them, build each page's blocks, in their order, as one program against the checkout of `cgp-crates`,
and compare what it prints with the page. These points failed or surprised in such a run:

- **`slog_term::term_full()`** does not work as the drain of a `Logger` without a `Mutex`, so the
  page uses `PlainSyncDecorator`.
- **The line in eyre's `Location:`** is the line of the page's own block, so it moves with an edit
  of the block.
- **The target in a log line** is the name of the program, which the pages give as `server`.

## Maintaining it

The crates of a family are near copies of one design, so a change to one usually reaches all three.
Revise the crate pages of a family together, and keep what they share on the family page. A new
backend gets a page and a row in the tables of its family and of the overview.
