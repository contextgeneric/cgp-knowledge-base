# Writing a reference page

A reference page explains **one CGP construct completely**: what it is for, when to reach for it,
how to write it, what it generates, and where it bites. A reader comes here already knowing the name
of the thing they need.

- **Where they live**: `docs/reference/`, grouped into subdirectories by kind
- **Voice**: project voice, per
  [voice.md](../../communication-strategy/voice.md)
- **Derived from**: the internal reference at `cgp/reference/`, which stays the source of truth
- **Record**: [pages/reference.md](../pages/reference.md)
- **Downsides**: only the construct's own conditions, as the [tone
  table](../../communication-strategy/messaging.md#tone-and-costs-by-surface) sets; the page for
  `UseDyn` says that its calls go through a vtable
- **Reading**: the shared set and
  [the reference pages' row](README.md#reference-pages-the-glossary-and-the-error-catalog) of the
  reading map

## The canonical reference

**The site reference is the canonical place to look a construct up, complete enough that a reader
never needs docs.rs.** CGP's constructs are procedural macros, and rustdoc cannot show what a reader
needs: the trait pair a macro generates, the wiring it joins, and the code it desugars to. The
crate's [docs.rs](https://docs.rs/cgp) entry has also never been filled in. So only the Resources
index links it; a page never defers to rustdoc for anything a reader needs; and a construct that
exists without a page is a defect. [information-architecture.md](../information-architecture.md)
records the surface.

## Adding or updating a page

**The internal document under `cgp/reference/` is the source of truth.** A change to a macro updates
the code, the internal document, and the public page, in that order and in the same change. A page
may simplify or reorder its document but never knows more, so check a detail that only the page
carries against the source and add it to the document. A page differs from its document in four
ways:

- **Its links** go to public pages, as [the replacement
  table](README.md#replacing-internal-links) gives.
- **Its shape** is [the layered page](#the-layered-page), so a beginner and an expert can use it.
- **It has *When to use it*,** and glosses each word a newcomer lacks. The internal document assumes
  the `/cgp` skill.
- **Its Source list** links the construct's code on GitHub in place of the implementation documents.

## Granularity

**Every publicly nameable macro, attribute, derive, trait, component, provider, and type gets its
own page, and no page's title is a list of names.** A reader arrives knowing a name and wanting a
URL, and one page per construct is what makes deep links from tutorials, project pages, and compiler
errors possible. The rule covers a trait that only mirrors another (mutable, borrowed, or
provider-side) and each member of a family: the seven builder traits get seven pages. The
subdirectories mirror what a construct *is* (`macros/`, `attributes/`, `derives/`, `components/`,
`providers/`, `traits/`, `types/`), as the internal [reference index](../../cgp/reference/README.md)
explains.

Two consequences follow:

- **Cross-link instead of repeating:** where two pages would say the same thing, one says it and the
  other links.
- **The mapping to the internal reference is not one to one:** one internal document feeds several
  pages, and each internal document names them in a note under its Source section.

The rule's edges:

- **Components:** a component is one construct even though it generates a consumer trait, a provider
  trait, and a marker; two components are two pages. A by-reference or async variant is its own
  component and page, as `computer.md` fed `Computer`, `ComputerRef`, `AsyncComputer`, and
  `AsyncComputerRef`.
- **Providers:** each provider in an internal catalogue gets a page, as the error catalogue's
  `RaiseFrom`, `ReturnError`, `RaiseInfallible`, `DebugError`, `DisplayError`, `DiscardDetail`, and
  `PanicOnError` did.
- **Provider aliases get their own page.** An alias such as `WithType` or `WithContext` is a
  spelling of `WithProvider<Inner>`, and a reader who reaches for it by name needs a page. Each
  alias page states what it expands to, carries the wiring form and an example, and links
  `WithProvider` for the adapter and its inner provider for the behavior. Where the inner provider
  has no directly wireable form (`WithFieldRef`, `WithDelegatedType`), the alias page holds the
  wiring form and the inner page the mechanism.
- **Markers stay with their trait.** `IsPresent`, `IsNothing`, `IsVoid`, `IsOptional`, `IsRef`,
  `IsMut`, and `IsOwned` are types implementing [`MapType`](../../cgp/reference/traits/map_type.md)
  or `MapTypeRef`, documented as their trait's impls; add a row to the index's *Looking for a name
  you don't see?* table for each.
- **One consolidation survives:** `#[cgp_provider]` and `#[cgp_new_provider]`, which differ only in
  whether the struct is declared, share a page. The type-level lists get a page each (`Cons`, `Nil`,
  `Either`, `Void`, `Chars`, `PathCons`), with the family explanation on the head cells (`Cons`,
  `Either`, `Chars`, `PathCons`), and the sugar that builds them (`Symbol!`, `Product!`, `Sum!`,
  `Path!`, `Struct!`, `Enum!`) keeps a page each too.
- **A construct documented inside another page moves to its own page** in the directory its kind
  belongs to.

**Enumerate each group against the source when you port it,** rather than trusting a stub's title,
and update the counts in [pages/reference.md](../pages/reference.md) and
[information-architecture.md](../information-architecture.md) in the same change.

**When a written page is split, change every link into it,** in `docs/reference/` and in the
Concepts, which use another link form, and split its `example-code` file with it.

**Two pages in the section document no construct:** the [compile-errors
page](../pages/compile-errors.md) and the [glossary](../pages/glossary.md). A reader looks each one
up by a name they have, so both sit inside the reference, and each has its specification in its
record. Every *Common mistakes* section links a class on the compile-errors page instead of
explaining it again.

## The layered page

**Every reference page descends through the same six sections, in the same order, by reader level.**
A beginner stops after *Overview* and *Usage*, a working developer reads to *When to use it*, and
only an advanced reader continues into the machinery.

- **Overview:** one or two paragraphs readable after the first tutorial. State the problem before
  naming any mechanism, and gloss or link every term a newcomer lacks. The first paragraph names
  Context-Generic Programming once and links the Introduction, because a reader who searched for the
  construct may land here first. Where the construct concerns choosing an implementation (a
  component, a provider, a wiring macro), relate a short form of the tag line to its job, as in "CGP
  enables pluggable trait implementations in Rust, and `delegate_components!` is where a context
  picks them"; a type-level building block leaves it out, per the [naming
  rule](../../communication-strategy/messaging.md#the-naming-rule). This is the internal Purpose
  section rewritten for a reader without the skill, and the section most often ported badly.
- **Usage:** every accepted form, each argument and option, and the defaults, from the internal
  Syntax section. The [coverage rule](README.md#layering-the-depth) makes it exhaustive: every form
  the parser accepts is here, rare, advanced, and legacy ones included. **Enumerate against the
  parser,** not the internal document; **give the forms a spine,** naming independent axes (an
  operator, a key form, a value form) and taking them in turn; and **say when the forms combine,**
  with one example combining them. Order carries the beginner: the common form first, then advanced
  and legacy forms, each legacy form marked with its replacement. A large grammar stays a long
  section; judge it by whether a beginner can stop early and an advanced reader can find every form.
- **Examples:** at least one realistic, self-contained example, more where forms differ
  meaningfully, preferring code verified in [examples/](../../examples/README.md).
- **When to use it:** the situations the construct is for, the alternative when it is not, and the
  neighbour a reader may have wanted. It folds in the internal [guides](../../cgp/guides/README.md),
  which have no public home. It sits after the examples on purpose, because a reader judges between
  constructs better having just seen one in use.
- **Under the hood:** the exact expansion, with before/after blocks, required on a macro, attribute,
  derive, or trait page, because a Rust programmer will not adopt macros they cannot see through.
  The heading marks it as internals, so it needs no admonition. Check it with `cargo cgp expand`,
  since it drifts most. For a macro or attribute with custom syntax, a **`## Formal grammar`**
  section follows it, in the Rust Reference's
  [notation](https://doc.rust-lang.org/reference/notation.html), under the internal
  [conventions](../../cgp/writing-guide.md#syntax-grammar-conventions). The argument-free macros
  (`#[async_trait]`, `#[cgp_auto_dispatch]`, `#[cgp_auto_getter]`) have no grammar section.
- **Common mistakes:** corner cases, surprising behavior, and open bugs, from the internal Known
  issues, omitted when there are none and never softened.

The page closes with three short lists: **Related constructs**, each with a phrase saying how it
relates; **The ideas behind it**, the Concepts pages that explain the construct, each with a phrase
saying what it adds, as a route rather than a substitute for the page's own summary; and **Source**,
linking the implementation on GitHub.

Two groups vary the descent:

- **Built-in component pages** (`components/`) replace *Under the hood* with a **Definition**
  section right after *Overview*, because the generated machinery is the ordinary component
  expansion the attributes' pages and the [Concepts tier](explanation.md) explain. Definition shows
  the component's trait and explains each attribute on it (`#[cgp_component]`, `#[cgp_type]`,
  `#[cgp_getter]`, `#[async_trait]`, `#[prefix]`, `#[derive_delegate]`, `#[use_type]`) in a bullet
  linking the attribute's page. Key each bullet by the bare attribute name (`#[prefix]`, not its
  arguments), and group an attribute used twice into one bullet.
- **Trait pages** (`traits/`) add a **Definition** right after *Overview* and keep *Under the hood*.
  Definition shows the trait's own item (`pub trait`, `pub struct`, associated const, or function),
  taken from the internal Definition section, and explains its generic parameters, associated types,
  receivers, supertraits, defaults, and attributes; move the definition out of *Overview* or *Usage*
  so it appears once. *Under the hood* shows how the macros generate and consume it. Each trait page
  states where its traits are imported from, since about half are outside the prelude.

The macro, attribute, and derive groups have no *Definition* section.

## Conventions the port must follow

These mechanics are settled; copy them rather than rediscover them.

**Front matter:** [seo.md](../seo.md#titles-and-descriptions) holds the rules for the `title` and
the `description`. A page whose heading is a construct's name carries a `title` with the name first,
then its job, under about 45 characters. Sidebar labels are plain text, so they carry no backticks.

**Headings and admonitions:**

- **Anchors come from heading text,** because the MDX setup rejects `{#custom-id}`, so a linked
  heading cannot be reworded freely.
- **An admonition's title is a heading on its own line:** `:::info`, a blank line, then
  `### Still being written`. On this installation `:::info Still being written` is not a directive
  and renders as three plain paragraphs without a build error. The bracket form
  `:::info[Still being written]` also renders, but the heading form was chosen because it makes the
  title a link target and a table-of-contents entry.

**Glossing "context":** every page that uses the word above *Under the hood* glosses it on first
use, because a reference page is read on its own. Use a gloss that
[vocabulary.md](../../communication-strategy/vocabulary.md#terms-to-use) gives. This is the
convention most easily dropped. `Product!`, `Sum!`, `Struct!`, `Enum!`, `Path!`, and
`#[async_trait]` never use the word, so they need no gloss.

**The provenance line** takes the wording for reference pages in
[ai-disclosure.md](../../communication-strategy/ai-disclosure.md#the-wording-by-page-kind), on a
written index as well.

**Verification:**

- **Compile every snippet** against `cgp` 0.8.0 in the [`example-code`
  crate](../site.md#the-example-code-crate), with a `check_components!` assertion per wired context,
  and a rejected snippet as a compile-fail fixture. A page documenting a failure quotes the message
  the compiler actually produced.
- **Check every expansion with `cargo cgp expand --lib --item`** on each item the page shows (for a
  component: the consumer trait, the provider trait, the wired context, and the provider; for a
  `#[cgp_fn]`: the generated trait), never against the internal document. Treat a remembered path
  expansion as suspect: an `@`-path key's tail is a generic parameter, not `Nil`, and `expand`
  resugars unevenly, returning an `open` header's redirect target as `Path!(@Component)` while each
  entry's key stays a raw `PathCons` list, so a page showing both says so.

## Generated machinery

**A page for a construct a user never writes opens with a *Generated machinery* notice.** The macros
generate such a construct's impls and the library's recursions consume it, so a reader meets the
name in an expansion or an error, and a page written like `#[cgp_impl]`'s reads as an instruction.

The notice is an `:::info` block after the one-line summary and before *Overview*, the position and
shape of the notice headed *The legacy form* on
[`#[derive_delegate]`](../../cgp/reference/attributes/derive_delegate.md). A page carries at most
one: legacy means *superseded, prefer the replacement*; this one means *current, but not yours to
write*. The block says three things:

- **That the reader is not expected to use it,** in bold, first.
- **Which macro or provider produces or consumes it,** linked.
- **What the page is therefore for:** making an expansion or a diagnostic that names it legible.
  Name the narrow case where a reader does write it (their own monad, a hand-written getter
  provider).

**Do not let the notice contradict the page:** if *Usage* gives an import path and a bound, say the
construct is rarely reached, and why. **Do not apply it to a construct whose methods a reader
calls**: `HasBuilder` and `ExtractField` are generated, but a reader calls `builder()` and
`extract_field`. **A section that is entirely machinery says so once, in its overview:** the
`types/` pages carry no notice, while `traits/`, where generated constructs sit among written ones,
uses the per-page notice.

## Linking

A reference page links these places, and never the knowledge base:

- **Elsewhere on the site:** the [tutorial](tutorial.md) that teaches the construct, the
  [Projects example page](project.md#the-example-page) that shows it in a program, the
  [explanation page](explanation.md) behind it, and other reference pages. Prefer a tutorial when a
  reader would rather see it working. A mention of `cargo cgp check` links
  <https://contextgeneric.dev/docs/tooling/cargo-cgp/check>, not the tool's repository.
- **External Rust documentation,** from the table below, so every page links one place per concept:
  the Rust Reference for precision, the Rust Book for teaching. Book chapter numbers shift between
  editions, so recheck a Book link when revising.
- **The source on GitHub,** in the Source list.

| Concept a page may assume | Link to |
|---|---|
| Traits and trait bounds | [Rust Book: Traits](https://doc.rust-lang.org/book/ch10-02-traits.html) |
| Generic parameters | [Rust Book: Generic data types](https://doc.rust-lang.org/book/ch10-01-syntax.html) |
| Lifetimes | [Rust Book: Lifetime syntax](https://doc.rust-lang.org/book/ch10-03-lifetime-syntax.html) |
| Trait implementations, coherence, the orphan rule | [Rust Reference: Implementations](https://doc.rust-lang.org/reference/items/implementations.html) |
| Associated types and constants | [Rust Reference: Associated items](https://doc.rust-lang.org/reference/items/associated-items.html) |
| Procedural macros | [Rust Reference: Procedural macros](https://doc.rust-lang.org/reference/procedural-macros.html) |
| Supertraits | [Rust Reference: Traits](https://doc.rust-lang.org/reference/items/traits.html) |
| Trait objects and dynamic dispatch | [Rust Reference: Trait objects](https://doc.rust-lang.org/reference/types/trait-object.html) |
| `PhantomData` | [std: `PhantomData`](https://doc.rust-lang.org/std/marker/struct.PhantomData.html) |
| The grammar notation used in a formal grammar | [Rust Reference: Notation](https://doc.rust-lang.org/reference/notation.html) |

For a blanket implementation, which the Rust Book covers only in passing, link the external
explanation the [Hello World tutorial](../tutorials/hello-world.md) uses.

## The index and completeness

**The category needs a written index page, not a generated list.** It opens with the handful of
constructs a newcomer needs, then groups the rest by job, in the shape of the internal
[reference index](../../cgp/reference/README.md), so a reader who does not yet know the construct's
name can find it.

**Completeness is an obligation:** every construct the `cgp` crate exports has a page or a named
place in a consolidated one, and a construct added to the library gets its page and its entry in the
reference index in the same change as its internal document.

## Checking a draft

- **Read only *Overview* and *Usage*** and ask whether a reader who has finished one tutorial knows
  what the construct is and how to write it; porting breaks this most reliably.
- **Count the forms against the parser** in `cgp-macro-core`: every branch has a place on the page.
  A page covering most of a grammar is the normal, invisible failure.
- **Ask whether a reader would ever type the construct's name;** if not, the page needs the
  *Generated machinery* notice (outside `types/`), and nothing below may contradict it.
- **Search for links into the knowledge base,** and for a page that sends the reader to docs.rs for
  something it should explain.
- **Look for a walk through building something,** which belongs in a [tutorial](tutorial.md), and
  for `DelegateComponent`, `IsProviderFor`, or a `Symbol<…>` list above *Under the hood*.
- **Check each legacy form:** *When to use it* names its replacement and says that the old form
  appears in existing code.
- **Check the expansion with `cargo cgp expand`,** not the internal document.
- **Check the descent:** nothing from *Under the hood* above it, nothing a beginner needs below the
  examples.
- **Check the "context" gloss mechanically,** allowing for the phrase wrapping across lines and for
  its permitted variants, and ignoring `MyContext` inside code blocks.
- **Check the page is in the index** and that its *Related constructs* point at real pages.
