# Disclosing how AI is used in CGP

Describe AI's role in each part of CGP accurately, including who writes, who reviews, and what the
review covers.

## Why disclosure needs a policy

CGP must disclose its substantial use of AI. Agent-written documentation, the [public knowledge
base](https://github.com/contextgeneric/cgp-knowledge-base), and the model marker that opens each
agent-written commit message make that use visible. A disclosure should give readers an accurate
account without making them reconstruct it from repository history. The [honesty
rule](../AGENTS.md#a-public-repository) applies to process as well as technical claims.

The author's own writing provides the model for disclosure. The
[new-website post](../website/blog/new-website.md) describes LLM assistance with the site's design,
images, colour theme, and prose, and acknowledges that a professional designer could do better. Use
the same plain register while distinguishing the different arrangements across the project.

Avoid exaggerating either AI's contribution or human oversight. State what happened and its limits,
without apology or promotional language. A reassuring claim about review is still false if that
review did not happen.

## The principle that organizes the levels

The project allows more agent authorship where work can be checked against an established source and
less where it defines the library users compile into their programs. Explain this principle before
describing the levels, so readers understand the division of work.

Assess each artifact through these questions:

- **Does it become part of a user's program?** Library code becomes a dependency users must trust. A
  tool runs on their project and can be replaced without changing the program's implementation.
- **Can it be checked against an established source?** Documentation can be compared with code,
  tests can exercise the library, and tool output can be compared with fixtures. Designing an
  interface requires the author's judgment about what it should do; checking an implementation
  against that design answers a different question.

These criteria explain the range from agent-written documentation to a core library whose design is
the author's own.

## The four levels

### Agent-written documentation and articles

Agents write the reference, concepts, guides, error catalog, and website pages derived from them.
Describe the process that governs this work so readers can assess it.

The knowledge base is written first and must agree with the source code. Agents check claims about
syntax, generated identifiers, and macro expansions against the implementation, tests, and expansion
snapshots. The source takes priority over the documentation and the skill. Changes to behavior must
include matching documentation changes, under the
[synchronization rule](../AGENTS.md#the-synchronization-rule).

The public repository exposes the process for inspection. Readers can consult the authoring rules,
document catalog, and commit history, including the model markers that identify agent-written
commits. This record helps explain how a page was produced.

The author directs the work and remains accountable for publication. He sets the rules, chooses what
gets written, and reads the pages that carry the argument. He does not read every line of every
ported reference page. Disclosures must preserve that limit; see
[the review requirements](#authorship-and-review-claims).

### Revision of human-written drafts

The author writes the drafts of blog posts and of some tutorials, and agents revise them against the
knowledge base. He supplies the argument, priorities, concessions, and voice. Agents improve the
prose and check code and claims. The other tutorials are agent-written, as [the first
level](#agent-written-documentation-and-articles) describes. The provenance line of each tutorial
says which arrangement applies.

State this order explicitly. "AI-assisted" alone does not distinguish an author's draft revised by
an agent from an agent-written reference page. The provenance note must describe the arrangement
that actually applies to the page.

### Code that users never import

`cargo-cgp` is mostly agent-written, and the CGP test suite is largely agent-maintained. These
artifacts run on a project or test the library without becoming part of the user's compiled program.
Their results can be checked against fixtures and the library's behavior.

Tests and snapshots make this work easier to verify, but still require judgment about expected
results and coverage. Describe the checks without claiming that tests verify themselves.

Agents also make broad, repetitive coverage practical. Exercising a proc-macro's accepted syntax
forms is valuable work that the author has limited time to complete by hand. This is the reason for
using agents extensively in the test suite.

### The core library

The author designs every CGP construct and interface, and AI agents assist with the implementation.
This is the code users import, so the disclosure must distinguish design ownership from
implementation assistance.

The assistance covers the implementation, correctness checks, and quality review. The author sets
the design and directs and reviews the work. Say both: he decides what CGP's constructs mean, and
agents help implement them.

Do not claim that the library is written by hand. The `cgp` history records the assistance, in
`Co-Authored-By` trailers on older commits and a model marker on newer ones. Those records are
useful disclosure, but a trailer or marker alone does not distinguish design from implementation or
establish how much review occurred. Describe those responsibilities directly.

## The knowledge base behind the first level

The first level rests on a process rather than on a person, so the process is the claim a reader has
to assess. This section owns the claims about it. The disclosure page states them briefly, and the
website's [methodology page](../website/pages/knowledge-base.md) develops them; both take
their wording from here, so the two cannot drift apart.

The claims the project can make, and their limits, are these:

- **Knowledge is written down before it is used.** Agents write each construct's semantics, the
  macro internals, the error classes, and the worked examples into the public base once, and later
  agents read the result rather than reconstruct it from the macro source or recall it from
  training. An agent prompted once fills its gaps from training instead, and for CGP much of that
  material shows syntax the library no longer accepts, as the
  [blog records](../website/blog/README.md) show for the project's own posts.
- **The source outranks the documents.** A document that disagrees with the code is a defect, and
  agents check claims against the source, the tests, and the expansion snapshots rather than against
  memory or an earlier draft, under the [synchronization
  rule](../AGENTS.md#the-synchronization-rule).
- **One construct has several views that must agree.** The implementation, its snapshots, its
  reference document, its implementation document, and the skill's reference describe the same
  construct, and a change to one is a change to all.
- **The rules are written down and public.** The base's `AGENTS.md` holds the rules every document
  follows, each section's writing guide records how its documents are written, and the outputs (the
  skill and the website's ported pages) are derived from the base rather than written fresh.
- **A person directs the work, and agents ask rather than guess.** The author designs CGP, writes
  and revises the rules, and chooses what gets documented, per [the first
  level](#agent-written-documentation-and-articles). Every `AGENTS.md` tells an agent to stop and
  ask when a choice has more than one defensible answer. A review of a document checks its claims
  against the source in one pass before improving its prose in another, per [the `cgp` writing
  guide](../cgp/writing-guide.md#reviewing-and-updating-a-document), and a new kind of website page
  gets its writing guide or its specification before the page, per [the website writing
  guides](../website/writing-guides/README.md#before-writing-a-page). Do not turn this into a claim
  that the author reads every page; the review arrangement is stated below.
- **The checks are partly mechanical and mostly not.** Expansion snapshots and `cargo-cgp` UI
  fixtures fail a build when generated code or a diagnostic changes. Agreement between prose and
  code is enforced by agents following the rules and by the author's review, which can miss a stale
  sentence. State this limit wherever the process is described.
- **Some documents still contain errors.** The checks above can miss a stale sentence or an
  inconsistency, so some documents contain errors that no review has found yet, and reports of them
  move the base toward full accuracy, meaning agreement with the author's intent as well as with the
  source. Say this wherever a page sends a reader to the base or describes its process, so the
  reader weighs a document accordingly and knows where to report a problem. The knowledge-base
  overview's *Its current state* section states it in full; a page that mentions the base in passing
  uses a one-clause form and links that section rather than repeating it. Do not call the base early
  or say that it awaits review; the claim is about the errors the checks miss, not about how far the
  work has come.

Draw the contrast with one-shot prompting as a mechanism, as in the first claim. Do not characterize
other projects' AI use or the public's view of it, which [evidence.md](evidence.md) does not record.
And do not claim that the process makes agent output correct, or better than a human's. It makes an
error checkable and correctable against a public record, which is the strongest honest claim.

## Contributions from outside the project

**Finding problems in the knowledge base is a useful contribution in its own right.** The checks
can miss an error or an inconsistency, so one that someone finds and reports is work the project
would otherwise have to do itself. Reports go to the knowledge base's
[issue tracker](https://github.com/contextgeneric/cgp-knowledge-base/issues), and public pages send
readers there for any problem in a document.

**AI-assisted contributions to any CGP repository must use the knowledge base.** A contributor whose
agent writes or changes code or documentation directs that agent to read the knowledge base and
follow the `AGENTS.md` files of the repositories it touches, so the change carries its documentation
and skill updates and uses the vocabulary and idioms the base records. The reason is the one behind
the first level: an agent working from its training alone reproduces CGP's outdated syntax and
invents semantics the base already records.

**An AI-assisted pull request or issue includes the prompts used to produce it**: the prompt that
verified the issue, or the prompt that applied the fix. The CGP maintainers may run similar prompts
themselves rather than merge a pull request directly, so the prompt can matter as much as the
change. State this as the maintainers' option, not as a promise about how any contribution will be
handled.

This is a light policy, and the project states that a more detailed one will follow. It contains the
two requirements above and nothing else. Do not add requirements it does not contain, such as a
disclosure trailer or a review attestation, until that policy is drafted. The website's
[contributing page](../website/pages/knowledge-base.md) publishes it, and the disclosure
page summarizes it in a section of its own.

## How to word a disclosure

Use a short factual description of the actual process. Apply these rules:

- **Use plain language.** For example: "AI agents write these reference pages from a public
  knowledge base and check their claims against the library's source." Use this only where it
  describes the work performed.
- **Claim only the review that happened.** Do not replace spot checks with a claim that every page
  received full human review.
- **Keep responsibility with the project.** An error in an AI-written page is the project's error.
  Disclosure must not serve as an excuse.
- **Describe the practice.** A standing policy should explain the work, without depending on model
  names. A dated account, such as the [new-website post](../website/blog/new-website.md), may name
  the tools used in that episode.
- **Keep provenance out of the feature pitch.** AI authorship describes how the project is made.
  [Agent support](claims.md#the-agent-skill) describes help with using
  CGP and goes where claims.md places it. Keep those claims separate.

## Authorship and review claims

Preserve the qualifications on core-library authorship and human review. The
[core-library section](#the-core-library) distinguishes the author's design from assisted
implementation. The review claim must be equally precise.

This paragraph is the authority on which pages receive full review, and the website's
[AGENTS.md](https://github.com/contextgeneric/contextgeneric.dev/blob/main/AGENTS.md#public-prose)
points to it. The author reads the front page, every Concepts explanation page, the reference index,
the AI disclosure page, the page describing how CGP's documentation is written, and every blog post
in full before publication, and on every comparison page the two sections that judge another tool.
Other pages follow their writing guides and receive spot checks. Consult this paragraph when
drafting a disclosure instead of reconstructing the list from memory, and change it here when the
review arrangement changes. The disclosure page states the comparison clause alongside the rest.

The review policy reflects the kind of work each page requires. Construct reference pages are ports
of source-checked documents into a fixed template, while argument and framing require close human
reading. Source checks and spot checks can still miss errors. Do not turn this process into a
promise that every claim is correct or every page has been read in full.

Update the disclosure whenever the review arrangement changes. The
[synchronization rule](../AGENTS.md#the-synchronization-rule) applies to these process claims just
as it applies to claims about a macro's expansion.

## The page on the website

One disclosure page explains the levels and helps readers assess each part of the project. Its
specification is in [its record](../website/pages/ai-disclaimer.md), and it takes its claims from
this document.

## Linking to it from a page

Add a provenance note to each new or substantially rewritten AI-assisted website page. Follow these
requirements:

- **Put one line at the foot of the page.** Keep provenance easy to find without interrupting the
  page's explanation.
- **Link to the applicable disclosure section.** Use consistent wording for each arrangement;
  agent-written reference pages and agent-revised blog posts need different sentences.
- **Do not add notes to existing pages without a request.** Establish each page's actual provenance
  before labeling it. A site-wide sweep would risk presenting guesses as disclosures.
- **Record the level in the page's internal document.** Preserve the authorship arrangement where
  the website's page records are maintained.
- **Leave the front page without a note.** The front page presents the project, and the author
  exempted it. Its record states how the page was made.
- **Limit provenance notes to the website.** The other repositories' READMEs and documentation,
  including `cargo-cgp`'s, carry no provenance notes; the website's disclosure page and the AI
  co-authorship records in their commit history describe AI's role there (author, 2026-11-29).

### The wording by page kind

Each kind of page has one wording, set in italics after a `---` rule at the foot. Every line ends
with "See How AI is used in this project.", whose last phrase links the section of the disclosure
page for that arrangement:

| Page kind | Wording before the link |
| --- | --- |
| Reference and Concepts | "This page was written by an AI agent from the CGP knowledge base. Its content was verified against the library's source." |
| Projects | The same, with "the project's source" |
| Comparisons | "This page was written by an AI agent from the CGP knowledge base. Its CGP code was verified against the library's source, and its other snippets were verified against the toolchains named in its Sources section." |
| Release notes | "This page was written by an AI agent from the release's source changes and the CGP knowledge base. Its content was verified against the library's source at the release's tag." A `cargo-cgp` page says "the tool's source", and a Hypershell page "the project's source". |
| Tutorials that the author drafted | "This page was drafted by the author and revised by an AI agent from the CGP knowledge base. Its examples were verified by compiling them." The link goes to *Blog posts and tutorials*. |
| Tooling | "This page was written by an AI agent from the CGP knowledge base.", then a sentence for each check made against the tool |
| Orientation and AI pages | "This page was written by an AI agent from the CGP knowledge base.", then the check that was made, if any |

Write "revised" for a revision alone, and "written and revised" for both. A line never credits a
check to a person or an agent that the page's record does not name.

The [new-website post](../website/blog/new-website.md) supplies only partial disclosure for older
pages. It describes LLM refinement of text that existed when it was published. It does not establish
agent authorship or cover later additions. Closing those gaps requires a requested review of each
page's provenance.

## Keeping this current

Revise this policy and its public page when authorship or review practices change. Check them when a
part of the project starts or stops being agent-written, when review requirements change, or when a
stated limit becomes inaccurate. The disclosure must describe the process in use.
