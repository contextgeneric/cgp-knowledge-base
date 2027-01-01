# Introduction

The Introduction is the docs root: it defines Context-Generic Programming in a few lines and routes
readers by question to the maintained pages.

- **URL:** <https://contextgeneric.dev/docs/>
- **Source:** [docs/index.md](https://github.com/contextgeneric/contextgeneric.dev/blob/main/docs/index.md)
- **Written from:** [messaging.md](../../communication-strategy/messaging.md) for the opening, and
  [vocabulary.md](../../communication-strategy/vocabulary.md) and [consumer and provider
  traits](../../cgp/concepts/consumer-and-provider-traits.md) for the terms
- **Status:** Current
- **How it was made:** revised by an agent using this base; the footer records the revision without
  attributing the original draft

## The page's job

The page decides where most readers of the documentation go. Its reader clicked *Docs* and wants to
know what CGP is and which page answers their question. It follows the [orientation
guide](../writing-guides/orientation.md), and has these parts:

- **The definition:** the tag line whole, what it lets a reader do, and the reassurance that CGP is
  a library on stable Rust. It gives no scenario and no code.
- **Four terms:** context, component, provider, and wiring, each glossed in a clause and linked to
  its glossary entry. They are the words every other page assumes, and the only teaching on the
  page.
- ***Start here*:** the path for a reader who wants to write code, in the order that the [site
  plan](../information-architecture.md#how-each-reader-moves-through-the-site) gives the working
  developer. The tutorial on a configuration file stands below the list, because it serves only a
  reader who has that problem.
- ***Find what you need*:** one line per destination, keyed on the reader's question.
- **The blog,** named last as a dated record, so newcomers are not routed to it.

## What to keep

- **Leave the maturity to the front page's cost section,** which one route links.
- **Keep the four glosses in step with the [glossary](glossary.md).**
- **Keep an ordinary trait implementation distinct from a provider** when describing the choice.
- **Leave out the CGP Patterns book,** a [legacy
  resource](https://github.com/contextgeneric/contextgeneric.dev/blob/main/AGENTS.md#legacy-resources).

## Checks

- **Check every route** when a page moves or a section is added.
