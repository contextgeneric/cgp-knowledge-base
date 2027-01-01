# Search and agent discoverability

This document holds the search rules for a page's writer: its title and description, the page that
owns each question, its links, and what is never done for search. The data behind the rules, and the
open decisions, are in [seo-findings.md](seo-findings.md).

The communication strategy owns the wording, and this document decides where it goes. The site stays
a stock Docusaurus installation, so every rule uses front matter, Markdown, or existing
configuration.

## Titles and descriptions

A page's front matter decides how it looks in a search result, which is where the site [loses most
of its readers](seo-findings.md#impressions-and-clicks). The [titles
rules](../communication-strategy/formats.md#titles-first-lines-and-search) in the strategy hold the
wording, and these rules hold the mechanics:

- **Give every page a `title` that a reader can parse.** It can differ from the heading, because
  Docusaurus inserts a title only where the Markdown has no heading. Put the distinguishing word
  first, and keep it under about 60 characters, which is what a result shows.
- **Leave "CGP" out of the page's own title,** because every page renders as
  `{Page} | CGP — Context-Generic Programming`, by the author's decision. A page whose subject is
  CGP itself, such as the disclosure page, is the exception. The [front
  page](pages/front-page.md#the-metadata-and-the-art) sets its own.
- **Give every page a written `description`,** within about 155 characters. It sets the meta
  description and `og:description`. Without one, Docusaurus takes the first line of Markdown, which
  on a reference page is mostly punctuation.
- **Write each description about its page,** never from a template, since an engine replaces a
  generic one with a fragment of the text.
- **Double an apostrophe in single-quoted YAML,** as in `'a context''s table'`. A single one fails
  the build with an error that names the wrong line.

A post's description has [rules of its own](blog/README.md#publication-conventions).

## The tag line and the features

Never rewrite the tag line for search or repeat it for density. It answers what CGP is, and almost
nobody types it. The [naming rule](../communication-strategy/messaging.md#the-naming-rule) places
the name for the reader, and asks for one mention.

The headline features carry the searchable language, because each names a problem that someone
types. This map gives the page that owns each feature's questions, and the front page and the
Overview link the features by it:

| Headline feature | The questions it answers | The page that owns them |
| --- | --- | --- |
| One Interface, Many Implementations | Conflicting implementations, `E0119`, overlapping impls | `docs/concepts/coherence` |
| Zero-Cost Abstraction | Static dispatch against `dyn`, avoiding vtables | `docs/comparisons/dynamic-dispatch` |
| Type-Safe Wiring | Compile-time dependency injection, DI without a container | `docs/comparisons/dependency-injection` |
| Abstract Over Every Dependency | An abstract error type, a library that does not pick `anyhow`, code generic over the runtime, a `no_std` core | `docs/concepts/modular-error-handling` |
| Still Ordinary Rust | Blanket implementation, extension trait | `docs/concepts/coherence`, the glossary |

Other questions have owners too. *Bypassing coherence* owns the orphan rule and the newtype, each
[comparison page](pages/comparisons.md) owns its paradigm's vocabulary, and the index of the
[Hypershell section](projects/hypershell.md) owns *rust dsl*. The pages that v0.9.0 adds own these
questions, once each page is published:

| Question | The page that owns it |
| --- | --- |
| Library code that logs without a choice of `tracing` or `log` | *Modular logging* |
| An implementation chosen from a configuration file | *Choosing a provider at runtime* |
| A constructor that gains a parameter for each subsystem | *Application builders* |
| Structs whose fields have types that the application chooses | *CGP modules* |
| How to use `anyhow` and `tracing` with CGP | The tutorial on errors and logging |
| How to use `eyre`, the standard library's boxed error, `log`, or `slog` with CGP | The page of the crate in the [cgp-crates section](projects/cgp-crates.md) |

## One page per question

Where two pages could answer a question, one answers it and the other links. A new page is justified
when a reader with a question that the site answers finds no page that owns it, and never by query
volume alone. [The findings](seo-findings.md#clusters-that-could-justify-a-page) weigh the clusters
with real traffic.

## Internal linking

Links are how a crawler finds a page that nothing external links, which is most of the site:

- **Link with the words the destination is about,** never "here" or "this page".
- **Keep the links the structure gives:** the sidebar generated from the directory tree, the closing
  lists of reference and Concepts pages, the glossary's links, and the hand-written section indexes.

## Coding agents

An agent that must write correct CGP finds it through docs.rs, the published skill, the knowledge
base, or the site itself. Two practices serve it:

- **Each construct's rustdoc links its website page,** and each crate's README routes to the site.
- **The vocabulary stays stable,** as [vocabulary.md](../communication-strategy/vocabulary.md) sets,
  since a model learns CGP from what is published.

## What is never done for search

- **No keyword stuffing, and no page written to catch a query.**
- **No change to the tag line, a feature's title, or a construct's name.**
- **No claim about search performance beyond [the export](seo-findings.md#what-was-measured).**
- **No bulk-generated pages.** The site discloses its use of AI, and pages made to occupy queries
  would be spam.
- **No new site machinery without the author's decision,** as
  [site.md](site.md#how-the-site-is-built) gives.

## At each release

A release confirms that the live sitemap lists every URL, and sends the changed pages to
[IndexNow](site.md#how-the-site-is-built), with the other [publishing
steps](writing-guides/release-announcement.md#publishing).
