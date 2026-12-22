# Resources

Resources is the section for material about CGP beyond the documentation, and for the places where
people discuss it, with one subpage per kind.

- **URL:** <https://contextgeneric.dev/docs/resources>, with the subpages
  <https://contextgeneric.dev/docs/resources/videos> and
  <https://contextgeneric.dev/docs/resources/community>
- **Source:** [docs/resources/](https://github.com/contextgeneric/contextgeneric.dev/tree/main/docs/resources)
- **Written from:** the [RustLab talk's record](../blog/rustlab-2025-coherence.md), for the line
  that describes the talk
- **Status:** Current
- **How it was made:** written by an agent, level one of the four in
  [ai-disclosure.md](../../communication-strategy/ai-disclosure.md). The author keeps the section
  for material beyond the documentation, and asked for a subpage per kind.

## The page's job

The section follows the [orientation guide](../writing-guides/orientation.md), and has three pages:

- **The index** gives each kind of resource a section of its own, which says what it holds and links
  where it lives. One section links `cgp`'s [docs.rs](https://docs.rs/cgp) entry, the only link to
  it on the site, and names the Reference as the fuller account of each construct. A last section
  says that more kinds will be added.
- **Videos** gives each talk its title as a heading, a player scaled to the column, a line on what
  it covers, and its transcript post where one exists.
- **Community** is the one page that lists every channel. It gives each discussion channel with the
  kind of conversation it suits, then the ways to follow CGP's news: Bluesky, the blog, the
  newsletter, and the feed.

## What to keep

- **Give each new kind of resource its own subpage,** so its URL stays stable, and a section on the
  index in the same change.
- **List a new channel on *Community* and in the footer only.** Contribute and the Introduction link
  the page instead of repeating the list.
- **Leave out crates, tools, and projects,** which other sections cover, and the CGP Patterns book
  and the Hermes SDK, which are [legacy
  resources](https://github.com/contextgeneric/contextgeneric.dev/blob/main/AGENTS.md#legacy-resources).
- **Make no claim about the community's size.**
- **Write the player's `style` as a plain HTML attribute.** The pages are CommonMark, which drops a
  JSX style object.
