# Comparisons

Comparisons places CGP among related ideas for a reader who arrives knowing one: one page per
related-work document, plus an index that routes by background.

- **URL:** <https://contextgeneric.dev/docs/comparisons/>
- **Source:** [docs/comparisons/](https://github.com/contextgeneric/contextgeneric.dev/tree/main/docs/comparisons)
- **Status:** Current: the index and all twelve pages are written, each with its `example-code`
  mirror, and revised against the naming rule and the
  [comparison guide](../writing-guides/related-work.md)
- **How it was made:** ported by an agent from [related-work/](../../related-work/README.md); level
  one of the four in [ai-disclosure.md](../../communication-strategy/ai-disclosure.md). The author
  has read each page's two judging sections, per the [authorship
  rule](../../communication-strategy/ai-disclosure.md#authorship-and-review-claims).

## What it covers

The section is a top-level category at `docs/comparisons/`, labelled *Comparisons*, at position 8.
Every page follows the shape [writing-guides/related-work.md](../writing-guides/related-work.md)
specifies: an orientation paragraph that names Context-Generic Programming, links the Introduction,
and relates a short form of the tag line; an *In your terms* table that glosses "context" on first
use; a compressed refresher of the compared idea; the CGP side beside it; what each approach costs,
with the canonical `cargo cgp check` sentence on every page but *ML modules* and *Policy-based
design*; where the other tool is the better choice; what to expect that differs; onward routing;
Sources, opening with the toolchain sentence; and the comparison variant of the provenance note.

The sidebar follows the internal catalog's order: *Rust's own proposals*, then *Type classes*, *ML
modules*, *Implicit parameters*, *Algebraic effects*, and *Row polymorphism*, then *Dependency
injection*, *Dynamic dispatch*, *Reflection*, and *Capabilities*, and last *Policy-based design* and
*Without coherence* (*Traits without coherence*).

Fourteen concept pages end *Where to go next* with one entry per relevant comparison, labelled
*Comparison:*; *Dispatching*, *Monadic handlers*, *Namespaces*, *Type-level DSLs*, and *Recovering
`Send` bounds* carry none.

### What each page must preserve

Every page explains its analogy point first, with explicit limits:

- **Algebraic effects:** dependency checking against effect typing; normal return against a
  termination guarantee.
- **Capabilities:** fixed wiring against runtime authority; confinement stays with the value type
  and the enforcement environment.
- **Dependency injection:** provider selection against object construction and lifecycle management.
- **Dynamic dispatch:** dynamic typing against runtime polymorphism; coexistence with trait objects.
  It follows one greeting through the families of dispatch: names looked up in JavaScript and Python
  objects, with one level of JavaScript prototype; method tables in Java, Rust `dyn`, and Go,
  leaving C++ and multiple dispatch to the knowledge-base document; and method reuse across fields,
  which method tables reach only through other features. CGP answers each piece with a consumer
  trait, providers reading `#[implicit]` fields, a table on the context, checks that reject the
  wrong greeter and the missing entry, and an aggregate provider as the prototype; it chooses
  methods only, and supports the front page's zero-cost feature, which links it.
- **Implicit parameters:** Scala's scoped givens, Haskell's named implicit parameters, and global
  type-class instances kept apart; CGP keeps Rust's coherence checks.
- **ML modules:** associated-type selection against sealing; scoped selection in modular implicits;
  the Functoria analogy limited to provider assembly; `ScaledArea` needs an explicit inner provider,
  because `new` adds no `UseContext` default.
- **Policy-based design:** nondependent checks at definition against dependent checks at
  instantiation; concepts and policy aliases acknowledged; const generics and runtime polymorphism
  stay available beside CGP; the greeting uses `this->` for dependent-base lookup. The three C++
  examples were compiled and run with GCC 15.2.0 in C++23 mode.
- **Reflection:** role correspondences rather than language-feature equivalence.
- **Row polymorphism:** predicate-based rows against a row kind and against row inference.
- **Rust's own proposals:** proposal syntax against runnable Rust; what CGP cannot infer or nest;
  the `E0275` limit on a provider that needs its own instance, beside the cycles work.
- **Type classes:** scoped coherence against global uniqueness; where a canonical instance is the
  simpler choice.

### Traits without coherence

This is the one page that compares several systems on one question: how each chooses among several
impls of one trait. This entry is its specification, which adjusts the [comparison guide's
shape](../writing-guides/related-work.md#the-page-shape):

- **Its scope is the question alone.** Each system gets one short snippet in its own language and
  links its own comparison page where the site has one, so each keeps one full account.
- **The families of answer organize it, not the systems:** one answer for the whole program, and a
  search of what is in scope at the call, beside CGP's choice fixed on a type. *The idea* has one
  subsection per system, and *How CGP expresses it* is one section.
- **The opening names the question and the systems,** and says that CGP keeps Rust's coherence rules
  while each context chooses its providers.
- ***In your terms* has one row per system:** how it resolves the choice, where the choice lives,
  and the CGP construct that plays the same part.
- **The costs and the other systems' wins have one entry per system,** each as its community states
  it.
- **Sources has one toolchain sentence per language,** and a sentence for a snippet that cannot run.
  The Cairo snippet and its `E2313` errors are quoted as Cairo 2.21.0 runs them.
- **The title names the question,** with a `description` that names the reader and a short sidebar
  label.

### Examples and context shapes

The overview distinguishes compiled examples from documentation-checked and proposal examples. The
context shape is stated in prose beside the code on every page: the encoder pair wires
environmental, parameter-targeted contexts (`ApiServer`, `Firmware`, `AppA`, `AppB`); the greeter
and error examples environmental, self-targeted ones; the area, rectangle, person, and cast examples
value contexts.

## How it relates to the knowledge base

Each page derives from the internal document of the same name under
[related-work/](../../related-work/README.md), which stays the source of truth and names the page it
feeds under its Sources heading. The port applied the guide's four transformations: the internal
*Presenting CGP* sections became the *In your terms* tables and the *What to expect that differs*
sections; the refreshers were compressed; every internal link was repointed to a Concepts,
reference, tutorial, or blog page; and Sources were kept. Three documents took points from the
[incoherent-Rust post](../blog/incoherent-rust-today.md) while it was a draft, and none of them
names the draft as the source of those points. *Rust's own proposals* states the
context-as-dictionary framing and the single-context limits as the project's analysis, and
attributes to the [RustLab transcript](../blog/rustlab-2025-coherence.md) what the transcript
argues. *Traits without coherence* states the draft's reading of Cairo as the project's analysis,
and the algebraic-effects page states its coeffect reading the same way. *Rust's own proposals* and
*Traits without coherence* also cite the post's sections and list it under *Where to go next*, in
citations that reached `main` with the post.

**The pages' CGP code differs from the internal documents' in two places,** so a later
synchronization should not "fix" it:

- **The encoder pair replaces `cgp-serde`'s providers.** Where the type-classes,
  implicit-parameters, and Rust-proposals documents show `UseSerde` and `SerializeBytes` on
  `cgp-serde`'s `ValueSerializer`, the pages show `EncodeWithDisplay`, `EncodeBytes`, and
  `EncodeAsHex` on the `CanEncode<Value>` component from
  [claims.md](../../communication-strategy/claims.md#the-problems-cgp-removes), which compiles
  without `serde`.
- **The reflection page's example is a local field writer,** `WriteFields` over a `FieldsWriter`
  recursion producing a JSON-like string, modeled on `cgp-serde`'s `SerializeRecordFields` and
  linking it.

The foreign-language snippets come from the internal documents, whose Sources sections record their
verification toolchains; a prose revision does not imply a snippet was recompiled.

## Where it diverges

Nothing is stale. *ML modules* and *Policy-based design* describe `cargo cgp check` in words of
their own, where the guide asks for the canonical sentence unchanged. Two things decay on their own:

- The reflection page describes Rust's nightly `type_info` API, marked unstable; a revision re-reads
  [tracking issue #146922](https://github.com/rust-lang/rust/issues/146922) and the project goal.
- Every page pins the toolchains that compiled its foreign snippets (GHC 9.10, Scala 3.8.4, OCaml
  5.5.0, Cairo 2.21.0, Koka 3.2.3, Flix 0.76.0, Zig 0.16, PureScript 0.15.15, Agda 2.8.0, Lean
  4.34.0, GCC 15.2.0, `cap-std` 3, and for *Dynamic dispatch* Node 25.4.0, Python 3.14.10, OpenJDK
  25.0.5, and Go 1.27.4), which the internal documents own.

## Maintaining it

- The pages are bound to their internal documents, and to the compared tools, by the
  [synchronization rule](../../AGENTS.md#the-synchronization-rule): a change to how Scala resolves a
  `given` updates the document and the page together.
- The CGP code has a mirror in `example-code/tests/comparisons/`, one file per page, with the RFC
  1210 specialization snippet as a compile-fail fixture confirming it is rejected on stable.
- **Do not reintroduce positioning prose;** a sentence telling the reader which intuitions to build
  on belongs to the internal document.
- **Do not soften or fold away the section where the other tool wins.**
- **Do not let a sentence about another community's tool read as mockery;** attribute the opinion
  with its citation or cut it.
