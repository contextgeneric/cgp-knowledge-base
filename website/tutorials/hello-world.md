# Hello World tutorial

The site's first-contact tutorial: a single page that gets a reader from an empty project to a working
context-generic function in a few minutes, teaching only one construct and one derive before the
payoff.

- **URL**: <https://contextgeneric.dev/docs/tutorials/hello>
- **Source**: [docs/tutorials/hello.md](https://github.com/contextgeneric/contextgeneric.dev/blob/main/docs/tutorials/hello.md)
- **Pages**: one, at `sidebar_position: 2` in the tutorials category
- **Status**: Current
- **How it was made**: drafted by the author and revised by an agent; level two of the four in
  [ai-disclosure.md](../../communication-strategy/ai-disclosure.md), with the provenance line for a
  drafted tutorial

## What it teaches

The tutorial starts a project with the `cgp` crate, imports the prelude, defines a `greet` function
with `#[cgp_fn]` taking `&self` and one `#[implicit] name: &str` argument, and defines a `Person`
struct with `#[derive(HasField)]` so `person.greet()` works with no wiring, trait impl, or
configuration. A second struct, `PersonWithAge`, then makes the point the tutorial exists for:
`greet` works unchanged on both, because it depends on a *field* rather than a type.

An explicitly optional ***Behind the scenes*** section shows the plain-Rust equivalent: a `HasName`
getter trait, a `Greet` trait with a blanket impl over any `T: HasName`, and a hand-written
`HasName for Person`. Two short parts follow. *What it costs to run* says that the macros write
ordinary traits, which the compiler resolves, so an implicit argument is a plain field read. *One
trait for every field* says that the real machinery uses the general `HasField` and not a getter for
each function, so a function and a struct from unrelated crates fit together in a third. The area
series links both parts instead of explaining them again.

## The teaching contract

**Objective.** A running program and one durable idea: a CGP function depends on the fields a context
has rather than its type, so one function serves many structs. Components, providers, and wiring are
not goals.

**Prerequisites.** Basic Rust and adding a dependency. It assumes no CGP knowledge and no comfort
with blanket implementations or generics: the optional section that uses them links the glossary. It
does not assume the reader has read the Introduction.

**Register and shape.** First-principles, on a **value context** whose component targets `Self`:
`Person` is the thing being greeted.

**Concept sequence.** Prelude, `#[cgp_fn]`, `#[implicit]`, `#[derive(HasField)]`, a second context, then
the optional desugaring. The reader sees a working program before any explanation of why it works, the
progressive disclosure [readers.md](../../communication-strategy/readers.md#the-comprehension-barriers)
prescribes. **The second context is the payoff and stays in that position**: earlier removes the
motivation, later loses the reader.

**Level of explanation.** Shallow in the body and moderate in the appendix. The body never mentions
consumer traits, provider traits, `Symbol!`, or `PhantomData`. The appendix shows a *simplified*
desugaring, a bespoke `HasName` trait rather than `HasField`, and says it is a simplification and
why. That two-level split is the main design of the tutorial; pushing real desugaring into the body
breaks the contract.

**Vocabulary.** "Implicit argument" alone is new in the body. "Context", "component", "provider",
and "wiring" do not appear, and the last section speaks of a trait with several implementations,
consistent with [vocabulary.md](../../communication-strategy/vocabulary.md).

## How it relates to the knowledge base

The constructs are [`#[cgp_fn]`](../../cgp/reference/macros/cgp_fn.md) with
[`#[implicit]`](../../cgp/reference/attributes/implicit.md) arguments and
[`#[derive(HasField)]`](../../cgp/reference/traits/has_field.md); the idea is [implicit
arguments](../../cgp/concepts/implicit-arguments.md), and the appendix's blanket impl is
[impl-side dependencies](../../cgp/concepts/impl-side-dependencies.md). The tutorial follows
[reading-context-fields](../../cgp/guides/reading-context-fields.md): an implicit argument, not a
getter trait, reads a context's own field.

Its reader is the first-contact skimmer in [readers.md](../../communication-strategy/readers.md),
and its claim that an implicit argument costs as little as a field read is the zero-cost strength in
[claims.md](../../communication-strategy/claims.md#the-strengths-worth-advertising). The nearest
verified code is the first function of the [area calculation
example](../../examples/area-calculation.md).

## Where it diverges from current CGP

**Nothing.** The appendix's `HasName` returns `&str` from a `String` field, as hand-written code.
The macro reads such a field through `AsRef::as_ref`, as
[`#[implicit]`](../../cgp/reference/attributes/implicit.md) says.

## Maintaining it

The author wrote the first version. By the author's decision of 2027-01-01, its examples, the order
of its steps, and its key moments stay, and the wording may change freely.

- **Resist additions.** The tutorial's value is that it is short enough to finish. Anything larger
  belongs in the [area calculation series](area-calculation.md) or the [storage
  tutorial](storage-backend.md), which the last section links.
- **Keep the second context,** which is the payoff, and the two-level split between the body and the
  appendix.
- **Keep the two headings that the area series links:** *What it costs to run* and *One trait for
  every field*.
- **The code and the output are checked.** `tests/tutorials/hello.rs` in the website's
  [`example-code` crate](../site.md#the-example-code-crate) has one module for each step, and one
  for the appendix.
