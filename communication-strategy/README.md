# CGP Communication Strategy

This section guides public writing about CGP: what to lead with, how enthusiastic or objective to be on each
surface, how to explain unfamiliar ideas, and how to keep the author's voice.

Use it for landing pages, tutorials, READMEs, blog posts, talks, and social posts. Every public-facing document
follows it. The technical sections explain how CGP works, and this section helps writers present it to a particular
reader. Read [writing-guide.md](writing-guide.md) for the authoring rules.

## The reader and the failure modes

These documents serve agents and human CGP advocates who know the technology but are new to marketing, public
communication, and developer relations. They explain that craft in plain language, because technical expertise
alone does not tell a writer what an unfamiliar reader needs to hear.

The guidance prevents these failures:

- **An unsupported claim,** which damages trust.
- **Fluent prose full of vague praise,** which loses the author's voice.
- **A piece that fails to give the reader a reason to care,** which readers see and pass over. The
  website's [search data](../website/seo-findings.md) shows this one: the site is shown in results
  more than it is chosen.
- **A piece that argues against itself,** by repeating that CGP is not always needed, or young, or
  hard to learn, where the reader did not ask.
  [messaging.md](messaging.md#when-a-downside-is-directly-related) says when a downside belongs.

The author's stated preferences in [voice.md](voice.md#stated-preferences) govern the rest of the section.

## What this section is not

Publication planning, channel choices, and campaign records belong outside this repository. This section records
standing guidance about attention and framing, not schedules, channel assignments, or campaign results.

Specific reactions to CGP are summarized without identifying the people who made them.
[evidence.md](evidence.md) records recurring objections and unsuccessful framings without linking threads or
quoting identifiable readers, under the rule for a [public repository](../AGENTS.md#a-public-repository). Published
work that is not itself a reaction to CGP remains citable.

## Principles from the craft

Write from the reader's current knowledge. The **curse of knowledge**, the difficulty experts have seeing what an
unfamiliar reader still needs, leads them to introduce an elegant mechanism before the problem it solves.
**Positioning**, placing a tool among concepts the reader already knows, such as dependency injection or macros,
lets an opening state the benefit and the relevant difference.

A first-contact opening gives one intended reader a reason to continue: the payoff, shown through a
real example or a before-and-after. Consistent words across pieces let readers connect what they
learn, and a long piece says what it covers before giving the subject its depth. Trust comes from
accurate claims and useful help: show what CGP does, keep each claim's scope, represent alternatives
fairly, and weigh the full costs on the few pages whose readers are deciding.

## The catalog

Read [messaging.md](messaging.md) and [voice.md](voice.md) before drafting a new piece, a rewrite,
or a new claim, then the sections of the others that the piece needs. A smaller change to a website
page reads less, as [the reading levels](../website/writing-guides/README.md#before-writing-a-page)
give. Each subject has one owning document:

- [Messaging](messaging.md): the tone for each surface, when a downside belongs, the confident
  claims, the tag line and frame, the pitch in two versions at three lengths, the default error
  and logging backends, the naming rule, the headline features, and the checks before publishing.
- [Voice](voice.md): what holds across the author's posts, his stated preferences, the project and
  author voices, enthusiasm and its limits, the register, the reader simulation, and the canonical
  examples.
- [Claims](claims.md): the problems CGP removes, the strengths with their scope, one answer per objection, the agent
  skill, and the full decision guide for when not to use CGP.
- [Readers](readers.md): audience profiles, the pains each brings, analogies for each prior model, comprehension
  barriers, and ways to test the model.
- [Formats](formats.md): guidance for launch posts, deep dives, READMEs, talks, social posts, and comparisons,
  with titles, calls to action, the conversion ladder, and model drafts.
- [Vocabulary](vocabulary.md): CGP terms, the context and target qualifiers, and the words to avoid. It resolves
  wording disagreements and feeds the public glossary.
- [Evidence](evidence.md): survey findings, relevant discussions, summarized CGP reception, search demand, what the
  project watches, and dated sources.
- [AI disclosure](ai-disclosure.md): how to describe AI's role in documentation, revisions, tooling, tests, and the
  core library, the review limits, and the website's provenance notes.

## Applying the guidance

The [website section](../website/README.md) turns this strategy into page-specific guidance and
records of published work. Start with its [writing guides](../website/writing-guides/README.md) when
drafting for the site. The [front page's record](../website/pages/front-page.md), the [tutorial
guide](../website/writing-guides/tutorial.md), and the [comparison
guide](../website/writing-guides/related-work.md) own those formats' detailed requirements.

Published pages also test whether the guidance fits the author's work. The
[RustLab transcript](../website/blog/rustlab-2025-coherence.md) is a delivered talk to learn from, the
[tutorial records](../website/tutorials/README.md) document teaching approaches, and the
[blog catalog](../website/blog/README.md) records the published corpus. Ground claims about what works in examples
and reception, keeping publication distinct from evidence of success.

## Relationship to related work

Read [related-work](../related-work/README.md) alongside this section when preparing a comparison. Those documents
explain an external idea faithfully, record what its users value or dislike, and compare it with CGP. This section
turns those findings into guidance for an audience.
