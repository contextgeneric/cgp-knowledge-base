[![Tests](https://github.com/contextgeneric/cgp-knowledge-base/actions/workflows/tests.yml/badge.svg)](https://github.com/contextgeneric/cgp-knowledge-base/actions/workflows/tests.yml)

# The CGP Knowledge Base

Context-Generic Programming (CGP) is a language extension for Rust, with pluggable trait
implementations at compile-time. In ordinary Rust a trait has one implementation per type; CGP lets
one trait have many interchangeable implementations and lets each context choose which one it uses,
through a small wiring table the compiler resolves statically. The flexibility costs nothing at
runtime, apart from a component that a context wires to
[`UseDyn`](cgp/reference/providers/use_dyn.md), which calls the provider held in a field through its
vtable. It is an ordinary library on stable Rust that desugars to plain traits and impls, adopted
one component at a time, and it reaches beyond swappable implementations to abstract types each
context picks for itself, extensible records and variants, and a family of composable handlers.

This repository is the **consolidated knowledge base for every project in the CGP ecosystem**,
written by and for AI coding agents. Its purpose is to be the one place an agent goes to learn and
to record what is known about CGP: the full semantics of every construct, the internals of the
toolchain that reads CGP errors, the worked examples, the comparisons with related paradigms, and
the strategy for writing about CGP publicly. Each member project keeps its code; the documentation
for all of them lives here.

It is written for that audience but **published openly**, and the two facts pull against each other
often enough to be worth stating at the top. The documents assume the `/cgp` skill and record
unfinished work and known defects, which is what makes them internal in the sense that matters; they
are also readable by anyone, and the `cgp` crate's own documentation links here. The rules that
follow from that (distil public discussion rather than citing it, never disparage another project,
and keep out anything that would harm someone if read) are in
[AGENTS.md](AGENTS.md#a-public-repository).

## Why this exists

CGP's behavior is recorded as much in prose as in code, and the code is a poor place to learn it
from. CGP is implemented almost entirely as procedural macros, so an agent reading the macro source
sees token-stream manipulation and AST transforms rather than the meaning those transforms produce:
"`#[cgp_component]` generates a consumer trait, a provider trait, and two blanket impls that connect
them" has to be reconstructed by mentally running the macro. The same holds for the toolchain:
reading the crates of `cargo-cgp` tells you what each function does, not why the tool has two
executables or what the compiler hides from a diagnostic. This knowledge base captures those
reconstructions once, in prose, so the next agent reads the conclusion instead of re-deriving it.

Gathering them into one repository answers a second problem. Documentation kept inside each project
has to be discovered repository by repository, every cross-project reference becomes a fragile URL
into someone else's tree, and the same conventions are restated in several places and drift apart.
One base gives one place to look, one set of authoring rules, and one home for the relationships
*between* projects. The error classes `cgp` produces and `cargo-cgp` reshapes, for instance, are two
directories apart rather than two repositories apart.

The knowledge base is also a contract. When an agent changes how a macro expands or how the tool
presents an error, the matching document is where the intended new behavior is stated in plain
language, so a reviewer can compare the prose against the code. Documentation that drifts out of
sync with the code is worse than none, which is why keeping it accurate is part of the change that
made it stale rather than a follow-up; see [AGENTS.md](AGENTS.md) for that rule and the rest of the
authoring conventions.

## How it is organized

The base holds two kinds of top-level directory: one per **member project**, documenting that
project's own subject, and one per **cross-cutting section**, holding material that belongs to the
ecosystem rather than to any single project. A member directory is the home of everything specific
to its project and is verified against that project's source; a cross-cutting directory draws on all
of them. Each directory carries a `README.md` that catalogs its contents and, where it needs rules
of its own, a `writing-guide.md`; the base's one [AGENTS.md](AGENTS.md) holds the rules every
document follows.

### `cgp/`: the CGP library

[cgp/](cgp/README.md) documents the CGP language extension itself: what each construct means, what
code it expands to, and how the macros that produce it are built. It is the largest section, and it
divides into five parts: [reference/](cgp/reference/README.md), one self-contained document per
construct and the ground truth to read before writing CGP; [concepts/](cgp/concepts/README.md), the
cross-cutting overviews that span several constructs; [guides/](cgp/guides/README.md), which is
prescriptive where the other two are descriptive and directs the choice between constructs;
[errors/](cgp/errors/README.md), the catalog of the compiler errors CGP produces *after* codegen,
organized by kind and built around whether the compiler surfaces or hides each cause; and
[implementation/](cgp/implementation/README.md), the macro internals and what their tests leave
open.

### `cargo-cgp/`: the CGP toolchain

[cargo-cgp/](cargo-cgp/README.md) documents the cargo subcommand that makes CGP's compiler errors
readable and shows the Rust that CGP macros generate. [reference/](cargo-cgp/reference/README.md) is
the usage side (installing the tool, running its commands, diagnosing one that will not run);
[implementation/](cargo-cgp/implementation/README.md) is the internals, from the two-executable
split and the `rustc_driver` wrapping to the typed resolver that turns a wiring failure into a
dependency tree; [issues/](cargo-cgp/issues/README.md) records the errors that the tool should
explain better, each with the fixture that shows it; and [error-code.md](cargo-cgp/error-code.md)
catalogs the `[CGP-Exxx]` codes it stamps on the messages it rewrites.

### `examples/`: worked examples

[examples/](examples/README.md) holds self-contained worked examples, one realistic use case
developed end to end per document, from its contexts and components through to the wiring that
connects them. They sit at the top level because they serve the whole base rather than one member:
they are the canonical source of the code snippets the reference, concept, guide, and related-work
documents reuse, so the same running scenarios recur everywhere a reader looks.

### `related-work/`: CGP against the ideas it resembles

[related-work/](related-work/README.md) looks outward instead of inward. Each document takes an
external concept, framework, or language feature that resembles CGP (Rust's own specialization and
coherence proposals, C++ policy-based design, the several senses of capabilities, dependency
injection, implicit parameters, type classes, algebraic effects, row polymorphism, ML modules,
reflection, dynamic dispatch), explains it faithfully and with citations, compiles its foreign
snippets where a toolchain exists, weighs what its users like and dislike about it, and positions
CGP against it. They exist to serve future user-facing writing, giving an agent who must explain CGP
to readers of a particular background the honest comparison to build on.

### `communication-strategy/`: writing about CGP in public

[communication-strategy/](communication-strategy/README.md) turns that outward-facing material into
guidance for *presenting* CGP: landing pages, tutorials, articles, blog posts, threads. Where a
related-work document compares CGP to one external idea, a communication-strategy document
generalizes across those comparisons into audience-level strategy: which readers exist and what each
already believes, which hooks earn attention, which misunderstandings CGP reliably provokes, and
what vocabulary keeps everything written about CGP reading as one voice. It also carries the
project's [disclosure policy](communication-strategy/ai-disclosure.md) for how AI is used in
building CGP, which is a claim about provenance rather than about the technology and is governed
separately for that reason. The section is small, with one owner for each decision, so a page reads
[messaging.md](communication-strategy/messaging.md), which sets the tone and costs for each surface
and the settled wording, and [voice.md](communication-strategy/voice.md), which records the author's
voice and preferences, before the parts of the rest it needs. The failures it exists to prevent are a
false claim, voiceless copy that readers do not trust, and a piece that fails to give the reader a
reason to care.

### `website/`: the public website, page by page

[website/](website/README.md) is the meta-documentation for <https://contextgeneric.dev>, and it
exists to bridge a deliberate asymmetry: the website is public and may never link into this internal
base, so the map from a published page back to the material behind it has to live here. It holds two
kinds of document. The **records** cover each standalone page, docs section, blog post, tutorial
series, and Projects section, with [site.md](website/site.md) for the facts every page shares. Each
says which knowledge-base documents own the page's content, what a revision must keep, and what the
page owes, and a blog post's record says how far its code has drifted from the current release. That
last point is why the section matters most: nearly every blog post predates v0.8.0, several teach
constructs the compiler no longer accepts, and an agent needs to know which is which before quoting
any of them. The **specifications** say what the site should be: the [writing
guides](website/writing-guides/README.md), one per kind of page that has several, which say how a
page *should* be written rather than how it currently reads, beside the information architecture,
the search rules, and the visual design. The record of a page that is the only one of its kind holds
its specification.

### `releases/`: the version history

[releases/](releases/README.md) is the one section that deliberately looks backwards. Everywhere
else the base [documents the present](AGENTS.md#document-the-present), which leaves
no answer to a question an agent hits constantly: this code, blog post, or book chapter uses
`#[cgp_context]` or `cgp_preset!`; when did that exist, and what replaced it? A document per
released version records what it introduced, what it broke, and how much of it still stands, and a
**removal ledger** in the index dates every construct that has been renamed or deleted. Its newest
document records v0.8.0, the release the rest of the base describes.

### `projects/`: the libraries built with CGP

[projects/](projects/README.md) documents the ecosystem projects that *use* CGP rather than being
part of it: [hypershell](projects/hypershell/README.md), a type-level shell-scripting DSL,
[cgp-serde](projects/cgp-serde/README.md), Serde rebuilt as swappable components,
[cgp-examples](projects/cgp-examples/README.md), a repository of independent example crates
documented as one subproject per crate, the [error backends](projects/error/README.md), three
opt-in crates that are not part of the `cgp` crate, and the
[logging backends](projects/log/README.md), both families in the `cgp-crates` repository. Each
project section is verified against its project's source at the branch recorded for it and grows
from a single orienting `README.md` into the shape its rules describe: the project's architecture, a
reference for its public items, guides, its tests, its open issues, and one document per runnable
example, which for cgp-serde means each program in its examples crate. A project section is the primary source for
its project's facts, so other documents link to it instead of restating them, while CGP's own
constructs and patterns stay documented in `cgp/` and `examples/` and are linked rather than
re-explained.

## Finding your way in

Four files at the top level orient an agent before it opens any section. Read them in this order and
you know what exists, what the rules are, and where the code lives.

- [summary.md](summary.md): a one-line summary of **every** markdown file in the base, deeply nested
  ones included. Read it first: it is the fastest way to learn the whole contents at once and to
  pick the handful of documents a task actually needs.
- [AGENTS.md](AGENTS.md): the authoring and maintenance rules every document here is bound by,
  consolidated from the member projects: the synchronization rule, the prose style, how a document
  registers itself, and how cross-project references are written.
- [sibling-projects.md](sibling-projects.md): the member projects, their repositories, and the
  revision of each to read, plus the rule for finding a sibling locally versus linking to it.
- Each directory's own `README.md`: the catalog of that section, and the place a new document
  registers itself.

## The projects it documents

The knowledge base documents the whole CGP ecosystem, and the repositories fall into three groups.
The **core** is [`cgp`](https://github.com/contextgeneric/cgp), the library (the proc-macro suite
and the runtime crates its expansions target), together with
[`cargo-cgp`](https://github.com/contextgeneric/cargo-cgp), the first-class toolchain that rewrites
CGP compile errors and expands CGP macros. The **outputs built from this base** are
[`cgp-skills`](https://github.com/contextgeneric/cgp-skills), which holds the `/cgp` skill an agent
loads before reading or writing CGP code, and
[`contextgeneric.dev`](https://github.com/contextgeneric/contextgeneric.dev), the public website;
both live in their own repositories because both are deployed to audiences that may not link back to
anything here, which is why [website/](website/README.md) documents the site from this side instead.
The **ecosystem projects** are [`hypershell`](https://github.com/contextgeneric/hypershell) and
[`cgp-serde`](https://github.com/contextgeneric/cgp-serde), libraries built with CGP rather than
part of it, and [`cgp-examples`](https://github.com/contextgeneric/cgp-examples), a repository of
runnable example crates, all documented under [projects/](projects/README.md).

[sibling-projects.md](sibling-projects.md) records where each one lives; adding a repository means
adding it there, giving it a directory here if it needs one, and registering that directory in this
README.

## How to use it

An agent working on CGP reads two things before it acts: the `/cgp` skill, for the mental model and
the vocabulary the whole base assumes, and the document that owns whatever it is about to touch. The
skill and the knowledge base are complementary rather than redundant: the skill teaches how to read
and write CGP, while the documents here carry the exhaustive per-construct semantics, the internals,
and the corner cases the skill deliberately omits. Read the two together: the skill for the shape of
the forest, a reference document for the individual tree.

Which document that is depends on the task, and [summary.md](summary.md) is the index that answers
it. Understanding or changing a construct means its reference document; changing the macro that
implements it means its implementation document too; debugging a compile error means the error
catalog and the guides; explaining CGP to someone means the related-work document for their
background and the communication-strategy guidance for the format. When a task spans projects (a
diagnostic change that touches both a `cgp` construct and a `cargo-cgp` fixture), read both members'
documents, because keeping them in step is part of the change.

## Checks

CI runs `python3 scripts/check.py`, which checks that relative links resolve, that a link's
`#anchor` names a heading in the document it points to, that every document is registered in its
section `README.md` and in [summary.md](summary.md), and that no link is split across lines. When a
`cargo-cgp` checkout sits beside this one, the script also checks that each fixture path in the
`cargo-cgp/` documents exists. CI lacks that checkout, so run the script locally after you change a
fixture path.

## Reading it from outside the project

An agent can read this base to learn CGP or to audit its source without working on the project, and
it then needs only part of what the rest of this file describes. The website's
[knowledge base pages](https://contextgeneric.dev/docs/ai/knowledge-base) explain this use to the
people directing such agents. These facts matter to an outside agent.

**The authoring rules bind only an agent that edits this base or a member project.** The `AGENTS.md`
and the section writing guides describe how documents are written and kept in sync. A reading agent
can treat them as context for how much to trust a document, and skip their instructions about
registering, committing, and loading the writing skill.

**Read selectively, because the index is large.** [summary.md](summary.md) lists every document in
one file of roughly a hundred kilobytes. An agent with a narrow question can start from the section
`README.md` that owns it (the [construct reference](cgp/reference/README.md) for a construct, the
[error catalog](cgp/errors/README.md) for a compile error, [related-work/](related-work/README.md)
for a comparison) and open `summary.md` only when it cannot find the owner.

**The source outranks every document here.** When a document and the code disagree, the code is
right and the document has a defect, per [the synchronization
rule](AGENTS.md#the-synchronization-rule). An agent auditing CGP should check a claim against the
member project's source, which [sibling-projects.md](sibling-projects.md) locates, rather than
trusting the document alone.

**Some documents still contain errors.** The checks against the source can miss a stale sentence or
an inconsistency, so some documents contain errors nobody has found yet, and each report moves the
base toward full accuracy, meaning agreement with the author's intent as well as with the source. An
outside agent that finds a problem should say so to the person directing it, who can file it on the
[issue tracker](https://github.com/contextgeneric/cgp-knowledge-base/issues), with the prompt that
found it.

## License

Licensed under the [Apache License, Version 2.0](LICENSE).
