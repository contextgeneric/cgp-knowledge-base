# Messaging: the settled message

Present CGP with one tag line, one feature set, and the pitch that suits the reader. The surface a
piece appears on sets its tone and decides whether it mentions a downside.

Read this document and [voice.md](voice.md) before drafting a new piece, a rewrite, or a new claim.
[The reading levels](../website/writing-guides/README.md#before-writing-a-page) give less for a
smaller change to a website page. The other documents own the reasoning behind a decision:
[claims.md](claims.md) the problems, strengths, objections, and boundary, [readers.md](readers.md)
the audiences, [formats.md](formats.md) each format's shape, and [vocabulary.md](vocabulary.md) the
terms.

## Tone and costs by surface

Most public writing advocates for CGP. It shows what CGP does well and leaves out CGP's general
downsides. Only the evaluation pages weigh every pro and con, because their readers came to decide.
Choose the row for the surface before drafting:

| Surface | Tone | What it says about downsides |
| --- | --- | --- |
| Social posts, post titles and excerpts, the announcement bar, the front page's hero | Enthusiastic, payoff-first, one striking result | Nothing. Each claim is worded so that it is true as written. |
| Blog posts, release posts, talks, and other developer advocacy | The author's warm, excited voice, with the depth the subject needs | A limit only when it is [directly related](#when-a-downside-is-directly-related); "what's next" as an invitation. |
| Front page below the fold | Confident explanation | Its cost section: the complete, objective account, and the only statement of maturity on the site. |
| Repository and crate READMEs, and other public documents that present a project | As the front page: an enthusiastic opening, a confident body | Nothing. The website carries the costs and the maturity. |
| Overview, Introduction, Quickstart, tutorials | Encouraging and clear | One sentence linking the cost section, or limits specific to the step, such as the need for `check_components!`. |
| Concepts pages | Explanatory and fair | A limit only where the idea has a specific one. |
| Reference pages | Precise | Only the construct's own conditions and limits. |
| `cargo-cgp` pages | Precise | The [canonical qualification](vocabulary.md#terms-to-use), since it states what the tool does. |
| *Modularity Hierarchy* and the comparisons | Measured and objective | The full decision guide, both sides' costs, and where another tool wins, from [claims.md](claims.md#when-not-to-reach-for-cgp). |
| Projects pages, language-design posts | Measured | The project's or the argument's own limits, without CGP's general costs. |
| Resources and Contribute | Plain and welcoming | Nothing. They route the reader. |
| The AI section | Factual | The limits of AI's role, of the knowledge base, and of the skill, without CGP's general costs. |
| Release notes | Precise | The release's breaking changes, each with its replacement. |
| Discussion replies | Friendly and direct | The answer to the objection the reader raised, from [claims.md](claims.md#the-objections-readers-bring), without volunteering others. |

The honesty rules hold on every surface: never overclaim, never invent evidence, never disparage another tool, and
keep each claim's scope. [Accurate criticism](#criticism-of-libraries-and-language-features) of a library is not
disparagement.

**The evaluation pages are the front page's cost section, *Modularity Hierarchy*, and the
comparisons.** Together they give a reader who is deciding whether to adopt CGP every cost,
alternative, and boundary, so a repository's README does not need a section of its own.

### When a downside is directly related

State a downside in an advocacy piece only when it passes one of these tests:

- **The claim is false without it.** Reword the claim before adding a caveat: "provider selection
  adds no runtime lookup" is true as written, while "CGP is fast" would need one.
- **The reader meets it by following the piece.** Examples are the migration steps for a breaking
  change, the `check_components!` call that makes a wiring mistake fail the build, or a snippet that
  needs another crate.
- **The reader asked.** A reply answers the objection raised, and only that one.

Every other downside stays out, however true it is. The sentences below describe CGP as a whole
rather than the passage they follow. Repeating them argues against the piece they appear in. Write
the second column instead:

| Leave out | Write instead |
| --- | --- |
| "CGP is not always needed", "a plain trait is enough for one implementation" | The problem the piece solves. A reader without that problem can already tell. |
| "CGP is at an early stage", "the community is small" | Nothing, or an invitation, such as asking readers what they would build with it. |
| "CGP takes time to learn" | The first step: one function, one trait, or the Quickstart. |
| "The compiler errors are verbose" | In a piece about errors, the `cargo cgp check` output for the mistake shown. Elsewhere, nothing. |
| "CGP adds declarations and wiring" | The code, which shows the reader its size. |

### Criticism of libraries and language features

A piece may criticize a library, and does not criticize one side of a language-level comparison:

- **Libraries:** name a real problem of a library or its design where it explains what CGP
  offers, as in "the logger became hidden global state". Check the claim against the library's
  documentation, and state what the library does offer where the claim would mislead without it.
- **Language-level comparisons:** describe static and dynamic dispatch, or another pair of language
  features, by the need that each serves. Present a choice at runtime as an option, and never as a
  mistake that static dispatch corrects.

## The confident claims

A writer states these claims plainly on any surface, social posts included. Each carries a limit
that tells the writer how far the wording may go. The limit stays out of the copy. The first group
covers choosing an implementation:

- **"Two implementations Rust would reject as overlapping can both exist, and each type picks the one it uses."**
  Limit: Rust's coherence still applies to the generated impls, so never write "CGP disables coherence".
- **"The choice is made at compile time, with no runtime lookup: the call is a direct call."**
  Limit: the claim covers provider selection through static wiring, so never write "CGP code is
  faster". Leave the claim off a passage that wires a component to `UseDyn`, whose calls go through
  a vtable.
- **"CGP is a library on stable Rust, and you can start with one trait in an existing project."** Limit:
  `cargo-cgp` provisions its own pinned nightly, so the claim names the library.
- **"Hypershell and cgp-serde are real programs built with CGP."** Limit: both are proofs of
  concept, so never imply production use. The claim names only these two and leaves out the Hermes
  SDK, a [legacy
  resource](https://github.com/contextgeneric/contextgeneric.dev/blob/main/AGENTS.md#legacy-resources).
- **"`cargo cgp check` points you at the root cause of the wiring errors it recognizes."** Limit:
  "it recognizes" stays, and site pages use the wording that
  [vocabulary.md](vocabulary.md#terms-to-use) gives for the page.
- **"Each application can choose its own implementation of the same trait."** Limit: it needs an application
  context, so it suits a post body better than a one-line hook.

The second group covers everyday application code, for the reader who has never met an overlapping
impl:

- **"Write `raise_error!` and `log_info!` in generic code, and let each application pick `anyhow` or
  `eyre`, `tracing` or `log`."** Limit: each application wires a backend for errors and one for
  logs. A source error that is neither a standard error nor a message needs a wiring entry of its
  own. Claim the choice between the libraries rather than the choice of output, because `tracing`
  and `log` already let an application choose where its logs go.
- **"Handle errors with `raise_error!` and log with `log_info!`, on top of `anyhow` and
  `tracing`."** Limit: the calls work under `#[handle_error]` and `#[handle_log]`, and the
  application wires one entry for each library. It sets up a `tracing` subscriber as any program
  does.
- **"One application can pick its provider at runtime, from a config file or in a test."** Limit:
  the choice is among providers compiled into the program, so never write that CGP loads plugins.
  The application must satisfy each of those providers, and each call makes one indirect call.
- **"Build your application from one small function per field, and the compiler still checks that
  none is missing."** Limit: the claim covers contexts built with builder functions. A plain
  constructor gives the same check, so present the split into independent functions as the benefit.
- **"Give each enum variant its own handler, and let each application choose which."** Limit: the
  component carries `#[derive_dispatch]`, and each variant holds one payload or none. Do not present
  the check for a missing variant as the benefit, because a plain `match` already gives it.

Other claims follow [claims.md](claims.md#the-strengths-worth-advertising), with the scope each
strength states.

## The tag line

Use the settled descriptor at first contact:

> A language extension for Rust, with pluggable trait implementations at compile-time.

Put it beneath the project name on the homepage and README, and use or echo it in talks and posts. Other pages use
the short forms in [the naming rule](#the-naming-rule). Keep the wording consistent. If readers repeatedly
misinterpret it, reassess the shared guidance from that reception rather than inventing a new descriptor for each
piece.

Each phrase answers a first-contact question:

- **"A language extension for Rust"** names the category. CGP provides macros and library constructs that expand
  to ordinary Rust. It requires neither a compiler fork nor a new grammar. "A language" or "a superset of Rust"
  overstates what a macro library provides.
- **"Pluggable"** names interchangeable implementations selected per context. "Reusable" alone misses that
  distinction, because ordinary traits already support reuse. Keep "pluggable" in the tag line even where
  "swappable" helps in an explanation.
- **"Trait implementations"** connects the idea to a Rust abstraction the reader knows.
- **"At compile-time"** says when selection happens, so "pluggable" does not suggest a runtime container, a
  dynamically loaded plugin, or a vtable lookup.

The positioning behind the line follows April Dunford's order, as
[evidence.md](evidence.md#sources-for-the-craft-this-section-borrows) records: the alternatives (plain traits and
generics, enums, `dyn Trait`, newtypes, hand-written provider patterns, dependency-injection libraries, or a future
language feature), the difference (separate provider types that contexts select, impl-side dependencies, and
context-chosen associated types, all on ordinary traits on stable Rust), the benefits (per-application selection,
behavior for foreign targets through providers, and implementation dependencies kept out of intermediate
signatures), the audience ([readers.md](readers.md)), and the category above. A comparison with an alternative
explains the relevant difference without implying that the alternative lacks every feature in this list.

### Using "modular" as a supporting word

Keep "modular" out of the lead description. It names a broad design quality without the problem CGP solves, and
some readers associate it with runtime dependency-injection frameworks. When it helps later in a piece, qualify it:
explicit wiring resolved at compile time, without runtime dispatch overhead.

## The frame

CGP enhances Rust's trait system rather than replacing it. A consumer trait remains an ordinary trait, can be
implemented directly, and coexists with code that does not use CGP, so adoption can begin with one component.
Explain these facts early.

CGP also composes with familiar ways of representing variation. A context may contain generics,
enums, or trait objects while selecting its providers statically, and developers choose which
variations deserve separate context types. A component marked `#[derive_dyn]` can also take its
provider from a trait object the context holds, so a choice that belongs in configuration does not
need a context type of its own. [claims.md](claims.md#the-objections-readers-bring) answers the
configuration objection.

Explain Rust's existing mechanisms fairly and sympathetically before showing what CGP adds. "A library on stable
Rust" and "adopt it one component at a time" support both accuracy and gradual adoption.

## The pitch

Follow the tag line with reassurance, a concrete example, and enough breadth for the format. The homepage and
README use a short identity block. A problem-led article can establish its problem first.

The reassurance line says how CGP fits a Rust project:

> Still ordinary Rust: a library on the stable toolchain, with provider selection resolved at compile time, adopted
> one trait at a time.

The breadth line says what else the approach supports:

> Beyond interchangeable implementations, CGP adds abstract types chosen by each context, so error and runtime
> types need not be separate parameters through every layer. It also supports extensible records and variants,
> and composable handlers.

Keep the payoff beside the mechanism: an associated type is determined by its context, so callers need not pass it
as a separate type parameter, though generics and bounds remain. The reasoning is in
[impl-side dependencies](../cgp/concepts/impl-side-dependencies.md#type-dependencies), and the
[extensible-data](../cgp/concepts/extensible-records.md) and [handler](../cgp/concepts/handlers.md) documents
explain the rest of the breadth claim.

### The pitch at three lengths

First-contact writing needs the pitch at three lengths, whatever the channel. It comes in two
versions, because readers arrive with different problems. The second also has [a form for one
application](#the-form-for-one-application). These forms use only the confident claims.
Adapt them rather than paste them.

**The overlap pitch** suits a reader who has met Rust's limits on trait implementations, such as a
library author:

- **One line:** "With CGP, two trait implementations that Rust rejects as overlapping both compile, and each type
  picks the one it uses, at compile time, on stable Rust."
- **Short post:** "Rust won't accept two blanket impls of one trait when a type like `String` matches both. With
  CGP, both implementations compile, and each type picks the one it uses, with no runtime lookup. It's a library on
  stable Rust, so you can start with one trait." Then the Quickstart link.
- **Paragraph:** the short post, followed by "Each application can choose its own implementation of the same
  trait, so a test build and a production build wire different providers behind one interface. Hypershell and
  cgp-serde are real programs built this way."

**The application pitch** suits a working developer who has never met `E0119`:

- **One line:** "With CGP, you write a Rust function once, and each application picks its error
  type, its logger, and its backends, checked at compile time."
- **Short post:** "Generic Rust code shouldn't have to pick `anyhow` or `tracing` for everyone who
  calls it. With CGP, a function calls `raise_error!` and `log_info!`, and each application chooses
  the libraries behind them. It's a library on stable Rust, so you can start with one function."
  Then the Quickstart link.
- **Paragraph:** the short post, followed by "The same idea covers your own code: a production build
  stores files in S3 and a test build in a folder, behind one method. And when the choice belongs in
  a config file, one application can pick its implementation at startup."

Where a post allows an image, show the payoff visually. Use the front page's two code windows for
the overlap pitch. Use the function beside the two applications' wiring for the application pitch.

### The form for one application

By the author's account, most users want errors and logs to work, and do not ask for a choice
between libraries. For them, show one function and one application's wiring, and leave other
libraries to one link at the end:

- **One line:** "In CGP, error handling and logging take two wiring entries: `raise_error!` and
  `log_info!` in your functions, with `anyhow` and `tracing` behind them."
- **Paragraph:** "Mark a function with `#[handle_error]` and `#[handle_log]`. Its body then raises
  errors, adds context to them, and logs, in code that reads like `anyhow` and `tracing`. The
  application names both libraries once, in its wiring."

This form belongs on the pages that teach, such as the tutorials and the Overview, where the reader
has started to use CGP. A first-contact post keeps the application pitch. `anyhow` and `tracing`
already serve a program without CGP, so this form is not a reason to adopt it.

### Default backends

Every public page uses one library for errors and one for logs, by the author's decision of
2027-01-01:

- **The default:** an example that needs a concrete error or logger uses `anyhow` and `tracing`,
  with `@cgp.core.error: UseAnyhowError` and `@cgp.core.log: LogToTracingComponents` after
  `namespace DefaultNamespace;`.
- **Other backends:** `eyre`, the standard library's boxed error, `log`, and `slog` appear only
  where the choice between them is the subject. Those places are the application pitch, *Modular
  error handling*, *Modular logging*, and the Projects pages of the backend crates. Elsewhere, one
  sentence or one link says that other backends exist.
- **The form in code:** examples write `#[handle_error]` and `#[handle_log]`. `CanRaiseError` and
  `.map_err(Self::raise_error)` appear where a page explains what the attributes write.
- **Other error types:** an example keeps its own error type where that type is the subject, such as
  an application's error enum. An example that only needs some error does not use `String`.

Each of the six backend crates gets a page of its own under Projects, so a reader who wants another
library finds it there. The pages of a project show that project's own programs, whatever libraries
these use.

## The naming rule

Name the project in full, as **Context-Generic Programming**, once in the prose of every web page, in its opening
paragraph, where it orients a reader who arrives from a search result, and link that mention to the site's
Introduction where the page does not already. Use "CGP" after that. The skill pages, which the site publishes from
the agent skill, and the published blog posts, which are dated records, are exempt, while a post not yet published
carries the name. A generated category page carries it in its `_category_.json` description.

Introduce the name beside a plain description, never alone: the name does not tell an unfamiliar reader what the
tool does, as [evidence.md](evidence.md#cgps-reception) records, so the same sentence or the one before gives it a
concrete meaning.

State the tag line whole only where a page presents the project, as the homepage and README do. Elsewhere, relate
the line's idea to what the page explains, in a short form that keeps its words:

- "CGP enables pluggable trait implementations in Rust", followed by what this page's construct does with that
  choice.
- "CGP extends Rust with pluggable trait implementations", or with the feature the page covers, as in
  "Context-Generic Programming (CGP) extends Rust with pluggable trait implementations, and namespaces keep the
  table that selects them short."

Use the short form only on a page whose subject is choosing an implementation, such as the pages on
coherence, components, and wiring. Write it into the page's own explanation. Every other page names
the project and opens on its own subject, because a page that opens on the line delays what its
reader came for. Two pages of one section never open with the same sentence. Where "pluggable" could
suggest runtime plugins, say nearby that the choice is made at compile time. One mention of the name
and one of the line's idea are enough. Neither is a keyword to repeat.

## The headline feature set

Use these features in this order on a full feature panel, each with a title and one or two sentences. The front
page shows the first four, because its reassurance line already states *Still Ordinary Rust*. A panel without that
line, such as the Overview's, shows all five.

| Feature | Public wording |
| --- | --- |
| One Interface, Many Implementations | Write interchangeable implementations of one interface and choose between them per application. Separate provider types let implementations coexist while each application makes its choice explicit. |
| Zero-Cost Abstraction | CGP resolves provider selection at compile time and uses direct calls, without a runtime container or vtable lookup. Unused providers do not require runtime instances. |
| Type-Safe Wiring | Check wiring at compile time so missing dependencies fail the build. CGP connects providers through ordinary Rust traits, without requiring runtime reflection or dynamic dispatch. |
| Abstract Over Every Dependency | Write core logic against abstract error, logging, runtime, and I/O dependencies, then let each context supply them. This supports a `no_std`-friendly core when the chosen implementations support it. |
| Still Ordinary Rust | Adopt CGP one component at a time. Providers use familiar impl syntax, implicit arguments resemble parameters, and consumer traits can still be implemented directly. |

Keep each feature's scope beside it:

- **"Per application"** makes a first-contact example concrete. A context need not represent a whole application,
  so name its actual role when introducing code, following
  [vocabulary.md](vocabulary.md#qualifying-a-context-and-a-target).
- **Type-Safe Wiring** pairs with `check_components!` or a use of the component, because a delegation entry alone
  does not check its provider's dependencies. See [check traits](../cgp/concepts/check-traits.md).
- **Zero-Cost Abstraction** describes static wiring. A component the context wires to `UseDyn` makes
  one indirect call through a vtable. A page that shows such a component says so beside it.
- **Portability** belongs in *Abstract Over Every Dependency*, for the systems programmer choosing a runtime, and
  signature simplification in the breadth line, for the maintainer whose layers repeat type parameters.
- **Feature titles** name the concrete strength. Avoid leading with "modular", "macros", or "magic", and use
  "zero-cost", "type-safe", and `no_std` only where the sentence explains the scope.
- **Dependency Injection** stays out of the general panel. Explain its benefits through checked wiring and
  abstract dependencies, and use the DI comparison where the reader's background makes it helpful.

Domain-specific benefits, such as error handling, runtime choice, trait decomposition, and
alternatives to dynamic dispatch, belong in the material the panel links. The [front page's
record](../website/pages/front-page.md#the-essay) places the panel on the page.

## Rules for every piece

These rules hold in every format:

- **Match voice to the page.** Project voice on documentation and the author's voice on the blog, as
  [voice.md](voice.md#the-layered-voice) sets out.
- **Keep claims accurate.** Verify code, keep each claim's scope, and represent alternatives fairly.
- **Protect readers' identities.** Summarize reactions to CGP without linking threads or quoting identifiable
  commenters, under the [public-repository rule](../AGENTS.md#a-public-repository).
- **Explain example shapes.** Identify the context and target, especially when they change, with
  [the qualifiers](vocabulary.md#qualifying-a-context-and-a-target).
- **Reuse established examples.** Prefer the [canonical examples](voice.md#canonical-examples-diagrams-and-diffs)
  before introducing another domain.
- **Use the words the vocabulary sets.** [vocabulary.md](vocabulary.md#words-and-framings-to-avoid) lists what to
  avoid and what to write instead.

## Checking a draft

Read the draft in this order:

1. **Reason to continue:** does the opening give the intended reader a reason to keep reading, with a concrete
   result rather than a list of rebuttals?
2. **Specificity:** does it sound like the author or the project, with concrete claims instead of generic praise?
3. **Downsides:** does it leave out every general downside, and state a limit only where [the
   test](#when-a-downside-is-directly-related) or the surface's row allows one?
4. **Restraint:** can an intensifier go without losing meaning, evidence, or uncertainty?
5. **Voice:** does the voice match the page, including its documented exceptions?

Then run the checks of point-first-writing's natural style, which every public page uses.

## Keeping it in sync

This document owns the settled wording. Change it here and in the pages and guides that quote it in
the same edit: the [front page's record](../website/pages/front-page.md), the [SEO
strategy](../website/seo.md#the-tag-line-and-the-features), and the [site
records](../website/pages/README.md). Check technical claims against the source under the
[synchronization rule](../AGENTS.md#the-synchronization-rule).
