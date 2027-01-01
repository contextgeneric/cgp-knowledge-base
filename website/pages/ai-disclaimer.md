# AI disclaimer

The disclaimer states how the project uses AI, part by part, from the most agent-written to the
least, and who is responsible.

- **URL:** <https://contextgeneric.dev/docs/ai/disclaimer>
- **Source:** [docs/ai/disclaimer.md](https://github.com/contextgeneric/contextgeneric.dev/blob/main/docs/ai/disclaimer.md)
- **Written from:** [ai-disclosure.md](../../communication-strategy/ai-disclosure.md), which owns
  the policy, the four levels, and the wording rules
- **Status:** Current
- **How it was made:** written by an agent, level one of the four it describes. The author has read
  the page in full, and its footer records agent authorship without claiming that review.

## The page's job

The page helps a reader assess each part of the project. It has these parts, in this order:

- **The opening:** the linked full name with a plain description, AI's roles, and the author's
  ownership of the design. It leaves out the tag line, since the page is about how the project is
  made.
- **Why the levels differ:** the policy's two questions, whether the work enters a user's program
  and whether it can be checked against an existing source. The criteria decide who writes a part,
  and do not make it correct.
- **One section per level, from the most agent-written to the least,** so the page explains the
  substantial use before its limits. Each covers the scope, the division of work, its reason, and
  the limits of review. Documentation is the longest, because its trustworthiness rests on a
  process, and it links the [process page](knowledge-base.md) for the full account.
- **Contributions from others:** a summary of the policy, with a link to the [contributing
  page](knowledge-base.md).
- **Responsibility:** one sentence in the author's own voice, and where to report an error.

## What to keep

- **The review claim stays uneven.** "Everything is reviewed" would be a false public claim. Take
  the list of pages the author reads from the [authorship
  rule](../../communication-strategy/ai-disclosure.md#authorship-and-review-claims) without
  paraphrasing it, the clause on the comparison pages included.
- **The library section separates the design from the implementation,** because the `cgp`
  repository's commit records would disprove a blunter claim.
- **The section headings stay as worded.** Every provenance note links one, such as
  `#documentation-and-reference-pages`, and the anchors come from the heading text.
- **The page describes CGP's own practice.** It holds no defence of AI, no comparison with other
  projects, and no claim that the process does better work than a person would.
- **The page links the knowledge base's repository and its issue tracker,** and no path inside it.
- **The tooling section closes on the canonical [`cargo cgp check`
  qualification](../../communication-strategy/vocabulary.md#terms-to-use).**

## Checks

- **Compare the page with the policy** when the review arrangement changes, when a part of the
  project starts or stops being agent-written, or when a stated limit stops being true. The page can
  become false while it still reads well.

## What is owed

- **The core library.** The page, and the index of the AI section, say that the author writes the
  library almost entirely by hand. They take the policy's present wording, that AI agents assist
  with the implementation.
- **The commit records.** The page says that commits name the model in `Co-Authored-By` trailers.
  Newer commits open with a model marker instead, as
  [ai-disclosure.md](../../communication-strategy/ai-disclosure.md#the-core-library) says.
