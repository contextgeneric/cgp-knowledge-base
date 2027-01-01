# Writing an explanation page

An explanation page makes a reader **understand** something about CGP that following a tutorial or
looking up a construct would not give them. Its reader has no editor open, so the page's whole job
is to leave them holding an idea they did not have, and able to repeat it.

This is the site's **Concepts** tier: one page per idea, mirroring the internal
[cgp/concepts/](../../cgp/concepts/README.md) catalog one to one, so every cross-cutting CGP idea
has a public page a reader can be sent to. Three of its pages take what the [front
page](../pages/front-page.md#the-essay) leaves out, and their entries in [the Concepts
record](../pages/concepts.md) are their specifications: *Bypassing coherence*, *Consumer and
provider traits*, and *Modularity Hierarchy*.

- **Where they live**: `docs/concepts/`, recorded in [pages/concepts.md](../pages/concepts.md)
- **Voice**: project voice, per
  [voice.md](../../communication-strategy/voice.md)
- **Raw material**: [cgp/concepts/](../../cgp/concepts/README.md), rewritten rather than copied
- **Downsides**: only a limit specific to the idea, as the [tone
  table](../../communication-strategy/messaging.md#tone-and-costs-by-surface) sets

## What an explanation page is not

- **Not a [tutorial](tutorial.md)**, which carries a reader step by step and withholds what they do
  not need yet. An explanation assumes nobody is following along, which frees it to take the long
  way round, discuss alternatives, and admit complications.
- **Not a [reference page](reference.md)**, which specifies a construct completely for a reader
  looking one thing up. An explanation names constructs but never enumerates their syntax.
- **Not the homepage**, which makes the idea click in one screen and a bounded essay. The homepage
  links down to these pages, and they do not re-earn the reader's attention.

## What every explanation page owes its reader

- **Answer "why", not "how do I".** The page organizes around a question a reader would ask aloud
  (*why can't Rust do this?*, *what is actually generated?*, *should I use this?*) and is finished
  when it is answered. If the next sentence would be "now add this to your `Cargo.toml`", the
  material belongs in a tutorial.
- **Explain the existing thing properly before improving on it.** CGP [enhances Rust's trait system
  rather than replacing it](../../communication-strategy/messaging.md), so a page that opens on
  coherence as a limitation has the argument backwards. The [RustLab
  transcript](../blog/rustlab-2025-coherence.md) is the model: it establishes that the trait
  system's global lookup gives Rust transitive dependency injection, so coherence is *correct*,
  before a word about working around it.
- **Be as long as the idea needs.** When a page covers less than its title suggests, say so near the
  top, in a sentence on how far it goes.
- **Show code as illustration, not as steps.** Snippets make an argument concrete and are read
  rather than typed; they may elide bodies with `/* ... */` and are never numbered as instructions.
- **State the idea's own limits, where it has any**: what the idea costs, or where it stops
  applying. Leave CGP's general costs to the evaluation pages.
- **Use the default backends.** An example that needs a concrete error or logger uses `anyhow` and
  `tracing`. Another backend appears only where the choice is the subject, as on *Modular error
  handling* and *Modular logging*.
- **End by routing, not by concluding.**

## Judgement and mechanism

- **A judgement is grounded, not personal.** Write "this is more machinery than a plain trait
  needs", not "I think". Where an argument depends on the author's reasons, state them impersonally
  and link the post or the transcript where he makes them.
- **Generated code may appear where showing it is the argument,** because a Rust programmer will not
  adopt what they cannot see through. Showing what a macro produces is explanation. Listing every
  form it accepts is reference.

## Turning a concept document into an explanation page

A concept document is a rewrite source, not a copy source. It is written for an agent that has
loaded the `/cgp` skill, so it uses "provider trait", "impl-side dependency", and `IsProviderFor` as
known vocabulary. Three transformations make it public:

- **Apply the vocabulary schedule**: defer or gloss the terms
  [vocabulary.md](../../communication-strategy/vocabulary.md) defers, and define the rest in plain
  language on first use.
- **Add the motivation the document assumes**: what the concept means and why it matters, with the
  concept as the subject of the opening.
- **Remove the internal machinery** (`DelegateComponent`, `IsProviderFor`, the `Symbol<…>` list)
  unless the page's subject *is* that machinery, in which case introduce it as the mechanism behind
  the model.

The synchronization rule binds the page and its document in both directions. A concept page may cut
a project's scenario down to what the concept needs; its code must still compile, and need not match
the project.

## The page shape

**The opening** states the page's own subject with a concrete case, and code follows within about
150 words. Test it by moving it to another concept page: a sentence that would fit there as well,
such as one on what CGP is in general, is not the opening. The opening paragraph names
**Context-Generic Programming** once beside a plain description and links the Introduction. It
echoes the tag line only on the pages whose subject is the choice of an implementation, per the
[naming rule](../../communication-strategy/messaging.md#the-naming-rule). An opening for *Handlers*
could read:

> A handler is one step of a computation: it takes an input and returns an output. In
> Context-Generic Programming (CGP), every step has the same interface. A context can therefore
> chain steps in its wiring, and replace one without a change to the others.

Every page carries a written `description` and a problem-oriented `title` in the reader's words, per
[formats.md](../../communication-strategy/formats.md#titles-first-lines-and-search), written in the
same edit as the opening.

**The body** develops the idea in as many sections as it takes, under the argument's own headings.
A page about constructs starts from the form that a reader would write, and shows what the macros
generate after that.

**The example** is the smallest one that carries the idea. Several concept pages can share a
program, and then each page sets up only the part it needs. [The record](../pages/concepts.md) names
the example of a page where a revision could pick another.

**The ending** has *What it costs* only where the idea has a cost or limit of its own. To test one,
ask whether the sentence would be true of CGP without this idea. A wiring table to maintain and a
long compiler error fail the test, and belong to the evaluation pages. The single error type of a
context and the final bindings of a namespace pass it.

The page closes with *Where to go next*, which has three or four links: the neighbouring concept,
the tutorial that puts the idea to work, and the group page of its constructs. Where a
[Projects](project.md) example page shows the idea in a running program, the list ends with it,
labelled *In practice:*, as a comparison is labelled *Comparison:*, once that page is published. A
blog post that develops the page's argument is labelled *Blog post:*.

Settle the owner of each question before writing. The concept page says why the design is so, and
the [group page](reference.md#the-group-page) says what the constructs share and which one to use.

## Checking a draft

- **State the page's organizing question** and check the page answers it, and only it; a second
  question is a second page.
- **Check the frame**: the page explains what Rust already does, correctly and sympathetically,
  before improving on it, the most common way a CGP explanation goes wrong.
- **Count the words before the first code.** More than about 150 need a reason in the page's entry
  in the record.
- **Read the opening as though it stood on another concept page.** A sentence that would fit there
  goes.
- **Test each sentence of *What it costs*** against the question above.
- **Read it through in natural style**: each sentence builds on the last.
- **Check each claim's scope** and the idea's own limits, and check the voice: no first person,
  judgements grounded.
- **Check what leaked in**: install steps, a numbered sequence to follow, syntax tables, or
  machinery that answers no question the page has raised. `DelegateComponent` appears in the trace
  on *Consumer and provider traits*, `IsProviderFor` on *Checking your wiring*, and neither on
  *Bypassing coherence*.
- **Verify every snippet** against the source and the `/cgp` skill, preferring code from the
  programs behind [examples/](../../examples/README.md).
