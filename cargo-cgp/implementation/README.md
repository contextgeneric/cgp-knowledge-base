# cargo-cgp Implementation Reference

This directory documents the *internals* of `cargo-cgp`: how the tool is built, not how it is used.
An agent that reviews, debugs, or extends the source reads the documents that its task needs, which
[the table below](#which-documents-a-task-needs) names.

Each document explains how one subsystem *works* and *why it is built that way*, including its
dependence on the compiler's unstable `rustc_driver` behavior. Where a related tool has solved the
same problem, the document compares the two designs. Those tools are Clippy for the compiler
integration, and `cargo-expand` for printing an expanded crate. The rules for these documents are in
the section's [writing guide](../writing-guide.md), on top of the base's
[AGENTS.md](../../AGENTS.md).

## Which documents a task needs

The tool's repository has two short guides of its own. [The path of an
error](https://github.com/contextgeneric/cargo-cgp/blob/main/docs/error-path.md) follows one error
through the files that handle it. [Extending the
tool](https://github.com/contextgeneric/cargo-cgp/blob/main/docs/extending.md) has the steps to add
a question to the compiler, a root cause, or a class of mistake, and the documents here have the
reasons and the rules behind them. A task on a message starts with [what the tool is
for](https://github.com/contextgeneric/cargo-cgp/blob/main/AGENTS.md#what-the-tool-is-for),
since most mistakes inside one definition stay with rustc.

An agent new to the source reads [Architecture](architecture.md) first, for the groups of crates and
the flow of a diagnostic. Each kind of task then needs these documents, and a task that covers two
rows reads both:

| Task | Documents |
| --- | --- |
| Find a crate, or add, divide, or remove one | [The library crates](crates.md), which is a list to search, and [the order of the groups](architecture.md#the-crates) |
| Run the tool on a project, or learn what it does for a user | [Usage](../reference/usage.md), and [Troubleshooting](../reference/troubleshooting.md) when a run fails |
| Look up an error code, or a class of CGP's errors | the heading of the code in [the error codes](../error-code.md), and [the table by code](../../cgp/errors/README.md#the-classes-by-code) of the error catalog for the class |
| Improve the message of a real failing project | [Improving error messages](improving-errors.md), then the row for the part that changes |
| Change what the tool says about one class of mistake | [What the tool is for](../README.md#what-the-tool-is-for), then [Diagnostic reshapes](reshapes/README.md) for the rules and [the stages](reshapes/README.md#the-stages), then the document that the stage links, and the class's document in the [error catalog](../../cgp/errors/README.md#the-classes-by-code) |
| Change which failure a resolution starts from | [Overview](typed-resolution/overview.md) and [Anchoring the starting obligation](typed-resolution/anchors.md), with [The call-site anchor](typed-resolution/call-site.md) for a failing call |
| Change how an expression's type, or a call's parameters, are read | [The expression typer](typed-resolution/expression-typer.md) |
| Change what counts as a CGP trait or type | [Recognizing CGP's items](typed-resolution/recognizers.md) |
| Change how a resolution finds its causes | [Walking to the root cause](typed-resolution/walk.md) and [Cached dependency resolution](cached-dependency-resolution.md) |
| Change how a cycle or a growing lookup is found, or what an `E0275` says | [Lookups that never end](typed-resolution/endless-lookups.md), and the class [wiring cycle](../../cgp/errors/wiring/wiring-cycle.md) |
| Add or change a root cause | [Root causes](causes/README.md), then the document of the cause's domain, and the class's document in the [error catalog](../../cgp/errors/README.md#the-classes-by-code) |
| Add or change a `CGP-E` code | [What the tool is for](../README.md#what-the-tool-is-for), then [the blocks of codes](../error-code.md#codes) and the heading of the code, then the row for the message that carries it |
| Change a resolved failure's headline or tree | [The transformed diagnostic](typed-resolution/output.md) and [Dependency-graph rendering](dependency-graph-rendering.md) |
| Change how a CGP construct is spelled in a message | [Resugaring](resugaring.md) |
| Change a text transform | [Post-processing](post-processing.md), and [the path strips](path-strips.md) for a module path |
| Change which errors and suggestions are dropped | [Dropped suggestions](emitter/dropped-suggestions.md) |
| Change when diagnostics are emitted, ordered, or merged | [The emitter](emitter/README.md), then the document of the subject |
| Change how cargo reaches the driver, or the flags it passes | [Executable structure](executable-structure.md), [The driver as a program](driver/program.md), and [The injected flags](driver/flags.md) |
| Read more from the compiler inside the emitter | [The panic hazards](panic-hazards.md) |
| Find why rustc's output lacks a cause | [rustc diagnostic internals](rustc-diagnostic-internals.md) |
| Change `cargo cgp expand` | [The expand command](expand-command.md) and [Resugaring](resugaring.md) |
| Add, run, or bless a fixture | [UI fixtures](testing/fixtures.md) |
| Change the harness, its passes, or its checks | [The UI harness](testing/harness.md) |
| Add a unit test | [Testing](testing/README.md#unit-tests) |
| Test code that reads the compiler | [Tests on the compiler](testing/README.md#tests-on-the-compiler) |
| Change the installation, `setup`, or `update` | [Provisioning](distribution/provisioning.md), and [the Nix package](distribution/nix-package.md) for the flake |
| Move the tool to another nightly | [Bumping the pinned nightly](distribution/pinned-nightly-bump.md) |
| Change what an editor shows, or the directory in which a check builds | [Rust Analyzer integration](distribution/rust-analyzer-integration.md) |

## Catalog

Every implementation document has one entry here, and each subdirectory's `README.md` introduces its
own. Register a new document in the same change that adds it, with its row in the table above:

- [Improving error messages](improving-errors.md): the loop from a failing project to a better rewrite.
- [Architecture](architecture.md): the groups of crates and their order, the flow of a diagnostic,
  and the compiler's context.
- [The library crates](crates.md): what each library crate holds, and the document that explains it.
- [Executable structure](executable-structure.md): the two executables and the contract between them.
- [Cached dependency resolution](cached-dependency-resolution.md): the cache over the resolver's walk.
- [Dependency-graph rendering](dependency-graph-rendering.md): the `root cause:` note's tree, and
  the labels of its steps.
- [Post-processing](post-processing.md): the text pass over each message.
- [Resugaring](resugaring.md): the reversal of CGP's type-level expansions.
- [Path strips](path-strips.md): which module qualifiers a message loses.
- [The expand command](expand-command.md): how `cargo cgp expand` prints a crate's expansion.
- [rustc diagnostic internals](rustc-diagnostic-internals.md): where rustc builds and elides a
  diagnostic.
- [Panic hazards](panic-hazards.md): what panics when compiler code runs inside the emitter.

[The driver](driver/README.md):

- [The driver as a program](driver/program.md): the launch, the arguments, the hooks, and the compiler's API.
- [The injected flags](driver/flags.md): `--verbose`, and why the trait solver and the thread count
  have no flag.

[Diagnostic reshapes](reshapes/README.md), the rules and the order of the stages:

- [Wiring conflicts](reshapes/wiring-conflicts.md): duplicate keys, overlaps, redirects, and orphan registrations.
- [Check tables](reshapes/check-tables.md): a repeated entry, a shared check-trait name, and an entry without parameters.
- [Entry generics](reshapes/entry-generics.md): an entry, a loop, or a default whose key skips a parameter.
- [Wiring names](reshapes/wiring-names.md): a key, a value, or a header's name that does not resolve.
- [Trait misuse](reshapes/trait-misuse.md): the wrong component half, and a provider impl without its macro.
- [Undeclared traits](reshapes/undeclared-traits.md): a call of a trait or an inner provider that nothing declares.
- [Undeclared requirements](reshapes/undeclared-requirements.md): an unimported abstract type, and a component's requirement.
- [Getters](reshapes/getters.md): a getter whose owned return is not `Copy`.
- [Builder mistakes](reshapes/builder-mistakes.md): a composite step called before the step it
  needs, or a second time.
- [Rejected derives](reshapes/rejected-derives.md): a failure that only restates a rejected `#[derive(CgpData)]`.
- [Module types](reshapes/module-types.md): a type of a `#[cgp_module]` that is not open, or that
  lacks its context.
- [Dispatch overlaps](reshapes/dispatch-overlaps.md): an impl beside a `#[cgp_auto_dispatch]` blanket impl.
- [Body mistakes](reshapes/body-mistakes.md): a mistake in a `#[handle_error]` or `#[handle_log]` body.
- [The text rewrite](reshapes/text-rewrite.md): the name map, and the wiring notes.

[The emitter](emitter/README.md):

- [The end of the analysis](emitter/deferral.md): when the queue of the analysis's diagnostics is transformed.
- [The canonical order](emitter/order.md): the one order in which diagnostics are decided and printed.
- [De-duplicating and coalescing](emitter/merging.md): how one mistake at many sites becomes one block.
- [Contained panics](emitter/containment.md): how a panic keeps the diagnostics it interrupts.
- [Dropped suggestions](emitter/dropped-suggestions.md): the suggestions and errors that a rewrite drops.

[Root causes](causes/README.md), the rules on every leaf and `help`:

- [Provider problems](causes/providers.md): a wired type that is not a provider, and the choice behind an unmet `DelegateComponent`.
- [Missing wiring](causes/wiring.md): an entry that a context or a table lacks.
- [Unmet bounds](causes/bounds.md): an ordinary bound, and an associated type of another type.
- [Fields](causes/fields.md): a field that is absent, underived, of another type, or not `Copy`.
- [Extensible data](causes/data.md): a builder's or an extractor's state, and a missing data derive.
- [Dispatched payloads](causes/dispatch.md): a variant's payload that lacks the dispatched trait.
- [Source errors](causes/errors.md): a source error without an error kind.

[Typed root-cause resolution](typed-resolution/README.md):

- [Overview](typed-resolution/overview.md): a worked example, and what the resolver declines.
- [Anchoring the starting obligation](typed-resolution/anchors.md): the obligation behind a span.
- [The call-site anchor](typed-resolution/call-site.md): the obligation behind a failing call.
- [The expression typer](typed-resolution/expression-typer.md): an expression's type without type checking.
- [Recognizing CGP's items](typed-resolution/recognizers.md): CGP's traits told from lookalikes, and
  the entries of a wiring table.
- [Walking to the root cause](typed-resolution/walk.md): the descent to each unmet bound.
- [Lookups that never end](typed-resolution/endless-lookups.md): the guards against a cycle and a
  type that grows.
- [The transformed diagnostic](typed-resolution/output.md): the headline, the note, and the plan
  applied.

[Testing](testing/README.md), the layers of testing, the unit tests, and the tests on the compiler:

- [UI fixtures](testing/fixtures.md): a fixture's snapshots, its directory, its directives, and blessing.
- [The UI harness](testing/harness.md): the passes and checks, the workers, normalization, and the thread modes.

[Distribution](distribution/README.md):

- [Provisioning through cargo and rustup](distribution/provisioning.md): the installation most users take.
- [The Nix package](distribution/nix-package.md): the flake for a machine without rustup.
- [Bumping the pinned nightly](distribution/pinned-nightly-bump.md): every consumer of the pin.
- [Rust Analyzer integration](distribution/rust-analyzer-integration.md): the check on save.
