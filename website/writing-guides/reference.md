# Writing a reference page

The reference has two kinds of page. A **construct page** is a short page on one CGP construct, for
a reader who knows its name. A **group page** teaches what related constructs share, and lists them
all with a line on each.

- **Where they live**: `docs/reference/`, in one subdirectory for each [group](#the-groups)
- **Voice**: project voice, per
  [voice.md](../../communication-strategy/voice.md)
- **Derived from**: the internal reference at `cgp/reference/`, which stays the source of truth
- **Record**: [pages/reference.md](../pages/reference.md)
- **Downsides**: only the construct's own conditions, as the [tone
  table](../../communication-strategy/messaging.md#tone-and-costs-by-surface) sets; the page for
  `UseDyn` says that its calls go through a vtable

## The canonical reference

The site reference is the canonical place to look a construct up, complete enough that a reader
never needs docs.rs. CGP's constructs are procedural macros, and rustdoc cannot show what a reader
needs: the trait pair a macro generates, the wiring it joins, and the code it desugars to. The
crate's [docs.rs](https://docs.rs/cgp) entry has also never been filled in. So only the Resources
index links it; a page never defers to rustdoc for anything a reader needs; and a construct that
exists without a page is a defect. [information-architecture.md](../information-architecture.md)
records the surface.

## Adding or updating a page

The internal document under `cgp/reference/` is the source of truth. A change to a macro updates the
code, the internal document, and the public page, in that order and in the same change. A page may
simplify or reorder its document but never knows more, so check a detail that only the page carries
against the source and add it to the document. Before a page is written again, compare the old page
with the document, and move each fact that still holds and that only the page has.

The documents are written for an agent that has loaded the `/cgp` skill. They supply the facts, the
code, and the limits, and their opening and background have to be written new for a reader who meets
the construct here. A page also differs from its document in its links, which go to public pages, as
[the replacement table](README.md#replacing-internal-links) gives.

## Granularity

Every publicly nameable macro, attribute, derive, trait, component, provider, and type gets its own
page, and no page's title is a list of names. The author decided on this form, in the style of a
wiki, so that other pages can link each construct easily. The rule covers a trait that only mirrors
another (mutable, borrowed, or provider-side) and each member of a family: the seven builder traits
get seven pages.

The pages stay short because the shared details are on the group page, which a construct page links
in its first sentence. One internal document can feed several pages. [The
map](../pages/reference.md#the-map-from-internal-documents) names them, and changes with a page that
is added, renamed, or split.

The rule's edges:

- **Components:** a component is one construct even though it generates a consumer trait, a provider
  trait, and a marker; two components are two pages. A by-reference or async variant is its own
  component and page, as `computer.md` feeds `Computer`, `ComputerRef`, `AsyncComputer`, and
  `AsyncComputerRef`.
- **Provider aliases get their own page.** An alias such as `WithType` or `WithContext` is a
  spelling of `WithProvider<Inner>`, and a reader who reaches for it by name needs a page. It states
  what the alias expands to, and has the wiring form. Where the inner provider has no directly
  wireable form (`WithFieldRef`, `WithDelegatedType`), the alias page holds the wiring form and the
  inner page the mechanism.
- **Small names stay on the page of the construct that they serve.** Examples are the markers
  `IsPresent`, `IsNothing`, `IsVoid`, `IsOptional`, `IsRef`, and `IsMut` with
  [`MapType`](../../cgp/reference/traits/map_type.md) or `MapTypeRef`, `LogSite` and `LogFields`
  with `LogEvent`, the six level types together, `TypeKey` with `IsTypeComponent`, and the markers
  of a builder step with `#[builder]`. Each has a row in the index's *Looking for a name you don't
  see?* table.
- **Two macros share a page:** `#[cgp_provider]` and `#[cgp_new_provider]` differ only in whether
  the struct is declared.
- **A type-level list and the macro that builds it** are separate pages, as `Cons` and `Product!`
  are. The group page explains the family once.
- **The open form of `#[use_type]` has a page of its own,** beside the plain import.

Enumerate each group against the source when its pages change, rather than trusting a stub's title,
and update the counts in [pages/reference.md](../pages/reference.md) in the same change. When a page
is split, change every link into it, in `docs/reference/` and in the Concepts, which use another
link form, and split its `example-code` file with it.

Three pages in the section document no construct: the [compile-errors
page](../pages/compile-errors.md), the [glossary](../pages/glossary.md), and *Crates, features, and
imports*. The first two have their specification in their records. The third says which crates an
application depends on, what the features of `cgp` turn on, and where a name outside the prelude is
imported from, from [crates and features](../../cgp/reference/crates-and-features.md). A construct
page links a class on the compile-errors page instead of explaining it again.

## The groups

A group holds the constructs that a reader uses or compares together, whatever kind of item each one
is. The subdirectories therefore follow the subject, and not the kind, as `cgp/reference/` does:

| Group | Directory | What the group page explains |
| --- | --- | --- |
| Components and providers | `components/` | The two traits, the key, and the two meanings of `self` |
| Functions and modules | `functions/` | One implementation without wiring; types that hold abstract types |
| Dependencies | `dependencies/` | A need of the implementation, and a promise of the trait |
| Fields | `fields/` | Reads by borrow, copy, and clone; an argument and a getter compared |
| Abstract types | `abstract-types/` | Declare, bind, and import; the type and its key |
| Wiring | `wiring/` | A table, its keys, and how a lookup ends |
| Checking | `checking/` | Lazy wiring, and what a check covers |
| Runtime choice | `runtime-choice/` | A provider as a value |
| Enum dispatch | `enum-dispatch/` | Dispatch on a value and on a type |
| Namespaces | `namespaces/` | One key for a whole path; final bindings |
| Error handling | `error-handling/` | Raise and wrap; the setup with `anyhow` |
| Logging | `logging/` | Levels as types and the filter; the setup with `tracing` |
| Handlers | `handlers/` | Sync or async, fallible or not |
| Extensible data | `extensible-data/` | Data as a list of names and types |
| Type-level names and lists | `type-level/` | How to read such a type in an error |

The directory for errors is not called `errors/`, because the compile-errors page has the address
`reference/errors`. Every construct page has exactly one group.

**Two groups have subgroups,** since their constructs are too many for one table. Each subgroup is a
directory in the group's, with a page in the form of a group page. The table gives each one's name
and directory:

| Group | Subgroups |
| --- | --- |
| Handlers | Components and macros, `components/`; combinators, `combinators/`; dispatch combinators, `dispatch/`; monads, `monads/` |
| Extensible data | Derives and shapes, `shapes/`; builder functions, `builder-functions/`; builder traits, `builder-traits/`; optional fields, `optional-fields/`; extraction, `extraction/`; casts, `casts/`; maps over fields, `maps/` |

The page of such a group still names and links every construct, in one row for each subgroup, and
the page of the subgroup has the line on each. *Extensible data* says that most readers need only
the derives and the builder functions, and puts these two first.

### Addresses

A page's address and its file can differ, because links outside the docs name the address:

- **A construct page keeps its address when it moves,** by a `slug` in its front matter that starts
  with `/` and gives the address below `/docs`, as `slug: /reference/macros/cgp_fn`. The rustdoc of
  the published crates links these addresses.
- **A new page** takes the address that the rustdoc already gives it, or one of the same form, which
  the rustdoc then links.
- **A group page has the address of its directory,** such as `reference/fields`. An overview page
  that it replaces leaves a redirect stub, as [site.md](../site.md#addresses-and-redirects) gives.
- **The page of the subgroup on monads keeps the address `reference/providers/monad`,** because the
  rustdoc links its heading *The monad markers*, and a stub loses the heading of a link.

### Anchors to keep

Published posts and the rustdoc link these headings, and neither changes with the page. A page that
drops or rewords one keeps its anchor, by an explicit id such as `{#under-the-hood}` on the heading
that now has the content:

| Page | Anchors |
| --- | --- |
| `#[cgp_fn]` | `under-the-hood` |
| `#[cgp_impl]` | `importing-the-component-key` |
| `delegate_components!` | `choosing-a-provider-per-type-the-open-statement`, `defining-the-target-at-the-same-time`, `the-key-forms`, `the-namespace-statements` |
| The subgroup on monads | `the-monad-markers` |

Links from other docs pages are corrected with the page, and the build stops on one that is missed.

## The group page

A group page teaches. Its reader has a task and does not know yet which construct serves it. It has
these parts, in this order:

1. **Opening:** one or two sentences on what the constructs let a reader do. They name
   Context-Generic Programming in full and link the Introduction.
2. **Example:** one program in which the group's constructs work together. Code stands within about
   100 words of the top of the page.
3. **Background:** the idea that the constructs rest on, in at most three short parts, each under a
   heading that names it. It links the concept page, which says why the design is so, and the
   tutorial that uses the constructs, where one exists.
4. **When to use it:** which construct to choose, and when none of them is needed. The advice of the
   internal [guides](../../cgp/guides/README.md) that concerns the group goes here.
5. **Rules for the group:** the imports, limits, and errors that hold for all of it.
6. **The constructs:** a table with each name, its link, and one line on what it does.

A group page does not list the forms of a construct, which are on the construct's page. Settle which
page owns a question before writing: the concept page says why, the group page says which, and the
construct page says how.

## The construct page

A construct page is for lookup. Its reader has the name, from code, an error, or another page. It
has these parts, in this order, and leaves out a part with nothing in it:

1. **Summary:** one or two sentences on what the construct does. They name Context-Generic
   Programming in full, link the Introduction, and link the group page. It stands under the page's
   title, without a heading.
2. **Example:** the smallest complete use, within about 100 words of the top.
3. **Forms:** every accepted form, argument, option, and default, with each rule beside the form
   that it limits. For a component or a trait, the forms are its definition with its parameters,
   supertraits, and attributes, and the path to import it from.
4. **Expansion:** the exact generated code, for a macro, an attribute, or a derive. A Rust
   programmer will not adopt macros they cannot see through. A macro with custom syntax also gets a
   **Formal grammar** part after it, in the Rust Reference's
   [notation](https://doc.rust-lang.org/reference/notation.html), under the internal
   [conventions](../../cgp/writing-guide.md#syntax-grammar-conventions).
5. **Errors:** only the mistakes whose message misleads, and open bugs, which are never softened.
6. **Source:** one line with the link to the code on GitHub.

These rules apply to the parts:

- **Short means without repetition.** A provider or a marker may need about 150 words. A macro with
  many forms, such as `delegate_components!`, stays long, because the site is the only public place
  for its forms. The [coverage rule](README.md#layering-the-depth) decides what belongs on the page.
- **Enumerate the forms against the parser,** not the internal document. Give a large grammar a
  spine: name its independent axes (an operator, a key form, a value form), take them in turn, and
  say when they combine, with one example that combines them.
- **Order the forms for the beginner:** the common form first, then the advanced ones, then the
  legacy ones.
- **Do not repeat the group page.** A construct page has no section on when to use the construct, on
  related constructs, or on the ideas behind it.

**Two kinds of construct say so in the summary,** in one sentence that nothing below contradicts:

- **A legacy form:** that existing code uses it, and which construct replaces it.
- **Generated machinery,** whose impls the macros write and whose methods a reader never calls:
  which macro writes it, and that a reader meets it in an expansion or an error. Name the narrow
  case where a reader does write it, such as their own monad. Do not say this of `HasBuilder` or
  `ExtractField`, whose methods a reader calls.

## Page conventions

These mechanics are settled.

**Front matter:** [seo.md](../seo.md#titles-and-descriptions) holds the rules for the `title` and
the `description`. A page whose heading is a construct's name carries a `title` with the name first,
then its job, under about 45 characters. A page that covers two constructs names both and leaves the
job out. Sidebar labels are plain text, so they carry no backticks.

**The name:** both kinds of page name Context-Generic Programming once, as the [naming
rule](../../communication-strategy/messaging.md#the-naming-rule) asks. A short form of the tag line
fits only where the subject is the choice of an implementation, as on the group pages for components
and for wiring.

**"Context" and other terms:** link the [glossary](../pages/glossary.md) at the first use of a term
that a newcomer lacks, and do not explain it again.

**Errors and logs:** an example that only needs some error uses `#[handle_error]` with `anyhow`, and
one that logs uses `tracing`, by the rule on [default
backends](../../communication-strategy/messaging.md#default-backends). An example keeps another
error type where that type is its subject, such as the enum that `RaiseFrom` converts into.

**Headings and admonitions:**

- **Anchors come from heading text,** so rewording a linked heading breaks its links, unless
  `{#old-anchor}` after the text keeps the earlier anchor.
- **An admonition's title is a heading on its own line:** `:::info`, a blank line, then
  `### Still being written`. On this installation `:::info Still being written` is not a directive
  and renders as three plain paragraphs without a build error. The bracket form
  `:::info[Still being written]` also renders, but the heading form was chosen because it makes the
  title a link target and a table-of-contents entry.

**The provenance line** takes the wording for reference pages in
[ai-disclosure.md](../../communication-strategy/ai-disclosure.md#the-wording-by-page-kind), on a
group page and the index as well.

**Verification:**

- **Show the `use` line of each name outside the prelude** in the first example that needs it, on
  both kinds of page. A reader copies the example, and a missing import is the first error that they
  would meet.
- **Compile every snippet** against the release that the site documents, in the [`example-code`
  crate](../site.md#the-example-code-crate), with a `check_components!` assertion per wired context,
  and a rejected snippet as a compile-fail fixture. A page documenting a failure quotes the message
  the compiler actually produced.
- **Check every expansion with `cargo cgp expand --lib --item`** on each item the page shows (for a
  component: the consumer trait, the provider trait, the wired context, and the provider; for a
  `#[cgp_fn]`: the generated trait), never against the internal document. Treat a remembered path
  expansion as suspect: an `@`-path key's tail is a generic parameter, not `Nil`, and `expand`
  resugars unevenly, returning an `open` header's redirect target as `Path!(@Component)` while each
  entry's key stays a raw `PathCons` list, so a page showing both says so.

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
- **The source on GitHub,** in the Source line.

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

The category needs a written index page, not a generated list. It opens with the handful of
constructs a newcomer needs, then has one line for each group, so a reader who does not yet know the
construct's name can find it. Its *Looking for a name you don't see?* table routes the small names.

**Completeness is an obligation:** every construct the `cgp` crate exports has a page or a named
place in one, and its group page links it. A construct added to the library gets its page, its row
on the group page, and the link from its rustdoc in the same change as its internal document. An
attribute that another macro reads has no rustdoc of its own, so the rustdoc of that macro links the
attribute's page. An item without a page links the one that explains it.

## Checking a draft

On a group page:

- **Read down to the end of *Example*** and ask whether a reader who has finished one tutorial knows
  what the group is for.
- **Compare the page with its concept page.** A paragraph that would fit there belongs there.
- **Check the table:** it has every construct in the directory, and each link opens its page.

On a construct page:

- **Count the forms against the parser** in `cgp-macro-core`: every branch has a place on the page.
- **Read the summary of a legacy or generated construct,** and check that nothing below contradicts
  it.
- **Check the expansion with `cargo cgp expand`,** not the internal document.
- **Compare it with the group page,** and cut what both say.

On both:

- **Count the words before the first code.** More than about 100 need a reason in the page's record.
- **Search for links into the knowledge base,** and for a page that sends the reader to docs.rs for
  something it should explain.
- **Look for a walk through building something,** which belongs in a [tutorial](tutorial.md).
- **Keep `DelegateComponent`, `IsProviderFor`, and a `Symbol<…>` list below the example,** unless
  the page is about one of them.
- **Run [the checks for substance](README.md#checks-for-substance).**
