# The front page

The front page makes the idea of CGP click in one screen, then argues for it in a five-section essay
that routes each reader onward.

- **URL:** <https://contextgeneric.dev/>
- **Source:** [src/pages/index.tsx](https://github.com/contextgeneric/contextgeneric.dev/blob/main/src/pages/index.tsx),
  its stylesheet `index.module.css`, and the feature cards in
  [src/components/HomepageFeatures/](https://github.com/contextgeneric/contextgeneric.dev/tree/main/src/components/HomepageFeatures)
- **Written from:** [messaging.md](../../communication-strategy/messaging.md) for the name, the tag
  line, the reassurance line, and the features, and
  [claims.md](../../communication-strategy/claims.md) for the problems, strengths, and costs
- **Status:** Current
- **How it was made:** written by an agent from this base, level one of the four in
  [ai-disclosure.md](../../communication-strategy/ai-disclosure.md), and revised with the author
  over several reviews. The author has read the page in full. It carries no provenance line, by the
  author's decision, because it presents the project.

## The page's job

A reader leaves able to say what CGP does and why it might matter to them. A reader who can tell a
colleague that "it lets one trait have several implementations and each type picks one, resolved at
compile time" has been served even without a click. The page therefore explains with prose and code,
and it stops before teaching: it never tells the reader what to type. Each selling point answers a
question that the reader has just met.

The page has two tiers, because its two readers differ in patience. The first screen stands alone,
since [most viewing time](https://www.nngroup.com/articles/scrolling-and-attention/) goes to it, and
nothing in it depends on the text below. Below it, a bounded essay runs from the constraint to the
payoff to the cost, for a reader who wants the argument.

Downsides follow the page's two rows of the [tone
table](../../communication-strategy/messaging.md#tone-and-costs-by-surface). The hero states none.
The cost section gives the full account, and it is the only place on the site that states the
project's maturity.

### The first screen

The first screen holds these elements, in this order, and nothing else:

- **The name, then the tag line, verbatim.** The hero names Context-Generic Programming in text, so
  readers and search engines can read it, and states the [tag
  line](../../communication-strategy/messaging.md#the-tag-line) whole beneath it.
- **The reassurance line, with the install line.** The [reassurance
  line](../../communication-strategy/messaging.md#the-pitch) is verbatim too. It keeps a reader from
  taking "language extension" for a new language, or "pluggable" for a runtime framework.
  `cargo add cgp` sits beside it, with a button that copies it.
- **The code pair:** the implementations Rust rejects, then the same implementations under CGP, as
  [The example](#the-example) specifies.
- **Two links:** *Quickstart*, for a reader ready to try CGP, and *Newsletter*, which opens the
  Substack publication in a new tab, by the author's decision of 2026-12-21. A third link would
  dilute both. The GitHub star widget may stay, since it is social proof rather than a call to
  action.

### The essay

The essay has five sections, in the order the questions occur to a reader. Each answers one question
and stops:

1. **Why Rust allows only one implementation, and what CGP changes.** The section presents coherence
   as a guarantee that a bound such as `T: Display` relies on, before it improves on it. It names
   one workaround, the newtype, then says that each implementation gets a type of its own and that
   each wired type names one provider. It ends by moving the choice from the data type to a type
   that stands for an application, which is the page's first use of the word *context*. The section
   shows no application in code, because a second example would add a domain to learn. It stays at
   three short paragraphs, for the guarantee, the move, and the context, by the author's request of
   2026-11-18, and links *Bypassing coherence* and *Consumer and provider traits* for the rest.
2. **What the choice buys.** The first four [headline
   features](../../communication-strategy/messaging.md#the-headline-feature-set) are cards, under
   their titles word for word and in their order. Each card is tied to what the reader has just seen
   and links the page that [seo.md](../seo.md#the-tag-line-and-the-features) maps the feature to,
   and a line below links the Overview. The reassurance line already states the fifth feature. The
   cards say "per application" rather than "per context", except the one that points back at the
   hero, which says "each type".
3. **What goes further than trait implementations.** Six tiles have one or two sentences each. The
   first three serve an application developer: errors and logging, which links the tutorial, a
   provider chosen at runtime, and application builders. Abstract types, extensible records and
   variants, and handlers follow. The abstract-types sentence carries the payoff: an error type or a
   runtime stops being a parameter that every layer declares. The runtime tile says that the choice
   is among the providers that the program was built with.
4. **What it costs.** The section opens on when a plain trait is enough, then gives the costs: more
   declarations, compile-time work, verbose raw errors with the canonical [`cargo cgp check`
   qualification](../../communication-strategy/vocabulary.md#terms-to-use), a young ecosystem, and
   learning time with the agent skill beside it. The maturity statement says that the ecosystem and
   the community support are small, that an adopter of a mission-critical project should expect to
   investigate some problems alone, and that `cargo-cgp` is an early release. The section ends by
   advising a try on a small part of a project whose implementations already vary, and links
   *Modularity Hierarchy*.
5. **Where to start.** One card per reader follows the [conversion
   ladder](../../communication-strategy/formats.md#the-conversion-ladder), from trying CGP to
   helping build it. Each card gives its reason as a complete sentence.

A section that wants a second code block, a second example, or a paragraph of mechanism has outgrown
the page. Move that material to the page that owns it, and keep a paragraph and a link. The maturity
statement alone never moves. The pages that take the rest are [*Bypassing
coherence*](concepts.md#bypassing-coherence), [*Consumer and provider
traits*](concepts.md#consumer-and-provider-traits) with *Impl-side dependencies*, [*Modularity
Hierarchy*](concepts.md#modularity-hierarchy), and the [Overview](overview.md).

## The example

The example is a trait that the snippet defines, implemented twice over two ordinary Rust bounds
that overlap, then wired per type. It is `CanEncode` over `Display` and `AsRef<[u8]>`, with the
providers `EncodeAsText` and `EncodeAsBytes`, and wiring for `u64`, `String`, and `Vec<u8>`.

The example is a value context whose component targets `Self`, since `u64`, `String`, and `Vec<u8>`
are the data being encoded. Most CGP code wires a type that stands for an application instead. This
shape stays, because only here do the two blocks differ by nothing but the annotations while the
first fails with a real `E0119`. The site teaches the application shape second to make up for it: at
the end of section 1, on *Consumer and provider traits*, and in the applied tutorial, second in its
section. A change to one of these reopens that choice.

A replacement example keeps every one of these properties:

- **The snippet defines the trait,** so the failure is the overlap rule. A blanket impl of a foreign
  trait, such as `serde::Serialize`, fails with the orphan rule's `E0210` instead.
- **The bounds overlap on a type the reader can name,** as `String` is both `Display` and
  `AsRef<[u8]>`, and need no domain knowledge.
- **The trait has the same shape in both blocks,** and the bodies are identical, shown, and one line
  each.
- **The wiring shows at least two providers, one of them used twice,** and wires the type whose
  ambiguity caused the error.
- **The real error code appears verbatim.**

## What to keep

### The copy

- **The first block reads as a refusal, not a mistake.** Its label says that Rust rejects the
  overlapping implementations, and its comment names `String`, so a reader can check the overlap at
  once.
- **The accepted window's label says that both encoders compile, and the caption does not.** The
  caption sits under both windows, so it would read as though the rejected block compiled too
  (author, 2026-11-18).
- **The caption is two sentences:** which provider each type selects, then the pull quote "For each
  type, a call to `encode()` still selects a single encoder."
- **The bounds sit in `#[uses(Display)]` and `#[uses(AsRef<[u8]>)]`,** the idiom the
  [guides](../../cgp/guides/declaring-dependencies.md) prescribe, rather than in a `where` clause.
- **The CGP block is a fragment without a `main` or a call** (author, 2026-11-18). It opens with
  `use cgp::prelude::*;`, and neither block shows the `Display` import.
- **The hero never uses the word "context"** outside the project's name, because here the context
  and the data are one type.
- **The agent skill appears once, in one clause of the cost section,** as [the skill's
  placement](../../communication-strategy/claims.md#the-agent-skill) sets.
- **The first screen leaves out** two applications choosing differently for one type, which needs a
  parameter and path syntax, the orphan rule, coherence theory, and the features beyond trait
  implementations. Later sections or *Modularity Hierarchy* carry each one.
- **The page leaves out** a teaching sequence, a table of constructs, and the paradigm's name as a
  reason to read on.

### The layout

- **The code sits in the first screen.** The copy is on the left and the art on the right at about
  280 px, which shrinks to about 200 px between the phone layout and 1240 px. The code pair follows
  in a band of its own, side by side, with the caption under it. Do not use tabs, which hide the
  comparison.
- **Each code window states its verdict** with a cross or a tick beside its label, and marks its
  changed lines with a tint and a gutter mark, so a reader who cannot tell red from green still sees
  the difference. The rejected window numbers its lines and quotes `E0119` without the location
  line, so the error's line numbers match the page.
- **The windows never scroll sideways.** Their lines run to about 70 characters. The code sets
  smaller below 1360 px, and the windows stack below 1240 px.
- **The bands alternate between a tint and the page's background,** and each section takes the
  layout that fits it. Sections 1 and 4 keep their headings in view beside the longer column above
  996 px. The costs are a description list with a rule between rows.

### The metadata and the art

- **The page sets its own `<title>`,** *Context-Generic Programming (CGP) - Pluggable trait
  implementations for Rust*, without a suffix, by the author's decision. It uses `@docusaurus/Head`
  and sets `og:title` beside it, because Docusaurus's formatter can only put the page's name first.
  A `title` prop on `Layout` would render a second title tag.
- **The art stays.** The hero and feature illustrations were made with image models, at a quality an
  agent cannot draw in code. A new one matches the set: flat geometric shapes in the four reds
  `#7a1614`, `#b8312c`, `#e8837a`, and `#f6d3cd`, soft shadows, a plain white background, and no
  text. Until it exists, use a placeholder drawn to the same brief.
- **Every raster image ships as WebP at twice its display size.** The illustrations are decorative
  beside their titles, so their alt text is empty, while the hero's names the project.
- **The social card carries the name and the tag line.** Its generator is in the website's
  `scripts/`, and the card is made again when the tag line, the hero art, or the palette changes.

[visual-design.md](../visual-design.md) records the tokens the page uses, how the dark theme treats
the art, and why the `#costs` anchor sits on a heading.

## Checks

- **Compile the code.** The [`example-code` crate](../site.md#the-example-code-crate) holds it in
  `tests/front_page.rs`, with a `check_components!` assertion per wired type, and the rejected block
  as a fixture under `tests/compile_fail/front_page/`. The tests compare the text between the
  `front-page:` markers in `index.tsx` with the compiled code, and the quoted `E0119` with the
  fixture's snapshot. Change the page and the test in the same commit.
- **Read only the first screen.** A reader who stops there can say what CGP does. It holds two
  links.
- **Read the essay.** It has five sections, explains what Rust already does fairly, and has its cost
  section. Then run the [messaging
  checks](../../communication-strategy/messaging.md#checking-a-draft).
- **Look at the rendered page** in both themes at 1920×1080, 1440×900, and 390×844, and at 1280 and
  1024 in Firefox, whose scrollbars Chrome's headless captures hide. The whole first screen fits at
  1920×1080, the caption's quote included, and the tops of both windows show at 1440×900. The images
  total under about 150 KB, and every character is in the [font
  subsets](../visual-design.md#two-self-hosted-fonts).
- **Run `scripts/theme/contrast.py` after a colour change.** It checks the diff tints, the marks,
  and the quoted error's first line.
- **Return a substantial change to the author,** who [reads the page in
  full](../../communication-strategy/ai-disclosure.md#authorship-and-review-claims).
