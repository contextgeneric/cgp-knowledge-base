# Website blog posts

This directory records the posts on the [CGP blog](https://contextgeneric.dev/blog): how each has
drifted from current CGP, what is worth reusing, and which documents own its material now. The
website's
[AGENTS.md](https://github.com/contextgeneric/contextgeneric.dev/blob/main/AGENTS.md#blog-posts)
holds the rules for posts, the ban on rewriting a published one included.

The blog is the site's most-read writing and its least current. The posts' ideas last longer than
their code, and several are the only prose on the questions they work through. Read a post's record
before quoting it.

## The catalog

In publication order, oldest first, which is roughly the order of increasing reliability:

- [Announcing Context-Generic Programming](early-preview-announcement.md): 2024-12-19, *historical*.
  The launch post, with CGP's origin and a plan for 2025.
- [The release posts from v0.3.0 to v0.7.0](cgp-release-posts.md): 2025-01-09 to 2026-02-28,
  *historical*. Seven posts in one record.
- [Hypershell: a type-level DSL for shell-scripting](hypershell-release.md): 2025-06-14,
  *historical*. The longest post, on a DSL whose programs are types.
- [The extensible data types series](extensible-datatypes.md): 2025-07-07 to 2025-07-30,
  *historical*. Four posts in one record.
- [Announcing cgp-serde](cgp-serde-release.md): 2025-11-03, *historical*. Serde's traits as CGP
  components.
- [A new website, and why we moved from Zola to Docusaurus](new-website.md): 2026-02-21, *current*.
  The site itself, and the project's use of LLM assistance.
- [RustLab 2025: how to stop fighting with coherence](rustlab-2025-coherence.md): 2026-03-07,
  *historical*. The transcript of CGP's first conference talk.
- [CGP v0.8.0: cargo-cgp, new documentation, and namespaces](v0-8-0-release.md): 2026-11-18,
  *historical*.
- [Try incoherent traits on stable Rust today with CGP](incoherent-rust-today.md): 2026-11-29,
  *current*. The one post for the language-design reader.

## Drafts that live on branches

A draft substantial enough to finish gets a record here as soon as it exists, with its branch named,
so the catalog inventories all of CGP's writing; a draft on a feature branch is invisible to anyone
reading `main`.

None of the website's branches holds a draft at present.

The `rustlab-presentation` branch carries the RustLab transcript's slide assets rather than a post;
[site.md](../site.md#branches) records it.

## Reading the drift at a glance

These changes account for most of the staleness, and a record names the ones that affect its post.
Each is dated by the release that made it, so a post published earlier shows the old form.

- **`#[cgp_impl]` replaced the inside-out provider form** (v0.6.0, October 2025). Earlier posts
  write `impl<Context> Greeter<Context> for GreetHello` with `#[cgp_new_provider]`; the current form
  is `#[cgp_impl(new GreetHello)] impl Greeter`, per
  [writing-providers](../../cgp/guides/writing-providers.md).
- **`#[cgp_context]` and `HasCgpProvider` are gone** (`HasCgpProvider` removed in v0.6.0;
  `#[cgp_context]` deprecated in v0.6.0 and removed in v0.7.0). Contexts carry their own wiring
  table, so every `#[cgp_context]` and `{Context}Components` struct in an older post is dead syntax.
- **The `Async` trait and `HasAsyncErrorType` were removed** (v0.5.0, October 2025), replaced by the
  `Send`-recovery proxy trait pattern in [send-bounds](../../cgp/concepts/send-bounds.md).
- **`UseDelegate` tables are the legacy dispatch form** (v0.8.0), superseded by the `open`
  statement, per [dispatching-per-type](../../cgp/guides/dispatching-per-type.md). They still work.
- **Presets were replaced by namespaces** (v0.8.0). `cgp_preset!`, `#[cgp::re_export_imports]`,
  `#[cgp_inherit]`, and `#[wrap_provider]` no longer exist; the mechanism is
  [namespaces](../../cgp/concepts/namespaces.md) via
  [`cgp_namespace!`](../../cgp/reference/macros/cgp_namespace.md).
- **Implicit arguments and attribute-based dependencies arrived late** (v0.7.0, February 2026).
  Earlier posts write `where Self: Trait` bounds and read fields through getter traits, where the
  idiom is [`#[uses]`](../../cgp/reference/attributes/uses.md) and
  [`#[implicit]`](../../cgp/reference/attributes/implicit.md).

What each *release* shipped, and how much survives, is in [releases/](../../releases/README.md), one
document per tag with the removal ledger; read a release document beside its post's record when the
post's claims need checking. [v0.1.0](../../releases/v0-1-0.md) and
[v0.3.1](../../releases/v0-3-1.md) have no post.

## Publication conventions

These hold for every post; [the release-announcement
guide](../writing-guides/release-announcement.md) adds a release post's own.

- **File:** `blog/<date>-<name>.md`, or a directory with an `index.md` when the post carries images.
- **Front matter:** `authors: [soares]` (defined in
  [blog/authors.yml](https://github.com/contextgeneric/contextgeneric.dev/blob/main/blog/authors.yml));
  one or more tags from the fixed set in
  [blog/tags.yml](https://github.com/contextgeneric/contextgeneric.dev/blob/main/blog/tags.yml)
  (`release`, `deepdive`, `walkthrough`); an explicit `slug`; and a written `description`.
- **Excerpt:** a `<!--truncate-->` marker separates it from the body; Docusaurus warns on a post
  without one. On the post's page, the newsletter's subscribe panel takes the marker's place.
- **Substack copy:** once a post's copy is on Substack, a `substack` field with the copy's URL,
  which the subscribe panel links. Adding it to a published post changes none of its text, as the
  website's
  [AGENTS.md](https://github.com/contextgeneric/contextgeneric.dev/blob/main/AGENTS.md#blog-posts)
  allows.

Always set the `slug` on a new post, and never change a published one. Without a slug, Docusaurus
publishes under a dated path: the [new-website post](new-website.md) is the one post in that state,
at `/blog/2026/02/21/new-website`. Leave it, because moving a live URL breaks every inbound link.

Match a new release slug to its neighbours. Posts through v0.6.1 use dashed versions
(`v0-6-1-release`); v0.7.0 and v0.8.0 use dotted ones (`v0.7.0-release`). The announcement bar in
`docusaurus.config.ts` hardcodes one of these URLs.

Every post carries a `description`, and adding one to a published post is not rewriting it: it
changes no sentence, URL, or snippet, so the dated-artifact rule does not reach it. Add one
deliberately, because Docusaurus puts it in `rss.xml` and `atom.xml` in place of the excerpt, so a
subscriber's reader may show the new summary for a post it already holds; the rendered index still
shows the excerpt. Without one, Docusaurus derives a description from the opening paragraph, which a
search result cuts mid-clause and which loses the backticks around identifiers.

A description follows these rules:

- **Self-dating:** name the version or the moment, so a description of a removed construct reads as
  a record: *"CGP v0.4.0, the release that made CGP debuggable"*, not *"how to debug CGP"*.
- **No backticks:** the meta tag is plain text, and a stripped backtick runs identifiers together.
- **Length and the rest:** the
  [title and description rules](../seo.md#titles-and-descriptions).
