# Writing a comparison page

A comparison page explains CGP to a reader who already knows a related idea from another language or
paradigm, such as type classes, dependency injection, ML modules, C++ policies, algebraic effects,
or reflection. It maps CGP into that reader's vocabulary, shows the two side by side in code, states
what each costs, and says plainly where the reader's own tool is the better choice. Each page is
written from an internal [related-work](../../related-work/README.md) comparison.

- **Where they live**: `docs/comparisons/`, a top-level category labelled **Comparisons**, after
  Tooling in the sidebar
- **Voice**: project voice, per
  [voice.md](../../communication-strategy/voice.md)
- **Derived from**: [related-work/](../../related-work/README.md), one internal document per page,
  which stays the source of truth
- **Records**: one record, [pages/comparisons.md](../pages/comparisons.md), for the whole section,
  per the [rules for records](../README.md#rules-for-records)
- **Downsides**: the full decision guide with both sides' costs, as an evaluation page of the [tone
  table](../../communication-strategy/messaging.md#tone-and-costs-by-surface)

## What the page is for

A comparison page serves a reader who arrives with a working mental model, one of the profiles in
[readers.md](../../communication-strategy/readers.md#readers-by-prior-mental-model), and already
holds most of CGP's structure under other names. The fastest way to teach that reader is to name the
correspondence, then mark where it breaks.

It succeeds when the reader can state, in their own vocabulary, what CGP does, what it does not do
that their tool does, and where their tool remains the better choice. A reader left believing CGP is
their tool with a feature switched off will read the first difference as a defect; one left
believing CGP replaces their tool has been started on an argument the project does not want.

## How it differs from an explanation page

A comparison page is understanding-oriented, so the [explanation guide](explanation.md) supplies its
base rules: name the question and the page's extent, show code as illustration, state the cost, and
end by routing. Four things set it apart:

- **The organizing question looks outward**: how CGP relates to the idea the reader knows. Most of
  the page explains another system, faithfully enough that its own community would recognize the
  account.
- **It cites sources.** A claim about how Scala resolves a `given` is a claim about someone else's
  system, credible only when traceable to its documentation and literature.
- **It shows code in another language**, compiled against a named toolchain before publication,
  which the website's Rust-only verification crate cannot do.
- **Two communities read it**: the Rust reader evaluating CGP, and the compared tool's
  practitioners, who find the page through their own vocabulary. Write every sentence about their
  tool as if its maintainers are reading.

## Adding or updating a page

The internal document is the source of truth, and a change to a CGP construct or to the compared
tool updates it and the page together. A page differs from its document in four ways:

- **Its positioning is applied, not published.** The internal *Presenting CGP to someone who knows
  this* section is the project's advice on persuading the reader. Its vocabulary map becomes *In
  your terms*, and the expectations it says to correct become *What to expect that differs*, as
  facts about CGP.
- **Its refresher is short.** The reader already knows the compared idea. Keep the terms the
  comparison needs, one cited snippet per sub-concept, and a link to the primary source. A
  practitioner skims it without irritation, and a curious Rust reader can still follow.
- **Its links** go to public pages, as [the replacement table](README.md#replacing-internal-links)
  gives.
- **Its Sources section stays,** with the sentence that records which toolchain compiled each family
  of snippets.

## The page shape

Every comparison page has the same sections in the same order, so a reader of one can skim the next.
The titles below are jobs; a page's headings may name the compared tool. *Traits without coherence*,
the one page that compares several systems, adjusts them as [its entry in the
record](../pages/comparisons.md#traits-without-coherence) specifies.

- **Orientation**, two or three sentences: CGP in one sentence, naming Context-Generic Programming
  in full beside a short form of the tag line and linking the Introduction, related to the compared
  idea where it meets it, per the [naming
  rule](../../communication-strategy/messaging.md#the-naming-rule); who the page is for, what it
  covers, and how far it goes, because the pages are long.
- **In your terms**, a short table mapping the reader's interface, implementation, resolution step,
  constraint, and environment onto component, provider, wiring, impl-side dependency, and context.
  "Context" is glossed here on first use, with the canonical gloss from
  [vocabulary.md](../../communication-strategy/vocabulary.md#terms-to-use).
- **The idea**: the compressed refresher, each sub-concept with one cited snippet in the tool's own
  language, and what its users value, stated as they would. Name the version where behavior is
  version-specific.
- **How CGP expresses it**: the same problems in CGP beside those snippets, saying where the two
  align and part. State which of CGP's three shapes each snippet wires, per
  [vocabulary.md](../../communication-strategy/vocabulary.md#qualifying-a-context-and-a-target).
- **What each approach costs**, both sides in one section. The compared tool's costs as its
  community states them, cited; CGP's ordinary costs (the wiring, the declarations, the compile-time
  work, and the raw diagnostics), with the canonical sentence copied unchanged: `cargo cgp check`
  leads with the root cause for the classes it recognizes, and the tool does not yet reshape every
  class.
- **Where the other tool is the better choice**, its own section, never folded into the costs.
- **What to expect that differs**: the expectations the positioning section says to correct, as
  plain facts about CGP (it does not infer a provider from scope, a provider receives the context
  rather than a continuation, the structure is a type rather than a descriptor, the container is the
  type system), each followed by why CGP is arranged that way.
- **Where to go next**: the Concepts page behind the comparison, the tutorial or Projects example
  page that puts it to work, and the neighbouring comparison a reader of this one likely knows.
- **Sources**: the internal document's framed list, re-pointed, opening with the toolchain sentence.

The page closes with the [provenance line for
comparisons](../../communication-strategy/ai-disclosure.md#the-wording-by-page-kind).

## Writing about another community's tool

Never disparage the compared tool, and assume its maintainers are reading, per the [base-wide
rule](../../AGENTS.md#a-public-repository). The internal documents faithfully record what users
dislike about their tools, so three habits keep a page fair:

- **Attribute opinion as opinion**: a cited report of why a community steers away from a practice,
  not a jab at the tool.
- **Prefer the tool's own documentation for its own limits**: quoting GHC's manual on overlapping
  instances is fairer than paraphrasing a complaint.
- **Cut the sentence that reads as mockery**, even when it is true.

The enhances-not-replaces frame survives the comparison. Internal shorthand such as "dependency
injection without a container" can read on the site as CGP replacing the reader's tool or Rust's
traits, so every page's orientation states that CGP is a library on stable Rust, that a consumer
trait is an ordinary trait, and that the comparison is about where the ideas meet, per
[messaging.md](../../communication-strategy/messaging.md).

**Qualify bridge terms** in the sentence that uses them, per
[vocabulary.md](../../communication-strategy/vocabulary.md#words-and-framings-to-avoid):
compile-time structural reflection, the resume-in-place fragment of effect handlers, compile-time
and reflection-free dependency injection.

**Hold the vocabulary line.** Introduce the compared tool's term once, in the refresher, then let
the CGP side speak CGP. Never call a CGP construct a capability, even on the capabilities page.

Distil reactions to CGP; never link or quote them. Sentiment about the compared tool is cited;
sentiment about CGP is summarized without a thread or a name, per the [evidence
rule](../../communication-strategy/evidence.md).

## Code and verification

CGP code goes in the website's `example-code` crate, at `tests/comparisons/<page>.rs`, one file per
page and one module per heading, per the crate's [conventions](../site.md#the-example-code-crate),
with `tests/comparisons_tests.rs` as the section's entry point. A snippet shown as rejected by Rust,
such as overlapping impls failing with `E0119`, is a `trybuild` compile-fail fixture under
`tests/compile_fail/comparisons/`. Every wired context carries a `check_components!` assertion. Draw
CGP snippets from the internal document, which takes them from
[examples/](../../examples/README.md), in the modern idioms the [guides](../../cgp/guides/README.md)
teach.

Foreign snippets are compiled against a named toolchain before publication, recorded in the page's
Sources sentence, per the [related-work
rules](../../related-work/writing-guide.md#foreign-snippets). A snippet that cannot be run, because
the feature is a proposal or a research fork, says so beside the code.

Say when a syntax is version-specific, naming the older form, as the internal documents do: OCaml's
`match ... with effect` from 5.3, Scala's colon-form `given` from 3.6, Zig's lowercase type tags
from 0.14.

## The index page

The category has a hand-written index, because a reader holding one background needs routing to one
page. It says what the section is for in two sentences, naming Context-Generic Programming, then
routes by background with a short table from *what you know* to *the page to read*, grouped as the
internal [catalog](../../related-work/README.md) groups them, with Rust's own proposals first and
C++ policy-based design and *Traits without coherence* last. It closes with what every page shares:
a mapping into the reader's terms, code side by side, costs on both sides, and where their tool
wins.

## Titles and the author's read

A page's title is the compared concept's name, because that is what the reader searches for, with a
`description` that names the reader. It needs a separate `title` only when the heading runs past
about 60 characters. The section's label and URL use the reader's word, *Comparisons*, while
"related work" stays the internal directory's name.

The author reads two sections of every page in full before publication: *What each approach costs*
and *Where the other tool is the better choice*, per the [authorship
rule](../../communication-strategy/ai-disclosure.md#authorship-and-review-claims).

## Checking a draft

- **Read the page as a maintainer of the compared tool.** Every sentence about their tool is one
  they would accept as fair, with its source visible; cut or attribute any other.
- **Find the positioning that leaked**: any sentence telling the reader what to think of their own
  tool belongs to the internal document.
- **Check the qualified framings.** A page never says that CGP is the compared tool, such as "a DI
  framework", without the qualifier, because the reader would look for a feature CGP lacks. Search
  for "effect system", "reflection system", "DI framework", "specialization", "templates", and
  "capabilit", and confirm each occurrence is qualified or about the compared tool.
- **Find the section where the other tool wins**; if it is missing or folded into the costs, the
  page oversells to the audience least tolerant of it.
- **Check the frame**: the orientation says CGP is a library on stable Rust and consumer traits are
  ordinary traits, and nothing later implies the reader should abandon their tool.
- **Search for links into the knowledge base, a citation of an unpublished draft, and the agent
  skill.** The cost section links *Modularity Hierarchy* instead, where [the skill's
  placement](../../communication-strategy/claims.md#the-agent-skill) puts it.
- **Look for CGP taught again:** one paragraph of orientation and a link are enough.
- **Verify every snippet**: CGP code compiles in the `example-code` mirror with a check per wired
  context; foreign code compiles against the toolchain named in Sources, and that sentence is
  present.
- **Check the shape statements and the gloss**: every CGP snippet names its context shape, and
  "context" is glossed on first use in *In your terms*.
