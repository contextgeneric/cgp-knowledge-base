# The knowledge-base pages

The knowledge-base pages explain this public base to a person: what it is, how CGP's documentation
is written from it, and how to direct an agent to use it.

- **URL:** <https://contextgeneric.dev/docs/ai/knowledge-base/>
- **Source:** [docs/ai/knowledge-base/](https://github.com/contextgeneric/contextgeneric.dev/tree/main/docs/ai/knowledge-base)
- **Written from:** [the base's README](../../README.md) and [AGENTS.md](../../AGENTS.md) for what
  the base is,
  [ai-disclosure.md](../../communication-strategy/ai-disclosure.md#the-knowledge-base-behind-the-first-level)
  for every claim about the process and for the contribution policy, and the member repositories'
  `AGENTS.md` files for the workflows
- **Status:** Current
- **How it was made:** all four pages were written by an agent, level one of the four in
  [ai-disclosure.md](../../communication-strategy/ai-disclosure.md)

## The pages' job

The section holds four pages, ordered by what the reader is doing: orienting, deciding whether to
trust the process, then acting on it. The process page is a **fact about the project**, for a reader
who [doubts agent-written
documentation](../../communication-strategy/readers.md#the-reader-who-doubts-agent-written-documentation).
The two how-to pages are **features**, for a reader who directs an agent. A page that mixes them
reads as a sales pitch for the process, or as a disclosure written to sell.

- **The index** (`index.md`) says what the base is, who writes it, and for whom. It gives a one-line
  map of the top-level sections, named in prose rather than linked, and the order of authority: the
  source code, then the base, then the skill and the pages derived from it. A section of its own
  says that the checks can miss errors, that a report moves the base toward full accuracy, and where
  to file one. It ends by routing by question.
- **How CGP's Documentation Is Written** (`how-cgp-is-documented.md`) starts from the mechanism: an
  agent reading macro source sees token manipulation, and one prompted without a written record
  falls back on training that shows syntax the library no longer accepts. It traces
  `#[cgp_component]` through the views that must agree, so a reader can check the claim, says who
  directs the work, links the [disclaimer](ai-disclaimer.md) for who reviews what, and ends on the
  limits.
- **Using the Knowledge Base with Your Agent** (`using-it-with-your-agent.md`) says when the skill
  is enough and when the base is needed, for auditing the library's source and for reviewing what
  the macros add to a project. It gives access, the instructions to include in a prompt with the
  section that owns each kind of question, the context cost of reading, and what the reader still
  does.
- **Contributing to CGP with an Agent** (`contributing-with-an-agent.md`) gives the contribution
  policy, how to report a problem before any setup, the local layout of the repositories, the
  `AGENTS.md` files that bind the agent and their shared documentation obligation, the skills the
  rules name, and the established workflows. It is the site's only guide to contributing code.

### The how-to pages

The two how-to pages, and the [skill's installation page](skill-installation.md), serve a reader who
knows the goal and needs the steps:

- **Title the page by the goal,** and say in the first paragraph who it is for and what it assumes.
- **Give steps in the order they are taken, for any harness.** Name files by path and say "load the
  CGP skill" rather than one harness's command.
- **Explain only what a step needs,** and link the process page or the Concepts for the reasoning.
- **State a cost where the reader pays it.** Reading the base consumes an agent's context,
  `summary.md` most of all, so say so beside the step and give the narrower route.
- **Never promise an outcome.** A page says what the base gives an agent, and that the reader
  reviews what the agent produces.

## What to keep

- **The pages carry no prompt templates,** by the author's decision, until each one has been tested
  enough to recommend. They describe in prose what a prompt should contain.
- **The links stay within [the exception to the one-way
  rule](https://github.com/contextgeneric/contextgeneric.dev/blob/main/AGENTS.md#links):** the
  repository, its issue tracker, and its four top-level entry files. A section is named by its
  directory, as an instruction to pass to an agent.
- **The pages leave out the tag line,** since they are about how CGP is documented.
- **The process claims keep their limits,** as
  [ai-disclosure.md](../../communication-strategy/ai-disclosure.md#the-knowledge-base-behind-the-first-level)
  words them. The process makes errors checkable and correctable. It does not make output correct,
  or better than a person's.
- **The process page describes no other project's use of AI and no public attitude to it,** which
  [evidence.md](../../communication-strategy/evidence.md) does not record.
- **The policy gains no requirement it does not contain,** such as a trailer or an attestation.
- **The document count stays vague,** as "several hundred documents", which remains true.
- **Pages that link here do so in one line beside the reader's task:** the skill index, the
  [Contribute page](contribute.md), and the disclaimer.

## Checks

- **Compare each process claim with ai-disclosure.md,** and each file, directory, or rule the pages
  name with the repository that holds it.
- **Check every link against the exception above.**
- **Read the process page beside a how-to page,** and confirm that neither has taken on the other's
  job.
- **Search for "slop", "hallucinat", "guarantee", "ensures", and "AI-native",** and justify or
  remove each match.
- **Test a prompt template before adding it.** Run it in fresh sessions against the current base, on
  more than one agent if the page calls it harness-neutral, and record each run here. A run shows
  that the instructions can be followed, not how a [person new to CGP
  fares](../../communication-strategy/readers.md#keeping-the-model-observed).
- **Revisit the pages when the base changes:** a top-level section or an entry file, a path the
  using page names, the process or its review arrangement, or the contribution policy.

## What is owed

- The process page says that agents read `summary.md` before a task, which a website task no longer
  does.
- The process page and the index say that every kind of website page has a writing guide. A page
  that is the only one of its kind has a specification in its record instead.
- The contributing page's list of `AGENTS.md` files leaves out `cgp-crates`.
