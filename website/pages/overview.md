# Overview

The Overview is the feature tour: it shows each headline feature working and sends the reader to the
page that explains it.

- **URL:** <https://contextgeneric.dev/docs/overview>
- **Source:** [docs/overview.md](https://github.com/contextgeneric/contextgeneric.dev/blob/main/docs/overview.md)
- **Written from:**
  [messaging.md](../../communication-strategy/messaging.md#the-headline-feature-set) for the
  features, [claims.md](../../communication-strategy/claims.md) for the problems, and the
  [profile-picture example](../../examples/profile-picture.md) for the scenario
- **Status:** Current
- **How it was made:** written by an agent from this base, level one of the four in
  [ai-disclosure.md](../../communication-strategy/ai-disclosure.md)

## The page's job

The page expands what the front page states in a card or a tile. Each section leads from a problem
the reader may have to an example, so a reader who followed a card reads one connected explanation.
It follows the [orientation guide](../writing-guides/orientation.md), and has these parts, in this
order:

- **The opening:** the problem the tour answers, the name and the tag line, what the tour covers, a
  pointer for a newcomer to *Still Ordinary Rust*, and a link to the Quickstart. It says once that
  the examples are fragments of compiled programs, and what they leave out.
- **Key features:** the five headline features, under their titles word for word and in their order.
  Each opens with its problem and says first where plain Rust already handles a case. One compiled
  example of about fifteen lines follows, then a link to the page that
  [seo.md](../seo.md#the-tag-line-and-the-features) names as the feature's owner.
- **Beyond choosing implementations:** abstract types, extensible records and variants, composable
  handlers, namespaces, and higher-order providers, in one or two sentences each, with a link to the
  Concepts page and no code. A first-time reader would otherwise meet more constructs than the tour
  can explain.
- **The problems it solves:** a table from each problem in
  [claims.md](../../communication-strategy/claims.md#the-problems-cgp-removes), in the reader's
  words, to the Concepts page that answers it.
- **Where to go next:** the Quickstart and Hello World, the Concepts, the comparisons, and the
  reference. One sentence links *Modularity Hierarchy* and the front page's costs, which is all the
  page says about them.

## What to keep

- **One scenario runs through the headline features:** the [object-storage
  example](../../communication-strategy/voice.md#canonical-examples-diagrams-and-diffs), under the
  names that the `cgp` README and the [storage tutorial](../tutorials/storage-backend.md) use. Its
  methods are synchronous, and the page says once that a real client would be async.
- **Each section keeps its condition.** Wiring checks nothing until a component is used or checked,
  and *Type-Safe Wiring* names `delegate_and_check_components!` as the one-step form. Portability
  depends on the providers chosen.
- **The abstract-types item carries its payoff:** the error type stops being a parameter that every
  layer carries.
- **Link each subject's owner** instead of explaining it again here.

## Checks

- **Compile the examples.** They are in the [`example-code`
  crate](../site.md#the-example-code-crate) as `tests/overview.rs`, with stand-ins for the clients
  and the pool. The rejected program is a fixture under `tests/compile_fail/overview/`, and the
  quoted `cargo cgp check` output is recaptured from it after a `cgp` or `cargo-cgp` change.
- **Compare the page with its sources:** each feature title with messaging.md, and the table with
  every problem in claims.md.
- **View it at phone width in both themes,** where long signatures scroll inside their block.

## What is owed

- **The problems table** lacks three problems: a provider chosen at runtime, building an
  application, and enum variants with their own handlers.
- **The opening** still says that the examples show "where the approach has limits".
- ***Abstract Over Every Dependency*** covers the error type alone, while the feature's wording also
  names logging. It moves to the port parser with `anyhow` and `tracing`, as [the main
  examples](../../communication-strategy/voice.md#canonical-examples-diagrams-and-diffs) set, and
  the object storage keeps the features before it.
