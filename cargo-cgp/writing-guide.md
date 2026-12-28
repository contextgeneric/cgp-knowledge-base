# Writing the `cargo-cgp` documents

This guide holds the rules for writing and revising the documents on the `cargo-cgp` tool. The
knowledge base's [AGENTS.md](../AGENTS.md) holds the rules every document follows.

## Keeping a document in step with the tool

A `cargo-cgp` document changes with the tool, and its inline docs change in the same pass:

- Fix the code's inline docs in the same pass: add a one-line `///` to a public item that lacks one,
  correct a stale comment, and delete a comment that restates the code.
- Correct the two guides in the tool's
  [`docs/`](https://github.com/contextgeneric/cargo-cgp/tree/main/docs) with a change to the path of
  an error, or to the steps that add a question, a root cause, or a class of mistake.
- Keep a source doc pointer on its knowledge-base path, such as
  `cgp-knowledge-base/cargo-cgp/implementation/driver/program.md`.
- Read the compiler source from the pinned nightly's `rustc-dev` component when `../external/rust` is
  absent.
- Read the `cgp` source but never modify it; revise the `cgp` section of this base when the two must
  agree.

## Show the example behind an error message

A quoted diagnostic comes from a real fixture, cut to the fragment that carries the point:

- Quote the fragment that carries the point, never a whole cascade.
- Distil a UI fixture's program rather than inventing a fresh one, and check the quoted output against
  its blessed `.cgp.stderr` and `.rust.stderr`.

## Citing fixtures

A document cites a UI fixture by its path in the `cargo-cgp` repository, which keeps the prose
short. This is an exception to the base's rule on [links to a member project](../AGENTS.md#writing-links):

- Write the whole path in a code span, such as `tests/ui/wiring/wiring-cycle/use_context_cycle.rs`.
- Link [`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui) once in each
  document that cites a fixture.
- Run `scripts/check.py` with a `cargo-cgp` checkout beside this repository, which checks each path.

## Implementation documents

An implementation document gives the architecture and the intention, and leaves the mechanics to the
code:

- Open with a level-one heading and a one-sentence summary.
- Cover one subject in each document, so that a task reads only the documents on its subject.
- Leave out lists of tests and sources. Name a directory or a file in the sentence that needs it,
  and only where a reader could not find it from the document's subject.
- Leave what the user sees of an error to its class document in `cgp/errors/`. Say here how the case
  is decided, what it excludes, and why.
- Add a comparison with Clippy or cargo-expand only where such a tool exists; state where the design
  follows it and where it diverges.
- Split a document that grows into a directory with a `README.md`; the parent lists the directory and
  `summary.md` lists every file.
- Give the high-level concepts and architecture; leave the line-by-line mechanics to the code.
- Use a short command, argument vector, or environment snippet where it makes a behavior concrete.
- Add an optional **Further reading** section at the end, and verify a cited URL resolves.
- Keep the code's intention, a summary for an agent that does not read the source, and the issues and
  corner cases worth attention.
- State a gap in the tests, or against another tool, beside the behavior.
- Describe a limit of a message once, in [issues/](issues/README.md), and link to it beside the
  behavior that it qualifies. Record only a semantic error, a mistake in a wiring table that is hard
  to read, or a fault of the tool. That any other mistake [stays with
  rustc](issues/usability.md#left-to-rustc) is no limit to record.
- Record any other problem as an issue or a limitation of the document that owns the behavior, as
  the base's [rules on them](../AGENTS.md#issues-and-limitations) say.

## Registering a category

A new category registers in this section's index:

- Register a new category in this section's [README.md](README.md) with its own `README.md`.
