# Writing the error catalog

This guide holds the rules for writing and revising the class documents of the error catalog, its
table by code, and its document on the codes of `rustc`. The knowledge base's
[AGENTS.md](../../AGENTS.md) holds the rules every document follows, and [the `cgp` writing
guide](../writing-guide.md) the rules for the reference.

## What needs a class

The catalog explains errors to readers, and a class in it does not ask the tool for a message:

- Add a class for a new kind of
  [semantic error](https://github.com/contextgeneric/cargo-cgp/blob/main/AGENTS.md#what-the-tool-is-for),
  which appears only where definitions that each compile by themselves meet.
- Do not add a class or a fixture for a new local mistake, which is wrong inside one definition.
- Document an input that a macro rejects, or a limitation of a macro, with the macro.

## Class documents

A class document describes one kind of failure from real compilations, backed by a fixture:

- Verify a claim against a real compilation, not memory: read the fixture's blessed `.rust.stderr` and
  `.cgp.stderr`, or re-run `cargo cgp check`.
- Check a raw-diagnostic claim on stable `rustc`; the `.rust.stderr` is blessed on the pinned nightly
  and can differ.
- Summarize the kind of error; never paste the verbatim output.
- Record the diagnostic kind, whether the root cause is present, and where it sits, with the raw
  diagnostic.
- Give a class of one mistake these sections: What triggers it, The raw diagnostic, How cargo-cgp
  presents it, and Resolving it.
- Give a class of several mistakes a section for each, which has the trigger, the raw error, the
  tool's message, and the fix together. A table at the top leads from the error on stable Rust to
  the section.
- Add a Related section only for a link that the text has no place for.
- Describe a variant of the failure in the text on its trigger or its output, without a list of
  fixtures. Name a fixture beside the claim that it proves.
- Say here what the user sees and does. How the tool decides the case, what it excludes, and why
  belong in the tool's document.
- Leave out notes for the author of a tool. What `cargo-cgp` does not word goes into its section,
  and a limit of a message into [the known issues of the
  tool](../../cargo-cgp/issues/usability.md).
- Back a new class with at least one `cargo-cgp` UI fixture, which the document names once.
- Add the class document and its fixture in the same change when both checkouts are present; when
  `cargo-cgp` is absent, state the fixture that needs adding.

## Codes of rustc

[The table by code](README.md#the-classes-by-code) leads from an error to its class, and
[rust-codes.md](rust-codes.md) has the rules of Rust that several classes share:

- Give a class a row for each code that its own mistake prints on stable `rustc`, with a sign that
  tells it from the other rows of the code. Leave out a code that only a second mistake in a fixture
  gives.
- Take the sign from a compilation on stable, since a snapshot has the message of the nightly.
- Give the row a search where the code alone does not decide: one pattern for `grep -n` that finds
  the class and not its neighbors. Leave out a `|`, which the table cannot hold in a form that
  works in a shell.
- Put a row with a special search above one whose search also finds it, since a reader takes the
  rows from the top.
- State a rule of Rust in the class that needs it. Move it to `rust-codes.md` when a second class
  needs it, and link it from both.
- Do not write what `rustc --explain` says about a code, unless stable `rustc` does otherwise.
- Compile a program for each rule, also for one that Rust's documentation states.
- Link `cargo-cgp`'s own codes to [its error-code catalog](../../cargo-cgp/error-code.md) rather
  than redefining them.

## Handling the acceptable / problematic / rejection split

The catalog documents the acceptable failures that have a class in full, and leaves defects and
rejections with their macro:

- Keep a fixture's output quality, its `//@quality:` header, separate from the CGP-defect
  classification the [catalog README](README.md) describes.
- Document an acceptable failure that has a class here in full; do not record it under a macro's
  Known issues or Known limitations. One that [needs no class](#what-needs-a-class) stays with the
  macro.
- Catalog a problematic failure here for the observable error, and keep the defect explanation under
  the owning macro's `## Known issues`, cross-linked.
- Do not catalog a failure the macro catches by rejecting its input; keep it with the macro.

## Gathering an error with a sub-agent

A sub-agent reads a long error only when a search will not settle it:

- Grep the captured `.stderr` for the suspected line before delegating.
- Delegate the reading when the grep will not settle it, using the
  [error-extraction skill](https://github.com/contextgeneric/cgp-skills/blob/main/cgp/references/error-extraction.md).
- Write the document from the returned anatomy, not the raw dump.
