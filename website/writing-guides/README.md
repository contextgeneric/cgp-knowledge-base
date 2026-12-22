# Website writing guides

This directory holds one guide per kind of page on the CGP website: what the page is for, what goes on
it and in what order, and what must not. The guides are prescriptive: they say how a page should be
written, while each page's record says what the page is now, as
[the section README](../README.md#records-and-specifications) describes. Read the guide for the page's
kind first, then the page's record.

## What every guide here assumes

Five decisions hold across the site, taken from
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
  relates a short form of the tag line to its content or leaves the line out; only a page that
  presents the project states the line whole, and a generated category index carries the name in its
  `_category_.json` description. The skill pages and the published blog posts are exempt.
  [messaging.md](../../communication-strategy/messaging.md#the-naming-rule)
  owns the rule and its short forms; each guide says where its kind carries them.
- **Style:** every public page is written in natural-writing's natural style, unless its guide names
  another, which only [release-notes.md](release-notes.md) does, for pages a reader scans; the guides
  themselves stay in point-first style.
- **Offloading:** when a section outgrows its page, the explanation becomes a dedicated page that the
  shorter surface links, so each guide names the pages its subject offloads to.

## Before writing a page

A page starts from its guide and its record:

- Read the page's guide and the page's own record, and read
  [information-architecture.md](../information-architecture.md) before adding or moving a page.
- Write the specification before adding a page of a kind the site has not published: in the page's
  own record when it will stay the only one of its kind, and otherwise in a new guide.
- Name each section with a short topic label, following the headings rule of the optional
  `/point-first-writing` skill.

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

## Replacing internal links

A published page never links into the knowledge base, outside [the
exceptions](https://github.com/contextgeneric/contextgeneric.dev/blob/main/AGENTS.md#links). When a
page is written from an internal document, each kind of link in it has a fixed replacement:

| Internal link target | Public replacement |
| --- | --- |
| `cgp/reference/…` | The construct's page under `/docs/reference/` |
| `cgp/concepts/…` | The Concepts page of the same name, or a sentence where none exists |
| `cgp/guides/…` | None. Fold the recommendation into the sentence or the *When to use it* section that needs it. |
| `cgp/errors/…` | The class's section of `/docs/reference/errors` |
| `cgp/implementation/…` | None. A reference page links the source on GitHub. |
| `examples/…` | The tutorial or the Projects example page with the same scenario, or the code inline |
| `related-work/…` | The comparison page under `/docs/comparisons/` |
| `projects/…` | The page in the Projects section, or nothing where it has no public page |
| `website/blog/…` | The live post, at the section that makes the point |
| `cargo-cgp/…` | The page under `/docs/tooling/cargo-cgp/`; `cargo cgp check` links `/docs/tooling/cargo-cgp/check` |
| `communication-strategy/…` | Dropped |

## The catalog

Register a new guide here in the same change that adds it, and in [../../summary.md](../../summary.md).

- [explanation.md](explanation.md): the Concepts pages: what each owes its reader, and how a concept
  document becomes one.
- [tutorial.md](tutorial.md): the tutorials: the two registers, what each owes its reader, the
  Diátaxis rules kept and rejected, and the teaching contract a record states.
- [release-announcement.md](release-announcement.md): the release posts, in the author's voice: the
  two readers, the clear lead, the parts, the breaking-changes obligation, and what publication fixes.
- [release-notes.md](release-notes.md): the dated release-notes pages, in point-first style: the two
  layers with the release documents, the sources and which one decides, the page's parts in order,
  the entry form, and the checks against the diff.
- [project.md](project.md): the Projects section: the page kinds, the example page as a short
  tutorial, the reference and limitations pages, the link map, and verification against the
  project's repository.
- [reference.md](reference.md): the construct reference: the layered page, the granularity and
  consolidations, re-pointed links, and the conventions the pages follow.
- [orientation.md](orientation.md): the rules that the routing pages share.
- [related-work.md](related-work.md): the comparison pages: the port from the related-work
  documents, the page shape, writing about another community's tool, and verifying code in two
  languages.

A page that is the only one of its kind, and a section that one guide would serve alone, has no
guide here. Its record under [pages/](../pages/README.md) holds its specification.

## The reading map

**Before revising a page, read the shared set below and the row for the page's kind.** Each row names
the sections of the communication strategy and of [seo.md](../seo.md) its kind of page draws on, so a
writer reads those rather than every document. A row is the minimum: when a page makes a claim the
row's sections do not cover, such as a new argument for what CGP is good for, read the document that
owns the claim in full.

### Every page kind

Every row starts from the same reading:

- **The message:** [messaging.md](../../communication-strategy/messaging.md), whole, which sets the
  page's tone and costs by its surface and holds the tag line, the naming rule, and the features.
- **The reader:** [naming the reader](../../communication-strategy/readers.md#naming-the-reader),
  the first decision for any page.
- **The words:** [the terms](../../communication-strategy/vocabulary.md#terms-to-use), including the
  two `cargo-cgp` sentences and the names of the knowledge base and the agent skill, and [the words
  to avoid](../../communication-strategy/vocabulary.md#words-and-framings-to-avoid).
- **The voice:** [voice.md](../../communication-strategy/voice.md), whole.
- **The name and the tag line in search:** [Own the name](../seo.md#the-tag-line-and-the-features) and
  [The tag line orients the reader](../seo.md#the-tag-line-and-the-features).
- **The front matter:**
  [the title and description levers](../seo.md#titles-and-descriptions)
  and [the titles and openings rules](../../communication-strategy/formats.md#titles-first-lines-and-search).
- **Provenance:** [the provenance note](../../communication-strategy/ai-disclosure.md#linking-to-it-from-a-page).

The skill pages have no row: they are published from the agent skill, nobody revises them here, and
the naming rule exempts them.

### The front page and the Overview

- **Specification:** [front-page.md](../pages/front-page.md) and
  [overview.md](../pages/overview.md), with [orientation.md](orientation.md) for the Overview.
- **Style:** natural style for both, as for every page.
- **Strategy:** [claims.md](../../communication-strategy/claims.md)'s
  [openings](../../communication-strategy/claims.md#openings),
  [the problems](../../communication-strategy/claims.md#the-problems-cgp-removes),
  [the strengths](../../communication-strategy/claims.md#the-strengths-worth-advertising),
  [the objections](../../communication-strategy/claims.md#the-objections-readers-bring), and
  [when not to reach for CGP](../../communication-strategy/claims.md#when-not-to-reach-for-cgp);
  [readers by role](../../communication-strategy/readers.md#readers-by-role-and-point-of-contact);
  [the conversion ladder](../../communication-strategy/formats.md#the-conversion-ladder); and
  [CGP's reception](../../communication-strategy/evidence.md#cgps-reception).
- **SEO:** [the off-site metadata](../seo.md#titles-and-descriptions), for the front page's
  own title, and [raise the click-through rate](../seo-findings.md#impressions-and-clicks).

### Concept pages

- **Guide:** [explanation.md](explanation.md), in natural style.
- **Strategy:** [openings](../../communication-strategy/claims.md#openings) and [the
  problems](../../communication-strategy/claims.md#the-problems-cgp-removes); [readers by Rust
  experience](../../communication-strategy/readers.md#readers-by-rust-experience) and [the
  comprehension barriers](../../communication-strategy/readers.md#the-comprehension-barriers);
  [qualifiers](../../communication-strategy/vocabulary.md#qualifying-a-context-and-a-target) and
  [deferred terms](../../communication-strategy/vocabulary.md#terms-to-defer); and
  [voice.md](../../communication-strategy/voice.md#simulating-the-reader), whole.
- **SEO:** [adding a page](../seo.md#one-page-per-question),
  for the coherence page's title, and
  [the internal linking](../seo.md#internal-linking).

### Tutorials

- **Guide:** [tutorial.md](tutorial.md).
- **Strategy:**
  [readers by Rust experience](../../communication-strategy/readers.md#readers-by-rust-experience),
  [the comprehension barriers](../../communication-strategy/readers.md#the-comprehension-barriers),
  and [the teaching discipline](../../communication-strategy/readers.md#the-teaching-discipline);
  [qualifiers](../../communication-strategy/vocabulary.md#qualifying-a-context-and-a-target) and
  [deferred terms](../../communication-strategy/vocabulary.md#terms-to-defer);
  [openings](../../communication-strategy/claims.md#openings);
  [the conversion ladder](../../communication-strategy/formats.md#the-conversion-ladder);
  [what we watch](../../communication-strategy/evidence.md#what-we-watch),
  for the activation measure; and
  [voice.md](../../communication-strategy/voice.md#simulating-the-reader), whole.
- **SEO:** the shared set.

### Reference pages, the glossary, and the error catalog

- **Guide:** [reference.md](reference.md).
- **Strategy:** [qualifiers](../../communication-strategy/vocabulary.md#qualifying-a-context-and-a-target),
  [deferred terms](../../communication-strategy/vocabulary.md#terms-to-defer),
  and, for the glossary, [the public page it feeds](../../communication-strategy/vocabulary.md#the-public-glossary);
  and [the comprehension barriers](../../communication-strategy/readers.md#the-comprehension-barriers).
- **SEO:** [adding a page](../seo.md#one-page-per-question),
  for one page per question, and
  [the internal linking](../seo.md#internal-linking).

### `cargo-cgp` pages

- **Specification:** [tooling.md](../pages/tooling.md).
- **Strategy:** [reading the error
  messages](../../communication-strategy/readers.md#reading-the-error-messages); [the compile-error
  problem](../../communication-strategy/claims.md#long-compiler-errors) and [the agent skill's
  placement](../../communication-strategy/claims.md#the-agent-skill).
- **SEO:** [coding agents](../seo.md#coding-agents).

### Comparison pages

- **Guide:** [related-work.md](related-work.md).
- **Strategy:**
  [the comparison piece](../../communication-strategy/formats.md#the-comparison-or-positioning-piece);
  [audience-tuned one-liners](../../communication-strategy/readers.md#audience-tuned-one-liners),
  [the objections](../../communication-strategy/claims.md#the-objections-readers-bring), and
  [when not to reach for CGP](../../communication-strategy/claims.md#when-not-to-reach-for-cgp);
  [readers by prior mental model](../../communication-strategy/readers.md#readers-by-prior-mental-model);
  [the bridge terms](../../communication-strategy/vocabulary.md#the-name-and-the-bridge-terms);
  and [CGP's reception](../../communication-strategy/evidence.md#cgps-reception).
- **SEO:** [the comparisons](../seo.md#the-tag-line-and-the-features).

### Projects pages

- **Guide:** [project.md](project.md).
- **Strategy:** [the strengths](../../communication-strategy/claims.md#the-strengths-worth-advertising);
  [readers by role](../../communication-strategy/readers.md#readers-by-role-and-point-of-contact), for
  the evaluator; [qualifiers](../../communication-strategy/vocabulary.md#qualifying-a-context-and-a-target);
  and [the canonical examples](../../communication-strategy/voice.md#canonical-examples-diagrams-and-diffs),
  for the exception Projects pages hold.
- **SEO:** [adding a page](../seo.md#one-page-per-question),
  for the Hypershell section's measured demand.

### Orientation pages

- **Guide:** [orientation.md](orientation.md), which the AI section's overview also follows.
- **Strategy:** [the strengths](../../communication-strategy/claims.md#the-strengths-worth-advertising);
  [readers by role](../../communication-strategy/readers.md#readers-by-role-and-point-of-contact);
  [the conversion ladder](../../communication-strategy/formats.md#the-conversion-ladder); and
  [what we watch](../../communication-strategy/evidence.md#what-we-watch),
  for the Quickstart's activation target.
- **SEO:** [the stale pages that rank](../seo-findings.md#stale-pages-that-rank),
  for the Introduction's routing, and
  [the derived descriptions](../seo.md#titles-and-descriptions).

### The Contribute page

- **Specification:** [contribute.md](../pages/contribute.md), with [orientation.md](orientation.md).
- **Strategy:**
  [contributions from outside the project](../../communication-strategy/ai-disclosure.md#contributions-from-outside-the-project)
  and [the contributor directing an agent](../../communication-strategy/readers.md#the-contributor-directing-an-agent);
  [the conversion ladder](../../communication-strategy/formats.md#the-conversion-ladder), for the
  enthusiast; and [the stated preferences](../../communication-strategy/voice.md#stated-preferences),
  for the sponsorship section.
- **SEO:** [the derived descriptions](../seo.md#titles-and-descriptions).

### The knowledge-base pages and the AI disclosure page

- **Specification:** [knowledge-base.md](../pages/knowledge-base.md) and
  [ai-disclaimer.md](../pages/ai-disclaimer.md).
- **Strategy:** [ai-disclosure.md](../../communication-strategy/ai-disclosure.md), whole;
  [the reader who doubts agent-written documentation](../../communication-strategy/readers.md#the-reader-who-doubts-agent-written-documentation)
  and [the contributor directing an agent](../../communication-strategy/readers.md#the-contributor-directing-an-agent).
- **SEO:** [coding agents](../seo.md#coding-agents).

### The release post

- **Guide:** [release-announcement.md](release-announcement.md), in the author's voice.
- **Strategy:** [the
  strengths](../../communication-strategy/claims.md#the-strengths-worth-advertising) and [the agent
  skill's placement](../../communication-strategy/claims.md#the-agent-skill); [the release
  announcement](../../communication-strategy/formats.md#the-release-announcement), [the blog
  deep-dive](../../communication-strategy/formats.md#the-blog-deep-dive), and [the launch
  post](../../communication-strategy/formats.md#the-link-aggregator-launch-post); and [revision of
  human-written
  drafts](../../communication-strategy/ai-disclosure.md#revision-of-human-written-drafts).
- **SEO:** [the truncated titles](../seo.md#titles-and-descriptions)
  and [the work, in order](../seo.md#at-each-release), for the relaunch-day submission.

### Deep-dive posts

- **Guide:** none; the [publication conventions](../blog/README.md#publication-conventions), in the
  author's voice.
- **Strategy:** [the blog deep-dive](../../communication-strategy/formats.md#the-blog-deep-dive) and
  [the comparison piece](../../communication-strategy/formats.md#the-comparison-or-positioning-piece),
  for representing other designs;
  [the strengths](../../communication-strategy/claims.md#the-strengths-worth-advertising);
  the reader profile the post addresses, such as
  [the language-design reader](../../communication-strategy/readers.md#the-language-design-and-compiler-team-reader);
  and
  [revision of human-written drafts](../../communication-strategy/ai-disclosure.md#revision-of-human-written-drafts).
- **SEO:** [the truncated titles](../seo.md#titles-and-descriptions).

### Release-notes pages

- **Guide:** [release-notes.md](release-notes.md), in point-first style.
- **Strategy:** the shared set.
- **SEO:** [the truncated titles](../seo.md#titles-and-descriptions)
  and [the derived descriptions](../seo.md#titles-and-descriptions).

## Where a guide's authority stops

A guide governs a page kind's shape and content, not the CGP facts on the page or the site's
mechanics. Every snippet and claim about CGP follows the
[synchronization rule](../../AGENTS.md#the-synchronization-rule) and is verified against the source
and the `/cgp` skill, drawing on [examples/](../../examples/README.md) where possible. The build,
navigation, and deployment constraints are in [site.md](../site.md#how-the-site-is-built); a guide
that would need new site machinery raises it with the user, because the project
[decided against it](../blog/new-website.md). The rules for every page are in the website
repository's [AGENTS.md](https://github.com/contextgeneric/contextgeneric.dev/blob/main/AGENTS.md).
