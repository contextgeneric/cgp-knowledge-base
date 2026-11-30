# Try incoherent traits on stable Rust today with CGP

A post reading CGP against the Rust language-design discussion of
dictionary-passing style, incoherent traits, and contexts and capabilities, and arguing that CGP lets a
substantial fragment of those designs be tried on stable Rust today, at a stated cost, while a compiler
with explicit trait proofs would implement them directly.

- **URL**: https://contextgeneric.dev/blog/incoherent-rust-today/
- **Source**: `blog/2026-11-29-incoherent-rust-today.md` on `main` in the
  [website repository](https://github.com/contextgeneric/contextgeneric.dev), merged through PR #5
- **Date in filename**: 2026-11-29, the publication date the author set. The draft's file was dated
  2026-03-30, and the revisions carried 2026-11-25.
- **Author's note**: after the excerpt, a note says the author drafted the post in April after Boxy's and
  Nadrieril's March posts, held it for time and for the v0.8.0 work, and revised it before publication to
  follow the discussion since. The first draft was committed at the end of March; the author keeps
  "April" as a rough timeline.
- **Status**: Current
- **How it was made**: an agent's revision of the author's draft. The footnote says so, adds that
  the agent checked the code and claims, and links the disclosure's blog-post section.
- **Publication**: 2026-11-29, in the same merge as the documents it links: the revised *Rust's own
  proposals* and the new *Traits without coherence* comparison

## Why this post is different

**It is the only CGP writing aimed at the [language-design
reader](../../communication-strategy/readers.md#the-language-design-and-compiler-team-reader)**:
compiler-team members and the authors of Rust's design posts on traits and coherence, for whom
nothing needs simplifying and any imprecision shows. Every other post argues CGP is *useful*; this
one argues it is *evidence*.

**It is also the only post whose value decays.** The discussion it answers is dated, so its usefulness
depends on whether that conversation is live, which makes its timing a real decision.

## What it covers

Five movements, long because each is taken at the precision its audience expects:

- **The discussion it joins**, as the author's own reading of public material, with the caveat that
  the author may be missing context: Nadrieril's posts on explicit trait proofs and on traits carrying
  values, Boxy's *An Incoherent Rust*, and Tyler Mandry's context-and-capabilities work, each credited for
  its own contribution, read as three lines of work analyzed separately so one's feasibility does not decide
  another: the types team's Dictionary Passing Style Experiment in the compiler, Nadrieril's formal
  specification with **PolyMiniRust** as its target beside the accepted executable-specification goal, and
  the features explicit proofs would enable, with the work on cyclic trait impls. The post coins
  **Incoherent Rust** for the envisioned language.
- **A CGP primer for compiler-team readers:** no analogies or progressive disclosure, straight to
  provider traits with an explicit context parameter. It works the overlap level through serde's
  `Serialize`, redefined as a self-targeted component that `Person` wires, and links the coherence
  and type-level-tables pages for the detail. It then works the orphan level through a
  parameter-targeted `Serialize<T>`, and concedes that an existing trait cannot adopt the pattern
  without a breaking change.
- **Incoherent Rust desugared into CGP**, feature by feature: incoherent traits, named impls,
  incoherent trait bounds, binding an implementation to a struct by its context or by its provider,
  and contexts and capabilities, worked as an arena-allocating deserializer. The section that follows
  holds the post's sharpest idea: **the context type is the dictionary**, one top-level dictionary
  carrying the others. CGP code could therefore be desugared naturally into
  dictionary-passing style, such as Nadrieril's PolyMiniRust, where the dictionaries would need no
  instantiation order. Cycles, in a subsection of their own, are the exception: CGP's wiring rejects
  one with `E0275`, which the post presents as a use case for the cyclic-impl work, linking *Rust's own
  proposals* for the limit and its workaround.
- **Limitations, which make the post credible:** a `&self` context cannot supply mutable or owned
  values without interior mutability, and all bindings are declared in one place, so the nested
  dynamically scoped bindings *scoped impls* envision have no CGP equivalent short of something like
  inheritance. Centralized bindings may be a virtue, being easier to reason about, but are conceded as
  a restriction.
- **What CGP adds and the ideas it suggests:** named impls as first-class types and explicit context
  types, set against the author's own labelled sketches of how the proposals might extend, then
  incoherent functions, incoherent selfless traits written with Nadrieril's `#[selfless]` attribute,
  and abstract types built on them, as ideas for Incoherent Rust;
  a related-work paragraph that links the *Traits without coherence* comparison, with lessons drawn
  from Haskell, Cairo, Scala, modular implicits, and Boxy's sketch; and a conclusion split into what CGP
  solves, partially solves, and does not solve.

**The conclusion's close:** CGP is a testing ground for Incoherent Rust, not the compiler's mechanism; if these
features land, parts of the CGP library become unnecessary while its patterns stay valuable. The author would be
glad to work with the Rust compiler team on CGP's features, if the team is open to it, as a chance to bring CGP
and Incoherent Rust closer together. The post calls that collaboration an opportunity rather than a request, and
says that CGP remaining a language extension built as a library on top of Rust is a good outcome too. If explicit
trait proofs reach nightly, the author would like to try a temporary fork of Rust that implements CGP's features
in the compiler and desugars them into the dictionary-passing intermediate representation. The fork lasts only as
long as the experiment, which need not wait for Incoherent Rust's design. The post ends by thanking the authors
whose posts the discussion rests on. It also thanks Nadrieril and Boxy for reviewing its April draft, and
Nadrieril for clarifying his plans for formalizing and supporting explicit trait proofs in Rust.

## How it relates to the knowledge base

- **Concepts:** [coherence](../../cgp/concepts/coherence.md) and [consumer and provider
  traits](../../cgp/concepts/consumer-and-provider-traits.md), with the two-level bypass matching
  the tiers of the [modularity hierarchy](../../cgp/concepts/modularity-hierarchy.md);
  context-as-dictionary is [impl-side dependencies](../../cgp/concepts/impl-side-dependencies.md)
  for a reader who knows dictionaries; the capabilities section rests on [implicit
  arguments](../../cgp/concepts/implicit-arguments.md) and
  [`HasField`](../../cgp/reference/traits/has_field.md); the primer's wiring table is [type-level
  tables](../../cgp/concepts/type-level-tables.md); the provider bound to a struct is the
  value-carried provider of [higher-order providers](../../cgp/concepts/higher-order-providers.md);
  the abstract-types divergence is [abstract types](../../cgp/concepts/abstract-types.md); the arena
  example is the deserialization half of [modular
  serialization](../../examples/modular-serialization.md).
- **Related work:** [ML modules](../../related-work/ml-modules.md), [implicit
  parameters](../../related-work/implicit-parameters.md), [traits without
  coherence](../../related-work/traits-without-coherence.md), which takes this draft's Cairo
  material, and [Rust's own proposals](../../related-work/rust-language-proposals.md), which covers
  the proposals and draws on this draft's context-as-dictionary framing and limitations, and
  [algebraic effects](../../related-work/algebraic-effects.md), which takes the coeffect reading the
  post now points to.
- **Strategy:** the deep-dive playbook in [formats.md](../../communication-strategy/formats.md), not
  the release-announcement guide, and the comparison-piece rule that each compared design is shown as
  its authors would recognize it; the conversation is recorded in
  [evidence.md](../../communication-strategy/evidence.md#the-conversations-that-draw-attention).

**Context shapes.** The primer's first `Serialize` keeps the value as `Self`, so `Person` is a value
context; its fully incoherent `Serialize<T>` then moves the value into a parameter and makes the
context environmental, saying so where it happens; the `Name`, `Clone`, arena, and
`Greet` examples use environmental contexts, and `App` is an application context, per
[vocabulary.md](../../communication-strategy/vocabulary.md#qualifying-a-context-and-a-target).

## What it needed before publication

- **The documents it links.** The related-work paragraph links the *Traits without coherence*
  comparison, which merged with the post through PR #5, with the revised *Rust's own proposals*.
- **The concessions survive.** The limitations and what-CGP-does-not-solve sections are the most
  valuable content for this audience, which is mapping the boundary.
- **Publication mechanics, in place.** The front matter carries the slug `incoherent-rust-today`, the
  `deepdive` tag, and a written `description`, and the `<!--truncate-->` marker is in place, per the
  [conventions](README.md#publication-conventions).
- **The nightly crate merged with it.** `example-code-nightly` and its CI job in `test-deploy.yaml` reached
  `main` in the same merge, and [site.md](../site.md#the-example-code-crate) describes the crate beside
  `example-code`.
- **A last currency check** of the discussion before publication, since the project goal and the
  authors' blogs may move again.

The post's CGP snippets compile in the website's
[`example-code/tests/blog/incoherent_rust_today.rs`](https://github.com/contextgeneric/contextgeneric.dev/blob/main/example-code/tests/blog/incoherent_rust_today.rs).
The four sections that use the `Name` component keep Boxy's associated constant, whose `RealName`
calls `core::any::type_name` and so needs nightly's `const_type_name` feature; the post says so, and
they compile in
[`example-code-nightly/tests/blog/incoherent_rust_today.rs`](https://github.com/contextgeneric/contextgeneric.dev/blob/main/example-code-nightly/tests/blog/incoherent_rust_today.rs),
with the rejected struct-binding snippet as a compile-fail fixture there.

## Maintaining it

On 2026-11-29, after publication, the author revised passages of the conclusion in place, as an exception to the
rule below. The sentence on CGP's goal now says its patterns "could", rather than "should", become idiomatic Rust.
The collaboration paragraph drops CGP's risk of keeping its library encoding and says instead that remaining a
library is a good outcome. The fork lasts only as long as the experiment. The closing thanks also name Nadrieril's
and Boxy's review of the April draft and Nadrieril's clarification of his plans for explicit trait proofs.

On the same day, at the author's request, three sections regained CGP examples that a revision before publication
had replaced with prose, and their compiled counterparts returned to `example-code`:

- *Grouping named impls*: the `delegate_components!` block that declares the `MyAppSerde` aggregate provider.
- *Higher-order providers*: the `SerializeIterator` provider, with its `#[use_provider]` bound.
- *Type-level DSLs*: the Hypershell `Program` type for `echo hello world!`.

The sentences around each example now lead into it rather than repeat its comments, and the grouping example closes on
the one wiring entry a context needs.

The *Higher-order providers* sketch also writes its inner bound as `impl ItemSerializer: Serialize for T::Item`,
following Boxy's syntax for naming the impl that satisfies a bound. A new sentence after it says that making
`ItemSerializer` a parameter of `SerializeIterator` treats a named impl as a type, which the current designs do not
describe. The CGP paragraph now opens by saying that CGP needs no such extension, because its providers are already
types.

*Incoherent functions* also regained, at the author's request, its hand-written expansion of `do_stuff` and
`do_more_stuff`: the `DoStuff<T>` and `DoMoreStuff<T>` traits and their blanket implementations. The lead-in links
the `#[cgp_fn]` reference's *Under the hood* section. A sentence after the code says that `do_more_stuff` never
restates the `Name<T>` bound that `do_stuff` needs. The compiled counterpart returned to `example-code-nightly`,
beside the section's other code.

On 2026-11-30, at the author's request, the post's title changed from *Trying Incoherent Rust today with
Context-Generic Programming* to *Try incoherent traits on stable Rust today with CGP*, another exception to the
rule below. The old title could suggest that trying the design needs something exotic, such as nightly or a
compiler plugin, so the new one names stable Rust and CGP. It uses Boxy's term, incoherent traits, rather than
"incoherent trait impls", which would suggest that rustc accepts impls that break coherence. The slug is unchanged,
the announcement bar carries the new title, and the docs pages that link the post use it without "with CGP".

Later that day, at the author's request, the opening's first paragraph names the term the new title uses: Boxy's
post asks what Rust would look like if traits could opt out of coherence, "which it calls *incoherent traits*".
Before, the term first appeared in the Background section, below the excerpt.

Until it publishes, revise it freely, argument included. Once published, it is a dated artifact under
the [prohibition on rewriting](https://github.com/contextgeneric/contextgeneric.dev/blob/main/AGENTS.md#blog-posts), which matters more here because a
post about a live discussion dates fast; record the drift here instead. Record here too if the upstream
design work adopts, rejects, or supersedes any of its arguments, since that changes what the project
should say next.
