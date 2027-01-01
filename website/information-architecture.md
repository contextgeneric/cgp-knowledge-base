# Information architecture

This document states what the CGP website is *for*, which pages it has, what job each does, and how
a reader moves between them. It is the shape the [writing guides](writing-guides/README.md) assume:
each guide specifies one kind of page, and this document holds what they add up to.

This document states the site as intended, and each page's record states what the built page still
owes it.

## The site's job

The site takes a reader from never having heard of CGP to being able to use it. Each step shows what
CGP does, and the [evaluation
pages](../communication-strategy/messaging.md#tone-and-costs-by-surface) weigh its costs in full.
Four public properties carry CGP's documentation, and each owns what the others must not duplicate:

- **contextgeneric.dev:** the front door, orientation, teaching, the project's public argument, and
  the **canonical construct reference**.
- **[docs.rs/cgp](https://docs.rs/cgp):** the crate's API signatures. The site does not defer to it;
  see [writing-guides/reference.md](writing-guides/reference.md).
- **The [CGP Patterns book](https://patterns.contextgeneric.dev/):** CGP from first principles,
  without the `cgp` crate's constructs, and a
  [legacy resource](https://github.com/contextgeneric/contextgeneric.dev/blob/main/AGENTS.md#legacy-resources)
  the site leaves out.
- **[cgp-skills](https://github.com/contextgeneric/cgp-skills):** the agent skill, published on the site
  as a pinned snapshot under `docs/ai/skills/cgp/` whose source lives in that repository.

The site may cite these and never this [knowledge base](README.md), outside the bounds of the
[one-way link rule](https://github.com/contextgeneric/contextgeneric.dev/blob/main/AGENTS.md#links),
which is why each page's provenance is recorded here rather than on the page.

## Where readers arrive

The site's front door is not its front page. Every substantial post was submitted to the Rust
subreddit, Lobsters, and Hacker News, which link the post, and search traffic lands on whichever
page matches the query. The front page is what a reader visits after something else interested them,
or never. Three consequences follow:

- **Every page is a landing page.** Each orients a cold reader in its first screen, saying what CGP
  is in one sentence with a link, before assuming any context.
- **Routing matters more than hierarchy.** A reader who lands mid-site follows links in the prose,
  not the sidebar, so each page ends by routing its reader onward; a page that ends without routing
  drops its reader where they stopped.
- **Newcomers are not routed into the blog.** It carries the most depth and the least current code,
  and a post is a dated record that is not rewritten, so newcomers go to the tutorials and Concepts.

## The sections

Each section has one job, and a page that does two jobs is usually two pages. The sections appear in
the sidebar's order, and [Navigation and sidebar order](#navigation-and-sidebar-order) gives its
reasons. Each section's record holds its pages:

| Section | Its job | Specification |
| --- | --- | --- |
| Front page | Makes the idea click, argues for it, and routes. | [Record](pages/front-page.md) |
| Introduction | Defines CGP and routes by question. It is the docs root. | [Record](pages/introduction.md) |
| Quickstart | Proves that CGP runs. It stays smaller than Hello World. | [Record](pages/quickstart.md) |
| Overview | Shows each feature working. The front page's cards lead to it. | [Record](pages/overview.md) |
| Tutorials | Teach a reader to do something: *Hello World*, *Swap a Storage Backend per Application*, a tutorial on handling errors and logging, one on choosing an implementation from a configuration file, then *Area calculation*. | [Guide](writing-guides/tutorial.md) |
| Concepts | Answer *why*, one page per idea, for a reader who is not writing code. Its pages stand in [five groups](#the-groups-of-the-concepts). | [Guide](writing-guides/explanation.md) |
| Reference | Gives each construct a short, complete page, for a reader who knows its name, and each group of constructs a page that teaches what they share. It is canonical rather than a supplement to rustdoc, and holds the error catalog and the glossary. | [Guide](writing-guides/reference.md) |
| Tooling | Documents the programs a reader runs beside the library, today `cargo-cgp`. | [Record](pages/tooling.md) |
| Comparisons | Map CGP into the vocabulary of a paradigm the reader holds, and say where that tool is the better choice. | [Guide](writing-guides/related-work.md) |
| Projects | Show CGP's patterns in real programs, one section per library or demonstration. | [Guide](writing-guides/project.md), [blueprint](projects/README.md) |
| AI-Assisted Development | Holds what CGP offers a reader with an assistant, and how the project uses AI. | [Records](pages/README.md#docs-sections) |
| Resources | Hold material from beyond the documentation, and the places to discuss CGP. | [Record](pages/resources.md) |
| Release notes | List what one official release changed that a user can see. | [Guide](writing-guides/release-notes.md) |
| Contribute | Lists the ways to help. | [Record](pages/contribute.md) |
| Blog | Holds the author's voice and the project's dated record. A post is not planned in advance. | [Conventions](blog/README.md#publication-conventions) |

The storage tutorial is second on purpose. The front page and Hello World wire a value context, so a
reader meets a type that stands for an application before their habits form. The two tutorials after
it keep that shape. They serve a developer who wants errors, logs, and a configuration file to work,
and does not ask how CGP does it.

**Each question gets one owner.** A concept page says why, a group page of the reference says which
construct to choose, a tutorial builds a program, and a construct page gives every form. The other
pages link the owner. Advice that spans several groups has no section of its own: the choice of a
component's shape is on *Modularity Hierarchy*, and the ways to shorten a wiring table are on
*Namespaces*. A section of guides is deferred, by the author's decision of 2027-01-01.

The AI section keeps its two directions apart. What CGP offers a reader with an assistant is a
feature, and how CGP is built is a fact about the project. A page that mixes them reads as a pitch,
or as a disclosure written to sell. The disclaimer closes the section, because a reader looking for
provenance looks under AI first. The navigation bar's "AI" entry is the one place the site leads
with the word, as [the skill's placement](../communication-strategy/claims.md#the-agent-skill)
allows.

**Keep two similar names apart:** a *project page*, such as Contribute, speaks about the CGP
project, and a *Projects page* is under `docs/projects/`.

### The groups of the Concepts

The sidebar groups the 23 concept pages by what a reader wants to understand:

| Group and directory | Pages |
| --- | --- |
| Core ideas, `core-ideas/` | *Bypassing coherence*, *Consumer and provider traits*, *Impl-side dependencies*, *Implicit arguments*, *Abstract types*, *Checking your wiring* |
| Choosing implementations, `choosing-implementations/` | *Modularity Hierarchy*, *Higher-order providers*, *Choosing a provider at runtime*, *Dispatching on enum variants* |
| Sharing wiring, `sharing-wiring/` | *Aggregate providers*, *Namespaces*, *Type-level tables* |
| Application code, `application-code/` | *Modular error handling*, *Modular logging*, *CGP modules*, *Application builders*, *Recovering `Send` bounds* |
| Generic data and computation, `generic-data/` | *Extensible records*, *Extensible variants*, *Handlers*, *Monadic handlers*, *Type-level DSLs* |

The reference has [groups of its own](writing-guides/reference.md#the-groups). In both sections,
each group is a directory, and a page that moves into one [keeps its
address](site.md#addresses-and-redirects). A group of the concepts has no page of its own, because
the index of the section introduces all five.

## Navigation and sidebar order

The navigation bar carries Tutorials, Docs, Blog, and AI, plus a GitHub link, and gets no new entry:
a reader looking for *why* looks in the documentation, and the sidebar is autogenerated from the
`docs/` tree, so a new category is a directory with a `_category_.json`, within the
[stock-Docusaurus policy](site.md#how-the-site-is-built).

The sidebar follows the order a reader needs things: Introduction, Quickstart, Overview, Tutorials,
Concepts, Reference, Tooling, Comparisons, Projects, AI, Resources, Release notes, and Contribute.

- **The Quickstart is second** because the Introduction is the docs root, and a reader who wants to
  see CGP run should meet it before any argument.
- **Concepts follows Tutorials**, because a reader who meets the idea pages before writing a
  line reads them as the theory CGP demands up front; after the tutorials, they are what a reader
  reaches for once a construct raises a question.
- **Reference and Tooling follow Concepts**, at the author's request, which puts the construct
  reference beside the tool a reader runs while writing code.
- **Comparisons follows them**, and a reader with a prior model still finds a comparison from the
  Concepts page that links it.
- **AI follows Projects**, at the author's request, which closes the sections about using CGP before
  Resources and Contribute, the pages about the project, and keeps the section below the first
  screen, where
  [claims.md](../communication-strategy/claims.md#the-agent-skill)
  wants agent support kept out of the opening.
- **Release notes follow Resources** as a top-level category rather than a Resources page, as the
  author decided, because Resources holds material about CGP from beyond the site and the places
  to discuss it; an upgrader reaches a page from the release post or the README more often than
  from the sidebar.

Name the category *Concepts*, never *Explanation* or *Understanding CGP*: "explanation" is the
documentation organizer's word, which Diátaxis advises against exposing, and *Concepts* matches the
knowledge base's own name for these documents.

## How each reader moves through the site

The [reader profiles](../communication-strategy/readers.md) describe who arrives; these paths say
where each should end up. A page that fits no path probably should not exist.

- **First-contact skimmer:** a post or the front page → *Quickstart* → *Hello World*. The only ask
  is the Quickstart, because this reader spends two minutes, not twenty.
- **Working developer:** front page → *Quickstart* → *Hello World* → *Swap a Storage Backend per
  Application* → the tutorial on errors and logging → *Area calculation*, which ends with *Checking
  and debugging* → the reference, where they live once writing code. The tutorial on a configuration
  file is a side step for a reader who has that problem. The order is the Introduction's *Start
  here* list, and it leaves *Bypassing coherence* to a reader who has met an overlapping impl. The
  checking tutorial is where this reader learns to read a CGP error or gives up.
- **Evaluator:** the front page's cost section → *Modularity Hierarchy* → the Projects index and the
  libraries' limitations pages. Candour and the Projects section, real systems the
  site hosts, persuade them; the [Hermes SDK](https://github.com/informalsystems/hermes-sdk/) is a
  [legacy resource](https://github.com/contextgeneric/contextgeneric.dev/blob/main/AGENTS.md#legacy-resources)
  the site leaves out.
- **Type-system and functional-programming reader:** *Bypassing coherence* → *Consumer and provider
  traits* → the comparison for the paradigm they know → the Hypershell section, the deep-dive posts,
  and the [RustLab transcript](blog/rustlab-2025-coherence.md), the best thing on the site for them.
- **Language-design reader:** the *Rust's own proposals* comparison → *Traits without coherence* →
  the RustLab transcript → the [incoherent-Rust post](blog/incoherent-rust-today.md). The two
  comparisons are this reader's only orientation surfaces.
- **Dependency-injection, dynamic-language, or C++ reader:** the matching comparison, then the
  working developer's path from *Hello World*.
- **Framework and library author:** *Bypassing coherence* → the Overview's problems → the applied
  tutorial → the *Extensible records* and *Extensible variants* Concepts pages → the `builder` and
  `expression` example pages. The tutorial gives this reader an application context and routes
  onward to the two Concepts pages, which carry the reader until the `builder` pages are written.
- **Enthusiast:** the blog → Concepts → Contribute, whose top rung is publishing components of their
  own; one who wants to change CGP continues to *Contributing to CGP with an Agent*, the site's only
  guide to contributing code.
- **Reader who doubts agent-written documentation:** a provenance note or the AI section → the
  disclaimer → *How CGP's Documentation Is Written* → the knowledge base repository, persuaded by a
  process they can check rather than an assurance.
- **Working developer with an assistant:** the agent skill → *Using the Knowledge Base with Your
  Agent*, once a question outgrows the skill.

## Placing a new page

Three questions, asked in order, settle where a page goes:

1. **What is the reader doing while reading it?** Nothing: Concepts, or Comparisons when the subject
   is an idea from outside CGP the reader holds. Following along at a keyboard: a tutorial, or
   Projects when the subject is a program a project ships. Looking one thing up: the reference, or a
   project's reference when the name belongs to that project.
2. **Is it dated?** A statement about a moment (a release, an announcement, a talk) is a blog post;
   a statement about how things are is a docs page, corrected in place. The list of what one release
   changed is the exception: it is dated but a docs page, under Release notes, because an upgrader
   looks it up rather than reads it as a story.
3. **Whose voice?** The author's first person means the blog, with Contribute's sponsorship section
   and the disclosure page's responsibility sentence as the two standing exceptions.

The obligations that come with a new page, its record, a guide for a new kind, and its provenance
note, are in [the rules for records](README.md#rules-for-records) and the website's
[AGENTS.md](https://github.com/contextgeneric/contextgeneric.dev/blob/main/AGENTS.md).

## Keeping it current

**This document leads the site.** Change it before a page is added, moved, or given another job, and
when [evidence](../communication-strategy/evidence.md) shows a reader's path not working. The theme
is in [visual-design.md](visual-design.md), and each page's content belongs to its guide or its
record.
