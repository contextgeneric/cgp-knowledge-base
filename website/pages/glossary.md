# The glossary page

The glossary defines the vocabulary the documentation uses, in one or two sentences per term, and
routes the reader to the page that explains it.

- **URL:** <https://contextgeneric.dev/docs/reference/glossary>
- **Source:** [docs/reference/glossary.md](https://github.com/contextgeneric/contextgeneric.dev/blob/main/docs/reference/glossary.md)
- **Written from:** [vocabulary.md](../../communication-strategy/vocabulary.md) for CGP's terms, and
  the pages that use each term
- **Status:** Current
- **How it was made:** as for the [Reference](reference.md)

## The page's job

The glossary looks up a word, where the reference index looks up a construct. The index's *Looking
for a name you don't see?* table answers `IsPresent`, and the glossary answers *environmental
context*. The site glosses its vocabulary wherever it uses it, and the glossary gives each term one
definition that those pages link.

Each entry is a definition and a route, never an explanation: a heading, one or two sentences, then
a line of one to three links. An entry that explains *why* becomes a worse copy of a Concepts page.
The three sections differ in what an entry owes:

- **CGP terms** copy the gloss that vocabulary.md gives. They link the Concepts page that argues the
  idea, and the reference page of the construct that expresses it.
- **Rust terms** take one or two sentences and link the destination in the [external documentation
  table](../writing-guides/reference.md#linking). A consequence for CGP is a clause and a link.
- **Related concepts** use the words of the term's own community, and link the [comparison
  page](comparisons.md) and the term's canonical page from that page's Sources. A term has an entry
  only where a comparison page's *In your terms* table covers it. `capability` has an ordinary
  entry, since the rule against calling CGP's constructs capabilities covers the site's prose.

## What to keep

- **Every term is an `###` directly under its section,** in alphabetical order and without thematic
  groups, because Docusaurus anchors only `h2` and `h3`. `toc_max_heading_level: 2` keeps the table
  of contents to the three sections.
- **The page keeps position 91,** beside the compile-errors page at 90. The reference index, the
  Concepts and Comparisons indexes, and the Introduction link it, because a newcomer who meets an
  unfamiliar word is not browsing the reference.
- **The page shows no code and lists no constructs,** and the inline glosses on other pages stay.

### Linking a term

- **Link the first use on a page, in the body,** beside its inline gloss. Later uses stay unlinked,
  and so do closing lists such as *Related constructs* and *Where to go next*.
- **Leave a term unlinked** on the page that owns it, inside a compound such as *consumer blanket
  impl*, or where it already links its Concepts page.
- **Leave the basic vocabulary unlinked:** context, component, provider, wiring, and the two trait
  names. The reference is the exception. Its pages link these in place of a gloss, as [the
  guide](../writing-guides/reference.md#page-conventions) asks.
- **Add a new term and the links to it in one change,** because the build fails on a broken link.

## Checks

- **Read each entry for length and purpose.** Move one that answers "why" to the page it links.
- **Read the related concepts as a practitioner of each tool.** Cut or re-source an entry its
  community would not accept, and move a claim of CGP's advantage to the comparison page.
- **Build the inventory by reading the pages,** so every term the site uses without defining it is
  covered.

## What is owed

- The *provider* entry does not mention a provider's value form, `AsDyn`, and the page has no entry
  for *magic method*, *dyn provider*, *backend*, *CGP module*, or *builder step*, all of which
  vocabulary.md defines.
- The *blanket trait* entry leaves out `#[cgp_module]`.
- The *marker type*, *static dispatch*, *vtable*, and *wiring* entries say that every wired call is
  direct and that no provider is instantiated. A component wired to `UseDyn` is the exception.
