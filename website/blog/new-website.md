# CGP has a new website, and why we moved from Zola to Docusaurus

The only post about the site itself: the move from Zola to Docusaurus, the decision to keep the
installation stock, and the project's use of LLM assistance, the closest thing to a stated policy
for how the website is built.

- **URL**: <https://contextgeneric.dev/blog/2026/02/21/new-website>, a *dated* URL, because the
  post sets no explicit `slug`; every other published post has one
- **Source**: [blog/2026-02-21-new-website.md](https://github.com/contextgeneric/contextgeneric.dev/blob/main/blog/2026-02-21-new-website.md)
- **Published**: 21 February 2026, tagged `release`
- **Status**: Current

## What it covers

- **Leaving Zola, for practical reasons:** no built-in page discovery for a sidebar, so navigation
  was hand-maintained; restyling meant forking a theme; and both took time from Rust and
  documentation.
- **Docusaurus kept stock:** chosen for `npx create-docusaurus`'s out-of-the-box experience, with an
  explicit commitment to a custom front page and a CSS colour change, no plugins, and no React or
  JSX beyond the landing page.
- **Rust site generators:** the gap is talent rather than technology, since most frontend expertise
  is in the JavaScript ecosystem and Docusaurus is funded where Zola is volunteer-maintained; CGP
  powering such a tool one day is placed out of scope.
- **LLM assistance, the substantive section:** the front page's design, text, and images, and the
  colour theme, were largely produced with Claude Haiku and Gemini, and the site was built in three
  days, which the author attributes to no communication latency rather than raw speed. A
  professional designer would do better, but the author was the designer before, so it is an
  improvement, and a human designer is welcome if the project grows. The site's prose, this post
  included, is LLM-reviewed.
- **The close:** a preview of v0.7.0 and implicit parameters.

## How it relates to the knowledge base

- **Site policy:** the source of most of what [site.md](../site.md#how-the-site-is-built) records;
  read it before proposing a change to how the site is built. "No plugins, no React" is a stated
  decision, so an agent adding site machinery works against it and says so to the user.
- **AI disclosure:** the post is the model of register that
  [ai-disclosure.md](../../communication-strategy/ai-disclosure.md#why-disclosure-needs-a-policy)
  cites, and it discloses only the pages that existed when it was published.

## Where it diverges

Nothing in it is stale. The site has gained most of its sections, a rebuilt front page, and a new
theme since, and departs from the stock installation in the ways
[site.md](../site.md#how-the-site-is-built) lists.

## Maintaining it

Leave it alone; it is accurate about its own moment. A change to how the site is built, such as a
plugin or another migration, belongs in a new post and in
[site.md](../site.md#how-the-site-is-built).
