# Installing the CGP Skill

*Installing the CGP Skill* tells a reader how to install and update the `/cgp` skill in the agent
they use.

- **URL:** <https://contextgeneric.dev/docs/ai/skills/installation>
- **Source:** [docs/ai/skills/installation.md](https://github.com/contextgeneric/contextgeneric.dev/blob/main/docs/ai/skills/installation.md)
- **Written from:** the [`cgp-skills` README](https://github.com/contextgeneric/cgp-skills/blob/main/README.md),
  and each tool's help, documentation, or source
- **Status:** Current
- **How it was made:** written by an agent, level one of the four in
  [ai-disclosure.md](../../communication-strategy/ai-disclosure.md), following the [how-to
  rules](knowledge-base.md#the-how-to-pages)

## What to keep

- **The general route comes first,** as the author asked: give the agent the repository's URL and
  ask it to install the skill. It warns that the harness may ask for approval.
- **Every route takes `main`,** and none names a tag, as `cgp-skills`' `AGENTS.md` requires.
- **The page tells the reader to choose one route per agent,** because a plugin beside a copy loads
  the skill twice.
- **It says to copy the skill's directory, not link it.** Codex names a linked skill `cgp:cgp`.
- **It keeps the warning to review what the agent writes,** and promises no removed cost, as [the
  skill's placement](../../communication-strategy/claims.md#the-agent-skill) asks.

## Checks

- **Change a route here and in the `cgp-skills` README together.**
- **Test a changed route from a scratch project or home.** The copy for Claude Code, Codex,
  OpenCode, and Pi, `npx skills`, `gh skill`, both plugins, and Pi's package were each seen to load
  one skill. The ask-your-agent request reached the approval step in Claude Code and Codex.

## What is owed

- **The Cursor, GitHub Copilot, and Gemini CLI sections and the `$skill-installer` route are
  untested,** and rest on documentation alone.
