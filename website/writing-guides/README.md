# Website writing guides

This directory holds one guide per kind of page on the CGP website: what the page is for, what goes
on it and in what order, and what must not. The guides are prescriptive: they say how a page should
be written, while each page's record says what the page is now, as [the section
README](../README.md#records-and-specifications) describes. [Before writing a
page](#before-writing-a-page) says which of them a change needs, and [the reading
map](#the-reading-map) lists every guide.

## What every guide here assumes

These decisions hold across the site, taken from
[communication-strategy/](../../communication-strategy/README.md); a guide that contradicts one is
wrong:

- **Voice:** pages under `docs/` and the front page speak in the plain project voice, addressed to
  the reader, without first-person narration or an opinion attributed to a person; blog posts, the
  [release announcement](release-announcement.md) included, are first-person, in the author's warm,
  excited voice. The Contribute page's sponsorship section and the AI disclosure page's
  responsibility sentence are the two docs exceptions and stay in the author's voice. See
  [voice.md](../../communication-strategy/voice.md).
- **Frame:** CGP enhances Rust's trait system rather than replacing it. A page that presents CGP
  says so, with a sympathetic account of the trait system and the points that CGP is a superset of
  ordinary traits and a library on stable Rust. No page contradicts it. See
  [messaging.md](../../communication-strategy/messaging.md).
- **Name:** every page names Context-Generic Programming in full once, in its opening paragraph, and
  relates a short form of the tag line to its content only where its subject is choosing an
  implementation; only a page that presents the project states the line whole, and a generated
  category index carries the name in its `_category_.json` description. The skill pages and the
  published blog posts are exempt.
  [messaging.md](../../communication-strategy/messaging.md#the-naming-rule) owns the rule and its
  short forms; each guide says where its kind carries them.
- **Style:** every public page is written in natural-writing's natural style, unless its guide names
  another, which only [release-notes.md](release-notes.md) does, for pages a reader scans; the
  guides themselves stay in point-first style.
- **Backends:** an example that needs a concrete error or logger uses `anyhow` and `tracing`, unless
  the choice between libraries is the page's subject. See
  [messaging.md](../../communication-strategy/messaging.md#default-backends).
- **Offloading:** when a section outgrows its page, the explanation becomes a dedicated page that
  the shorter surface links, so each guide names the pages its subject offloads to.

## Before writing a page

The size of the change decides what to read. Each level adds to the one above it:

| Change | Read |
| --- | --- |
| **Correction:** a typo, a link, a stale fact, a snippet, or quoted output | The website's [AGENTS.md](https://github.com/contextgeneric/contextgeneric.dev/blob/main/AGENTS.md), the page's [record](../README.md#the-catalog), and the source that settles the fact; the base's [AGENTS.md](../../AGENTS.md) when the record changes too |
| **Revision:** part of a page, without a new claim | The guide for the page's kind, where it has one, and the strategy section behind the passage |
| **New page, rewrite, or new claim** | [messaging.md](../../communication-strategy/messaging.md), [voice.md](../../communication-strategy/voice.md), and the page kind's row of [the reading map](#the-reading-map), which gives reference, tooling, and release-notes pages a shorter set |

An edit that adds a claim always takes the third level. A page whose specification is in its record
has no guide to read. The levels cover this base's documents, so the skills that the website's
AGENTS.md asks for still apply, such as `/cgp` before a snippet.

Two rules apply before a page is added:

- Read [information-architecture.md](../information-architecture.md) before adding or moving a page.
- Write the specification before adding a page of a kind the site has not published: in the page's
  own record when it will stay the only one of its kind, and otherwise in a new guide.

## Layering the depth

A public page covers its whole subject and keeps it approachable through layers rather than
omission. These rules govern public pages, not the knowledge base's documents:

- Cover everything the subject supports; let the layers set the order a reader meets things, and
  resolve the tension with structure rather than omission.
- Cover every syntax form, option, and default a construct accepts on its reference page, which is
  the only public source for it.
- Say what replaced a legacy form, and put an advanced form lower on the page rather than off it.
- Carry an idea completely on an explanation page, including the hard parts.
- Let a tutorial select its material, deferring what it leaves out to a linked page.
- Enumerate forms against the parser, not the previous draft, and say when forms combine.

## Checks for substance

Run these four checks on each page before the checks of natural style. They come from the optional
`/clarity` skill, and find sentences that are correct and tell the reader nothing:

- **Mechanism:** a sentence on importance or flexibility names the code or the result that shows it.
  Otherwise it goes.
- **Actor:** a sentence names who acts, such as the macro, the compiler, or the reader. "The
  separation" and "the choice" do not act.
- **Removal:** a paragraph that could stand on another page unchanged is cut.
- **Ending:** the page stops at its last useful thought.

Natural style stays the style of the pages. The repeated form of reference pages stays as well,
because it helps a reader to find a part again.

## Replacing internal links

A published page never links into the knowledge base, outside [the
exceptions](https://github.com/contextgeneric/contextgeneric.dev/blob/main/AGENTS.md#links). When a
page is written from an internal document, each kind of link in it has a fixed replacement:

| Internal link target | Public replacement |
| --- | --- |
| `cgp/reference/…` | The construct's page under `/docs/reference/`, or the page of its group for what several constructs share |
| `cgp/concepts/…` | The Concepts page of the same name, or a sentence where none exists |
| `cgp/guides/…` | None. Fold the recommendation into the sentence that needs it, or into *When to use it* on the [group page](reference.md#the-group-page) of the reference. |
| `cgp/errors/…` | The class's section of `/docs/reference/errors` |
| `cgp/implementation/…` | None. A reference page links the source on GitHub. |
| `examples/…` | The tutorial or the Projects example page with the same scenario, or the code inline |
| `related-work/…` | The comparison page under `/docs/comparisons/` |
| `projects/…` | The page in the Projects section, or nothing where it has no public page |
| `website/blog/…` | The live post, at the section that makes the point |
| `cargo-cgp/…` | The page under `/docs/tooling/cargo-cgp/`; `cargo cgp check` links `/docs/tooling/cargo-cgp/check` |
| `communication-strategy/…` | Dropped |

## The reading map

Each row names what a new page, a rewrite, or a new claim needs beside the guide, messaging.md, and
voice.md. A page that makes a claim its row does not cover needs the document that owns the claim,
which is [claims.md](../../communication-strategy/claims.md) for what CGP is good for.

Reference, tooling, and release-notes pages make few claims about CGP, so even a new one reads a
shorter set in place of messaging.md and voice.md: [the tone
table](../../communication-strategy/messaging.md#tone-and-costs-by-surface), [the naming
rule](../../communication-strategy/messaging.md#the-naming-rule), [the
terms](../../communication-strategy/vocabulary.md#terms-to-use), [the words to
avoid](../../communication-strategy/vocabulary.md#words-and-framings-to-avoid), and [the
register](../../communication-strategy/voice.md#the-register).

| Page kind | Guide or specification | Strategy sections |
| --- | --- | --- |
| Front page | [front-page.md](../pages/front-page.md) | [claims.md](../../communication-strategy/claims.md), whole; [readers by role](../../communication-strategy/readers.md#readers-by-role-and-point-of-contact); [the conversion ladder](../../communication-strategy/formats.md#the-conversion-ladder) |
| Introduction, Quickstart, Resources, AI overview | [orientation.md](orientation.md) and the page's record | [Readers by role](../../communication-strategy/readers.md#readers-by-role-and-point-of-contact); [the conversion ladder](../../communication-strategy/formats.md#the-conversion-ladder) |
| Overview | [overview.md](../pages/overview.md) and [orientation.md](orientation.md) | [The problems](../../communication-strategy/claims.md#the-problems-cgp-removes); [the strengths](../../communication-strategy/claims.md#the-strengths-worth-advertising) |
| Contribute | [contribute.md](../pages/contribute.md) and [orientation.md](orientation.md) | [The contribution policy](../../communication-strategy/ai-disclosure.md#contributions-from-outside-the-project); [the contributor's profile](../../communication-strategy/readers.md#the-contributor-directing-an-agent) |
| Concepts | [explanation.md](explanation.md) and the page's entry in [concepts.md](../pages/concepts.md) | [Openings](../../communication-strategy/claims.md#openings); [the comprehension barriers](../../communication-strategy/readers.md#the-comprehension-barriers); [the qualifiers](../../communication-strategy/vocabulary.md#qualifying-a-context-and-a-target) and [deferred terms](../../communication-strategy/vocabulary.md#terms-to-defer) |
| *Modularity Hierarchy* | [Its entry](../pages/concepts.md#modularity-hierarchy) and [explanation.md](explanation.md) | The Concepts row, with [when not to use CGP](../../communication-strategy/claims.md#when-not-to-reach-for-cgp) and [the objections](../../communication-strategy/claims.md#the-objections-readers-bring) |
| Tutorials | [tutorial.md](tutorial.md) and the series' [contract](../tutorials/README.md) | The Concepts row, with [the canonical examples](../../communication-strategy/voice.md#canonical-examples-diagrams-and-diffs) |
| Reference | [reference.md](reference.md) | The shorter set, with [the qualifiers](../../communication-strategy/vocabulary.md#qualifying-a-context-and-a-target); for a group page, also [the comprehension barriers](../../communication-strategy/readers.md#the-comprehension-barriers) |
| Glossary, compile errors | [glossary.md](../pages/glossary.md), [compile-errors.md](../pages/compile-errors.md) | The shorter set |
| `cargo-cgp` | [tooling.md](../pages/tooling.md) | The shorter set, with [the compile-error problem](../../communication-strategy/claims.md#long-compiler-errors) |
| Release notes | [release-notes.md](release-notes.md) | The shorter set |
| Comparisons | [related-work.md](related-work.md) | [The comparison piece](../../communication-strategy/formats.md#the-comparison-or-positioning-piece); [readers by prior model](../../communication-strategy/readers.md#readers-by-prior-mental-model); [when not to use CGP](../../communication-strategy/claims.md#when-not-to-reach-for-cgp) and [the objections](../../communication-strategy/claims.md#the-objections-readers-bring) |
| Projects | [project.md](project.md) and the project's [plan](../projects/README.md) | [The strengths](../../communication-strategy/claims.md#the-strengths-worth-advertising); [the qualifiers](../../communication-strategy/vocabulary.md#qualifying-a-context-and-a-target) |
| Knowledge-base pages, AI disclosure | [knowledge-base.md](../pages/knowledge-base.md), [ai-disclaimer.md](../pages/ai-disclaimer.md) | [ai-disclosure.md](../../communication-strategy/ai-disclosure.md), whole |
| Release posts | [release-announcement.md](release-announcement.md) | [The release announcement](../../communication-strategy/formats.md#the-release-announcement); [the strengths](../../communication-strategy/claims.md#the-strengths-worth-advertising); [revising a human draft](../../communication-strategy/ai-disclosure.md#revision-of-human-written-drafts) |
| Other posts | The [publication conventions](../blog/README.md#publication-conventions) | [The blog deep-dive](../../communication-strategy/formats.md#the-blog-deep-dive); the profile in [readers.md](../../communication-strategy/readers.md) that the post addresses; [revising a human draft](../../communication-strategy/ai-disclosure.md#revision-of-human-written-drafts) |

A new title or description also follows [seo.md](../seo.md#titles-and-descriptions), and a new
footer [the wording by page
kind](../../communication-strategy/ai-disclosure.md#the-wording-by-page-kind). The skill pages have
no row, because nobody revises them here.

## Where a guide's authority stops

A guide governs a page kind's shape and content, not the CGP facts on the page or the site's
mechanics. Every snippet and claim about CGP follows the [synchronization
rule](../../AGENTS.md#the-synchronization-rule) and is verified against the source and the `/cgp`
skill, drawing on the programs behind [examples/](../../examples/README.md) where possible. The
build, navigation, and deployment constraints are in [site.md](../site.md#how-the-site-is-built);
a guide that would need new site machinery raises it with the user, because the project [decided
against it](../blog/new-website.md). The rules for every page are in the website repository's
[AGENTS.md](https://github.com/contextgeneric/contextgeneric.dev/blob/main/AGENTS.md).
