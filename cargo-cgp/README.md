# The `cargo-cgp` toolchain

This directory documents `cargo-cgp`, the cargo subcommand that makes CGP's compiler errors readable
and shows the Rust that CGP macros generate. It is one member section of the [CGP knowledge
base](../README.md). Its project is [`cargo-cgp`](https://github.com/contextgeneric/cargo-cgp), and
[sibling-projects.md](../sibling-projects.md) says which revision to read.

## What the tool is for

`cargo-cgp` explains wiring errors, above all to people who are new to CGP. One question decides
whether an error is work for it: does each definition and each table compile by itself, so that the
error appears only where they meet? Such an error is **semantic**. Any other is a **local** mistake,
which stays with rustc. [The rule in the tool's
repository](https://github.com/contextgeneric/cargo-cgp/blob/main/AGENTS.md#what-the-tool-is-for)
has the exceptions and what follows from them.

| Error | Verdict | Why |
| --- | --- | --- |
| `Rectangle` lacks the field `height` that a provider reads | semantic | the provider and the context each compile by themselves |
| A component is not wired on the context | semantic | the table compiles, and lacks an entry that something else needs |
| A wired type lacks the `Display` that a provider asks for | semantic | no change of syntax at the check helps |
| Two components that lead back to each other | semantic | each entry is well formed |
| A provider calls `self.name()` without `#[uses(HasName)]` | local | one line in the same definition is missing |
| `#[cgp_impl]` names the consumer trait in its header | local | the generated header is wrong |
| `ShowDispaly` in a table | local, in a wiring table | a misspelled name. The present message stays and is kept good |
| Two entries for one key | local, in a wiring table | the table does not compile by itself. The present message stays and is kept good |
| An entry with a parameter that its key does not use | local, in a wiring table | the same |
| The tool prints one of two errors and drops the other | a fault of the tool | fix it, whatever the errors are |

## How it is organized

Start from the part that your task needs:

- [reference/](reference/README.md): how to install, update, and use the tool.
- [error-code.md](error-code.md): what each `[CGP-Exxx]` code means, and how to fix the error.
- [implementation/](implementation/README.md): how the tool works and why it is built that way. Its
  [table of tasks](implementation/README.md#which-documents-a-task-needs) names the documents that a
  change needs, and [Architecture](implementation/architecture.md) has the map of the crates.
- [issues/](issues/README.md): the errors that the tool should explain and does not explain well
  yet. It is not a queue: work on an entry needs the maintainer's word. An entry goes when the tool
  closes the gap.

The [`cgp` error catalog](../cgp/errors/README.md) owns the anatomy of a kind of error: the mistake,
rustc's message, and the fix. This section owns the code that the tool puts on it, and how the tool
decides it.

The rules for these documents are in [the writing guide](writing-guide.md).
