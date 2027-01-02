# Tooling

The Tooling section documents the programs a reader runs beside the `cgp` library: an index, and one
category per tool, today the nine pages of `cargo-cgp`.

- **URL:** <https://contextgeneric.dev/docs/tooling/>, with the tool's pages at
  <https://contextgeneric.dev/docs/tooling/cargo-cgp/>
- **Source:** [docs/tooling/](https://github.com/contextgeneric/contextgeneric.dev/tree/main/docs/tooling)
- **Written from:** [cargo-cgp/reference/](../../cargo-cgp/reference/README.md),
  [cargo-cgp/error-code.md](../../cargo-cgp/error-code.md), and, for the errors that pass through,
  [cargo-cgp/issues/usability.md](../../cargo-cgp/issues/usability.md)
- **Status:** Current, written against `cargo-cgp` v0.2.0
- **How it was made:** written by an agent, level one of the four in
  [ai-disclosure.md](../../communication-strategy/ai-disclosure.md), with every quoted output
  produced by running the tool

## The pages' job

A tooling page helps a reader run a program on their own machine. Its behavior depends on the
reader's toolchain, installer, and version, so the same command can give different results, and the
interesting failures happen before the tool does anything. Its claims also go stale on their own,
when the tool ships.

The pages state the tool's limits in full, as their row of the [tone
table](../../communication-strategy/messaging.md#tone-and-costs-by-surface) asks, because they say
what the tool does.

**The index** says that the tools are optional, gives each tool a short section that links its main
pages, and says that more tooling will be added. It leaves out the tag line.

A tool's category has these pages, in the reader's order:

- **Overview:** why the tool exists before how to run it, shown on one mistake as the reader would
  meet it without the tool and as the tool presents it. The mistake is one whose raw output leaves
  the cause out, rather than burying it: an unchecked call to `area` on a `Rectangle` without
  `height`. The page says what the tool costs and does not do.
- **Installation:** a table from what the reader has to the path they take, the reader no path fits
  included, then one section per path. It states the tool's version, the platforms, and the CGP
  version, and holds `setup` and `update`.
- **One page per reading command,** `check` and `expand`: the command, an example on code the reader
  can paste, and where the command stops being the right tool.
- **Reading the output:** every shape the output takes, and the classes that still arrive as the
  compiler wrote them.
- **Editor integration:** the check in an editor's on-save diagnostics, for one editor and language
  server at a time. It says how the setting was verified, what the switch changes, and that an
  untried editor is untried.
- **Troubleshooting:** an index from the distinctive fragment of a message to its section, then one
  section per failure, quoting the exact text, ordered by how often a reader meets it.
- **Error codes:** every code under a heading of its own, in the order of the numbers. An entry has
  the message, the meaning, the fix, and a link to the page that explains its class, usually a
  section of the [compile-errors page](compile-errors.md). That page starts from the mistake, and
  this one from what the tool printed, so each links the other.
- **Command reference:** every command, option, environment variable, file, and exit status.

## What to keep

- **Quote real output, never remembered output,** from exactly the program the page shows. A reader
  compares it with their screen character by character.
- **Write against the official release the site ships with,** as already out. Output that names a
  pre-release is quoted with the official version, under the [rule on
  versions](../../AGENTS.md#document-official-versions). A behavior that no build has yet carries no
  quoted output.
- **State the tool's version on the installation and command pages only.** Elsewhere, copy the
  canonical [`cargo cgp check`
  qualification](../../communication-strategy/vocabulary.md#terms-to-use) unchanged, and never call
  the errors solved or fixed.
- **Say what each command does not do.** The tool is optional, it is not a build tool, and CGP
  compiles on stable Rust without it.
- **Separate the tool's errors from cargo's,** so a reader debugs the right program.
- **Say that only Linux is tested as a whole,** wherever an instruction depends on the platform. CI
  tests the front end on macOS and Windows too, and the driver on Linux alone.
- **Show where to read a fact that depends on the release,** such as the pinned nightly's date,
  rather than its value. The date appears only inside real output.
- **Give an implementation detail only where a reader needs it to fix something,** such as where the
  driver is looked up.
- **Keep tables and short entries for lookup,** and connected prose for what introduces them. An
  error-code entry keeps its heading, anchor, and message form apart from its explanation, which
  says why the requirement fails before it gives the remedy. The anchor is the code in lowercase, as
  `#cgp-e041`, which the v0.8.0 release post links.
- **Keep the URLs.** `cargo-cgp`'s manifest and READMEs, `cgp`'s README, and the agent skill link
  them, so a move updates those in the same change.
- **Keep "no `[CGP-Exxx]` code anywhere" as the test for a passed-through error.** An unmet ordinary
  trait keeps the compiler's headline at a check, while the same mistake reached through a method
  call gets a CGP headline.
- **Mark the switch of context on the reading page.** The programs use `Rectangle`, a value context,
  from the [area calculation](../../examples/area-calculation.md), and that page also uses a
  fieldless `App`, an environmental context.

## Checks

- **Run every command** on the program the page shows, and paste what came back. The programs are in
  the [`example-code` crate](../site.md#the-example-code-crate): the deliberate mistakes as fixtures
  under `tests/compile_fail/cargo_cgp/`, and the programs that compile under `tests/cargo_cgp/`.
- **Produce each failure of the troubleshooting page,** with an empty `RUSTUP_HOME` for the missing
  nightly, a script in place of the driver for a wrong version, and a driver of another release for
  the library that is not found. The name of that library has the hash of the other nightly.
- **Re-run every quoted command at each release,** against the tagged build, together with every
  `cargo cgp check` output the site quotes on other pages.
- **Read the installation page** as someone with only Nix, then only rustup, then neither.
- **Check that the symptom index covers every quoted error,** and that every code the site quotes
  has an entry.
- **Compare the codes** with [error-code.md](../../cargo-cgp/error-code.md), and each message form
  with the snapshots of `cargo-cgp`'s UI tests. `CGP-E061` is reserved, so it has no entry.
- **Search what is said about errors** for "solved", "fixed", and "no longer".
- **Change the tool's [reference](../../cargo-cgp/reference/README.md), these pages, and the [error
  catalog](../../cgp/errors/README.md) together.** A new code gets its heading in the same change.
- **Verify the editor page against the rust-analyzer server.** An LSP client started it with the
  override as its initialization options, saved the check page's program, and printed what the
  server published. With the override, a wrong `check.extraArgs` had no effect, which shows that the
  override drops rust-analyzer's own check options. Its quick-fix menu had the import of a
  `CGP-E041` and the name of a `CGP-E042`, and nothing for a `CGP-E070`. The names of settings and
  commands come from VS Code's and the extension's documentation.

## What is owed

- How VS Code shows the error in its window is unverified, which the editor page says.
- The quotes come from a build of the source at v0.2.0. Once that version is published, compare them
  and the pinned nightly with it, and run the commands that install it: `cargo install` with its
  version, `cargo cgp setup`, and the tagged Nix references.
