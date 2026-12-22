# Search findings

This document holds what twelve months of Google Search Console data say about how the CGP website
is found, the queries it can win, and the search decisions that are still open. The rules that
follow from it are in [seo.md](seo.md), which a page's writer reads instead.

The site is shown more than it is chosen, so a page's title and description matter more than its
rank.

## What was measured

The data is a Google Search Console performance export for 2025-09-19 to 2026-09-18, Web search, for
a domain property that includes `patterns.contextgeneric.dev` and the `www` host. The raw export
stays out of this repository under the rule in
[readers.md](../communication-strategy/readers.md#keeping-the-model-observed). Two limits apply:

- **The query table is capped at 1,000 rows**, which account for 12,266 of the property's 130,836
  impressions, so about nine impressions in ten cannot be inspected.
- **The tables disagree by aggregation**: the Pages table totals 980 clicks against 130,836
  impressions, the Devices and daily tables 970 against 121,685. Site-wide rates use the daily
  table, per-page figures the Pages table, and neither is reconciled.

The export predates most of the documentation, which went live with `cgp` v0.8.0 on 2026-11-18.

**Only Google is measured**, so every claim here is about Google unless it says otherwise; the [hand
check](#repeating-the-hand-check) on other engines has not been made. **Check a hand search against
the export before acting on it:** searches by hand suggested the site failed to rank for its name,
missed blanket implementations, and lost traffic in the February 2026 migration, and the export
contradicts all three.

## Impressions and clicks

The property drew 121,685 impressions and 970 clicks over twelve months, a click-through rate of
0.80%. May 2026 alone contributed 40,568 impressions at 0.21% and position 17.1, Google briefly
showing the site for queries it does not answer. **Excluding May, the year runs at 1.09%** (886
clicks against 81,117 impressions), and 1.09% is the baseline the work is measured against. Average
position was 13.07 on desktop, which carries 110,290 impressions, and 8.22 on mobile.

The failure concentrates in the longest posts, while the front page converts at five times the
average at a similar position:

| Page | Impressions | Clicks | CTR | Position |
|---|---|---|---|---|
| `/blog/extensible-datatypes-part-4/` | 7,894 | 6 | 0.08% | 14.3 |
| `/blog/extensible-datatypes-part-2/` | 11,340 | 10 | 0.09% | 14.3 |
| `/blog/cgp-serde-release/` | 7,499 | 10 | 0.13% | 16.8 |
| `/blog/rustlab-2025-coherence/` | 5,111 | 7 | 0.14% | 10.3 |
| `/blog/hypershell-release/` | 21,194 | 186 | 0.88% | 12.8 |
| `/` | 7,874 | 307 | 3.90% | 8.9 |

That is **a presentation problem rather than a ranking problem**: pages with a clear title and a
real description are chosen. Clicks also concentrate: the front page (307) and the patterns book's
blanket-implementations chapter (237) are 55% of the Pages table's 980.

## Stale pages that rank

The blog is 61 of the 110 pages with impressions, 90,978 of the impressions, and 336 of the clicks;
the whole `docs/` tree is 19 pages, 2,624 impressions, and 18 clicks. The four extensible-datatypes
posts alone carry 41,746 impressions, and every one predates `#[cgp_impl]`, `#[implicit]`, and the
`open` statement, so here search success does harm;
[blog/README.md](blog/README.md#reading-the-drift-at-a-glance) records the drift. The
[Introduction](pages/introduction.md) warns that older posts describe earlier releases, but a reader
from a search result may never pass through the Introduction, since [most readers do not arrive at
the homepage](information-architecture.md#where-readers-arrive).

## The name and the acronym

The site ranks first for its own name, which has almost no volume: *context generic programming* at
position 1.1 and 46.6%, *cgp rust* at 1.3 and 37.5%, 112 impressions together in a year against 805
for *rust blanket implementation* alone. **The acronym is a different product's**: *cgp* drew 736
impressions and no clicks at position 12.0, and queries containing it total 1,698 impressions at
1.4%, against 16.7% for the full term, because *cgp zero* and similar queries look for another CGP.

The site title is `CGP — Context-Generic Programming`, at the author's decision, so every page
renders as `{Page} | CGP — Context-Generic Programming`, with the acronym where truncation leaves
it. It lets a reader who searched *cgp rust* see the term they typed.

Roughly 2,900 impressions a year go to queries the site cannot serve, such as *generic programming*
(970 impressions, one click), *v0*, *implicit*, *serde*, and *rust context*, so the impression total
overstates the site's reach.

## High-intent queries

The site appears for the vocabulary the strategy targets, at good positions, and converts none of
it: *rust coherence* drew 24 impressions and no clicks at position 8.0, and *rust conflicting
implementations of trait*, *rust trait orphan rule*, and *rust dependency injection* are the same. A
small count means the query is rare or the site ranks too low to be seen; the export cannot say
which. The pages that answer them, `/docs/concepts/coherence/` and `/docs/reference/`, went live on
2026-11-18, after the export.

## Query families

The features' query families, with the volume the export shows.
[seo.md](seo.md#the-tag-line-and-the-features) names the page that owns each:

- **Blanket implementation and extension trait:** 1,781 impressions a year at positions 4 to 5.
- **The other four families:** not ranking when the export was taken.

The blanket-implementation family is the proven one: six variants total 1,781 impressions and 106
clicks at positions 4.0 to 5.1. The Concepts page and the glossary entry inherit it rather than
compete with the book for it. Three more families have owners: **the orphan rule and the newtype
dance** belong to `docs/concepts/coherence`; **the comparison vocabulary** (type classes, ML
modules, implicit parameters, algebraic effects, policy-based design) to the comparison pages; and
**`rust dsl`**, 771 impressions and 25 clicks at position 7.0 plus 314 for its variants, to the
index of the [Hypershell project section](projects/hypershell.md).

### Clusters that could justify a page

- **Blanket implementations (25 queries, 2,019 impressions, 110 clicks, position 5.8) need no new
  page.** The [book's chapter](https://patterns.contextgeneric.dev/blanket-implementations.html)
  wins the query, `docs/concepts/coherence` answers the question behind it, and the glossary hands
  the term to the Rust Reference. The work is two changes: the chapter links forward (B-1 in
  [patterns-book.md](patterns-book.md#changes-left)), and the coherence page carries a title in the
  reader's words, *blanket implementation* rather than `E0119`, which draws 11 impressions against
  2,019. A standalone "what is a blanket implementation" page would re-teach Rust, which the
  [reference guide](writing-guides/reference.md#linking) rules out, and break the [Concepts
  section's one-to-one mirroring](pages/concepts.md).
- **Domain-specific languages (20 queries, 1,432 impressions, 36 clicks, position 7.7) have a
  published index and a comparison still to write.** The Hypershell post wins *rust dsl* and
  converts at 3.2%, but *shell scripting vs rust* and its variants, 293 impressions, earn no clicks.
  That supports writing the rest of the [Hypershell section](projects/hypershell.md) first among the
  libraries, with its comparison with shell scripts.
- **The context cluster is a watch item, not a page.** *rust context* draws 453 impressions at
  position 7.1 and 0.44%, for readers the export cannot identify; only *rust context pattern* (11
  impressions, 3 clicks, position 4.0) suggests CGP is relevant. Decide at the next export.

Nothing else in the data supports a page: the serde, comparison-vocabulary, provider-pattern, and
macro clusters sit at positions 24 to 36 with no clicks, partly because the pages that answer them
were unpublished when the export was taken.

## The patterns book

The book earns 308 clicks from 19 pages, and the main site earns 672 from 91. One chapter earns 77%
of the book's clicks:

| Chapter | Impressions | Clicks | CTR | Position |
|---|---|---|---|---|
| `blanket-implementations.html` | 12,232 | 237 | 1.94% | 6.8 |
| `(index)`, the introduction | 1,809 | 27 | 1.49% | 7.2 |
| `provider-traits.html` | 2,351 | 20 | 0.85% | 12.4 |
| `provider.html` | 330 | 6 | 1.82% | 12.3 |
| every other chapter | 9,000 approx. | 18 total | — | 9–21 |

[patterns-book.md](patterns-book.md) holds the book's record and plan. Three consequences follow:

- **Do not redirect it or fold it into the site.** It works, and no page would inherit its readers.
- **Link it forward.** Its blanket-implementations chapter offers the current page for the same
  idea, B-1 in [patterns-book.md](patterns-book.md#changes-left).
- **Read it as evidence about titles.** A chapter called *Blanket Implementations* wins *rust
  blanket implementation*.

**docs.rs and lib.rs** rightly win part of *cgp rust* for a reader who wants an API listing, and the
crate's `homepage` routes that reader to the site. **`maybevoid.com/projects/cgp/`**, the author's
older site, appears for the full term; what happens to it is
[the author's call](#decisions).

## What good would look like

The name and the blanket-implementation family already rank, so the targets are about being chosen.
Each is an outcome a later export can confirm:

- **Click-through rate rises from 1.09% toward the front page's 3.9%** at unchanged position. It
  needs no ranking change.
- **The `docs/` tree earns a visible share of the clicks**, from eighteen a year against the blog's
  336.
- **A reader searching the problem rather than the project** (conflicting implementations, `E0119`,
  compile-time dependency injection, a foreign trait for a foreign type) **finds a page that answers
  it.**
- **A reader arriving from any of those searches lands on a current page**, not a 2025 post teaching
  `#[cgp_context]`.

None sets a date or predicts a volume, and
[formats.md](../communication-strategy/formats.md#titles-first-lines-and-search)'s rule against
unmeasured search claims binds the rest.

## Measurement

Search Console is in place, and it is not analytics: it places no script on the site, sees no
visitor, and reports only what Google knows about its own index, so the stock-Docusaurus policy is
untouched. [evidence.md](../communication-strategy/evidence.md#search-demand) takes the vocabulary
findings from here for the communication strategy. Bing Webmaster Tools works the same way, is not
set up, and would be the only view of Bing and the engines built on its index.

Four signals are worth watching, each tied to a target in
[What good would look like](#what-good-would-look-like):

- **Site-wide CTR at constant position**, against the 1.09% baseline rather than the raw 0.80%,
  checking a later period for its own anomaly first.
- **Clicks to `/docs/`**, eighteen a year against the blog's 336.
- **Clicks on the problem queries** (*rust coherence*, conflicting implementations, dependency
  injection), at zero against 41 impressions.
- **Whether the dead URLs stop appearing**, now that the stubs are live.

The baseline is a period that ends on 2026-11-17, the day before the documentation went live,
because a comparison taken across that day cannot be attributed. Search Console exports a past date
range, as the [twelve-month export](#what-was-measured) shows, so the baseline can be taken after
the merge: keep the raw files outside this repository, and summarize the change here. **Every
declared URL took the trailing-slash form on 2026-11-18** as well.

IndexNow tells Bing and the engines sharing its index which pages changed, through a key file at the
site root and the website's `scripts/indexnow/submit.py`, as
[site.md](site.md#how-the-site-is-built) records. That matters because [Kagi builds its
results](https://help.kagi.com/kagi/search-details/search-sources.html) from its own crawler plus
the major providers. Every sitemap URL and redirect stub was sent once, on 2026-11-18, so a release
sends only the pages it changed. An accepted submission means the engines received the URLs, not
that they indexed them.

### Repeating the hand check

Search Console covers Google alone, so the other engines are checked by hand. Search
**"Context-Generic Programming"**, **"CGP Rust"**, **"rust blanket implementation"**, **"rust
conflicting implementations E0119"**, **"rust compile time dependency injection"**, and **"rust type
classes"** on Bing and Kagi; record the position of any `contextgeneric.dev` or
`patterns.contextgeneric.dev` result and the exact title shown for it; and note which other CGP
property appears instead. Record the date and the engine beside each finding, and put anything that
changes the guidance into this document rather than into a log.

## Coding agents and `llms.txt`

**Almost nothing reads it.** Ahrefs analysed 137,210 domains in May 2026: 28% publish an `llms.txt`,
97% of those files received no traffic that month, and 96% of the requests that arrived came from
bots. Google's
[guidance on generative AI features](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide)
states that Google Search does not use it, and no major model provider has committed to reading it.

So the case for one is agent convenience, not visibility: a cheap map of the site's sections for an
agent already there. If it is published, it is generated from the sidebar, links only public pages,
is advertised nowhere, and is never presented as a ranking technique.

## Checks not worth acting on

Three things were examined and deliberately left alone:

- **Structured data.** Google's AI features need no schema.org markup, and a documentation site has
  no eligible rich-result type; a proposal to add JSON-LD should say what result it expects.
- **The generated listing pages.** The blog index, archive, author and tag listings, category
  indexes, and their pagination are navigational on a site of a few hundred pages and cost nothing;
  the sitemap plugin excludes anything marked `noindex` if that changes.
- **Page performance.** The site is statically generated, ships almost no JavaScript beyond the
  landing page, and enables `@docusaurus/faster`.

## The projects' metadata on GitHub

The repository settings name the project, read on GitHub on 2026-11-18. The eight repositories the
release announces each describe themselves with the full name, Context-Generic Programming:

- **The `cgp` repository's description is the settled tag line**, after the name. Neither the
  description nor the topics use "modular", which
  [messaging.md](../communication-strategy/messaging.md#using-modular-as-a-supporting-word) keeps
  out of the lead description.
- **Every member carries the topics `rust`, `cgp`, and `context-generic-programming`**, beside a few
  of its own, such as `cargo-subcommand` on `cargo-cgp` and `serde` on `cgp-serde`. `cgp-skills`
  keeps `agent-skills`, which `gh skill search` finds.
- **Every member links its page on the site as its homepage**: `cgp` and `contextgeneric.dev` the
  site itself, `cargo-cgp` its Tooling page, `cgp-skills` the skill pages, `cgp-knowledge-base` the
  knowledge-base pages, and `cgp-examples`, `hypershell`, and `cgp-serde` their Projects pages.

## Decisions

- **Algolia DocSearch is accepted.** It is free for open-source documentation and ships inside
  `preset-classic`. It needs a DocSearch application and a configuration block.
- **Bing Webmaster Tools is open.** It would be the only view of Bing and the engines built on its
  index.
- **`maybevoid.com/projects/cgp/` is open:** whether the author's older site redirects, links
  forward, or stays is the author's decision.

## Keeping the findings current

Every figure carries the export or the date it came from. A new export replaces a finding rather
than adding to it, and a recommendation that rests on a cited study is checked against its source
before anyone acts on it again.
