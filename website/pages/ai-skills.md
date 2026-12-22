# AI skills

The AI skills pages publish CGP's agent skills: an index, an [installation
page](skill-installation.md), and one directory per skill, today the `/cgp` skill.

- **URL:** <https://contextgeneric.dev/docs/ai/skills/>
- **Source:** [docs/ai/skills/](https://github.com/contextgeneric/contextgeneric.dev/tree/main/docs/ai/skills)
- **Written from:** [`cgp-skills`](https://github.com/contextgeneric/cgp-skills), whose skill the site
  publishes unedited
- **Status:** Current
- **How it was made:** an agent wrote the index, level one of the four in
  [ai-disclosure.md](../../communication-strategy/ai-disclosure.md)

## What to keep

- **The skill's pages are symlinks, not copies.** `cgp-skills` is a submodule at the repository's
  root. Under `docs/ai/skills/cgp/`, `SKILL.md` and each file of `references/` link into it, so the
  site serves the skill's own bytes at a pinned revision.
  [site.md](../site.md#how-the-site-is-built) gives the build settings this needs.
- **Correct the skill in `cgp-skills`,** never here, and leave the submodule pointer to the author.
  A snapshot that lags is not a defect.
- **The skill's links into the knowledge base stay.** Nobody writes these pages by hand, so they are
  the bounded exception to the [link rules](https://github.com/contextgeneric/contextgeneric.dev/blob/main/AGENTS.md#links).
- **A skill file has one `#` title.** Docusaurus anchors only `h2` and `h3`, so a second title loses
  its sections' anchors. Count the titles outside code fences, where a shell comment also starts
  with `#`.
- **The index holds no skill content.** It says that the skill does not make code correct, sends a
  learner to the tutorials, and sends a question that outgrows the skill to the [using
  page](knowledge-base.md).
- **The old address `/docs/ai/skills/references/modularity-hierarchy` redirects** through a static
  page.

## Checks

- **Add a symlink for each new file** in `cgp/references/`, because the site publishes named files.
  A new skill gets a directory beside `cgp/`, with its symlinks and a `_category_.json`, and a
  section on the index.
