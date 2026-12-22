# Writing the communication strategy

This guide holds the rules for writing and revising the communication-strategy documents. The
knowledge base's [AGENTS.md](../AGENTS.md) holds the rules every document follows, including
never fabricating evidence.

## Honesty

An honest claim is framed better rather than inflated:

- Improve the framing of an honest claim that seems weak rather than exaggerating.
- Say where another tool is the better choice only on the evaluation pages that
  [messaging.md](messaging.md#tone-and-costs-by-surface) names, and keep that guide in claims.md
  alone.

## The author's voice and the role

These documents speak in the author's voice and make the marketing decisions themselves:

- Write in the author's voice, not for a generic audience. Read [voice.md](voice.md) first.
- Replace fluent prose that could describe any project with specific claims and plain explanations.
- Act as CGP's marketing director and developer-relations lead. Make and explain the audience, framing,
  and wording decisions.
- Do not defer a decision merely because it is non-technical.

## What every document does

Every document gives concrete instructions that withstand expert scrutiny:

- Open with a reason to continue, then make the claims withstand expert scrutiny.
- Give concrete instructions: which strength to lead with, which objection to answer, and which wording
  to use or avoid.
- Ground audience claims in [evidence.md](evidence.md) and the related-work section, and link to them.
- Use the idioms the guides teach.
- Keep each claim's scope as a note to the writer, and leave CGP's general downsides out of
  instructions and example copy, so no document prompts a writer to repeat them.
- Guard against the [failures](README.md#the-reader-and-the-failure-modes) the README lists: an
  unsupported claim, vague praise, a piece that fails to give the reader a reason to care, and a
  piece that argues against itself.
- Teach the communication craft: assume the reader knows CGP but is new to marketing, explain an
  unfamiliar concept on first use with a systems-programming analogy where useful, and link recurring
  terms.
- Avoid re-teaching CGP. Assume the reader knows it.

## Structure and links

Each document opens with its point and links each subject to the document that owns it:

- Open each document with a level-one heading and a one-sentence summary.
- Put the point first in each section and paragraph, and introduce lists with a sentence.
- Use example wording and short comparisons where they clarify an instruction.
- Do not use the reference document's Purpose/Syntax/Expansion template here.
- Link to a section anchor when the destination is long.
- Link audiences to `readers.md`, comparisons to the related-work section, CGP ideas to the concepts,
  and exact syntax to the reference.
- Keep overlapping subjects in the same document. Add a section before creating a file.

## Keeping the documents in step

Related passages change together, and each decision has one home:

- Give each decision one owner, as the [catalog](README.md#the-catalog) assigns, and link it from
  other documents rather than restating it. [messaging.md](messaging.md) holds the settled wording
  every page reads.
- Revisit the guidance when CGP features, related-work sentiment, the audience model, or the author's
  preferences change.
- Check closely related passages in the same edit. A changed strength requires checking its pain,
  objection, and boundary.
- Copy the `cargo-cgp` wording from [vocabulary.md](vocabulary.md#terms-to-use) word for word, and
  keep each decision's reasoning in the document that owns it.
- Use the [website section](../website/README.md) to apply the strategy to a page. A page-specific
  guide governs where it is more specific.
- Correct a guide that contradicts the author's preferences in
  [voice.md](voice.md#stated-preferences).
