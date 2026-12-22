# Voice: the author, the project, and the register

Write CGP's documentation in the project's voice and its blog posts in the author's, with specific claims,
enthusiasm about results the piece shows, and limits where the surface asks for them.

The author's stated preferences govern the whole section: when another rule conflicts with one, correct that rule.
[messaging.md](messaging.md) sets the tone and costs for each surface. This document says how the voice carries
them.

## Who the author is

CGP's public writing reflects its author, Soares Chen. His work combines practical modular programming with an
interest in programming-language theory. In the [RustLab transcript](../website/blog/rustlab-2025-coherence.md), he
describes more than twenty years of programming, substantial Haskell and JavaScript experience, and work on Rust AI
inference infrastructure at [Tensordyne](https://www.tensordyne.ai/).

CGP grew from his work on the [Hermes IBC relayer](https://github.com/informalsystems/hermes) at
[Informal Systems](https://informal.systems/), beginning around July 2022. A large `ChainHandle` trait led him to use
blanket implementations for dependency injection. That work developed into the
[Hermes SDK](https://github.com/informalsystems/hermes-sdk/). His earlier projects included a JavaScript component
system and a Haskell algebraic-effects library using implicit parameters. The
[launch post](../website/blog/early-preview-announcement.md) records this background.

Use this background where it explains a choice. His writing can discuss row polymorphism, tagless final, or the
expression problem when readers know those ideas. He develops CGP largely in his own time, so public writing invites
readers to help direct his effort without promising coverage he cannot provide.

## How he writes

Stated preferences take priority over observed habits. The [blog corpus](../website/blog/README.md), the RustLab
transcript, and the [site pages](../website/pages/README.md) show habits. The preferences in the next section are
decisions he gave directly. An observed habit describes the corpus and allows departures where a new piece needs
them.

His published work shows these habits:

- **Detailed explanations with a clear entry.** The [Hypershell announcement](../website/blog/hypershell-release.md)
  runs long and opens with a reading-time estimate and a section preview, so a long piece states its scope first.
- **The problem before the construct.** The RustLab talk explains global trait lookup and why coherence is necessary
  before presenting CGP's approach. The [v0.8.0 post](../website/blog/v0-8-0-release.md) shows a growing wiring
  table before introducing namespaces. The [area tutorial](../website/tutorials/area-calculation.md) introduces
  constructs as answers to problems the reader has just met.
- **Limits as part of the explanation.** The Hypershell post covers learning, diagnostics, dynamic
  loading, and compile times, and separates rough experiments from firm findings. The [new-website
  post](../website/blog/new-website.md) describes the limits of LLM-produced design. New posts keep
  the part of this habit that concerns the subject, such as what a feature does not cover, and leave
  CGP's general downsides out, as the preference below asks.
- **Credit and qualified comparisons.** His writing distinguishes CGP from tagless final and acknowledges influences
  including Servant, `unsynn`, Haskell typeclasses, and Kani. Describe an alternative accurately before the
  difference, without turning it into unsupported superiority.
- **Personal history where it explains why.** The Hypershell post recounts the earlier project behind its name, and
  the launch post connects CGP to his attempts at modular programming. Use these accounts rather than inventing an
  origin story.
- **Warmth and enthusiasm.** He thanks readers, asks which problem domains they want covered, acknowledges that he
  cannot cover them all, and shares his excitement about the work, as in the cgp-serde post's "We are just getting
  started on redefining modularity in Rust!"
- **His strategy, stated directly.** The Hypershell post describes enabling developers who value modularity to
  build reusable components for developers who do not, and his reasons for steering CGP away from web frameworks.

## Stated preferences

The author's stated preferences govern recurring choices in public writing:

- **Match voice to the page.** The homepage, documentation, and tutorials speak as the project, addressing the
  reader plainly without first-person narration. Blog posts use his personal voice. Preserve the personal
  sponsorship section on the [Contribute page](https://contextgeneric.dev/docs/contribute).
- **Highlight CGP's strengths, and weigh its downsides only where the reader is deciding.** The
  evaluation pages that [messaging.md](messaging.md#tone-and-costs-by-surface) names give every pro
  and con. Social posts, release announcements, blog posts, and other developer advocacy highlight
  the strengths, without a downside unless it is [directly
  related](messaging.md#when-a-downside-is-directly-related). "CGP is not always needed" and "CGP is
  at an early stage, with a small community" are the sentences he found repeated too often. (Author,
  2026-11-29, extended 2026-12-22.)
- **Keep the settled tag line and framing.** [messaging.md](messaging.md#the-tag-line) owns the wording, including
  ordinary direct implementations and gradual adoption.
- **Name the project on every page, and echo the line rather than repeat it,** under
  [the naming rule](messaging.md#the-naming-rule). The skill pages and published posts are exempt.
- **Give the homepage a clear purpose.** Help readers understand CGP and its benefits, then direct them to teaching
  material, following the [homepage guide](../website/writing-guides/homepage.md).
- **Preserve the background when revising a draft.** Retain his account of earlier challenges, attempted solutions,
  and personal time constraints where they explain why a change matters. A reorganized release post keeps that
  account rather than becoming a list of new features.
- **Move extended explanations to dedicated pages.** A homepage section that needs essay-length treatment links an
  explanation page, which the writing guides identify.
- **Use frameworks selectively.** Apply useful ideas from Diátaxis and other methods without treating every rule as
  binding. CGP tutorials may explain internals when readers need that to trust the macros.
- **Support both tutorial approaches.** First-principles tutorials use simple examples, such as
  [area calculation](../website/tutorials/area-calculation.md), and applied tutorials build something practical
  without explaining every mechanism, following the [tutorial guide](../website/writing-guides/tutorial.md).
- **Improve placeholder copy when editing it.** Replace inflated phrases such as "a beautiful overhaul redesign" with
  direct wording, within the requested scope rather than as a site-wide rewrite.
- **Disclose the production process plainly.** State what AI did, the limits of review, and the author's
  responsibility, following [ai-disclosure.md](ai-disclosure.md), without boast, apology, or a debate about
  legitimacy.
- **Keep channel choices private.** The author picks the channels for each piece, so the knowledge base leaves out
  guidance for particular channels. (Author, 2026-11-29.)

Update this section when the author gives a new preference, and correct the guidance as well as the draft when he
rejects a draft produced from it.

## The layered voice

Choose the voice by the page: the website's documentation speaks as the project, and the blog speaks as the
author.

**Project voice** addresses the reader as "you" and names the project as "CGP". Use it on the homepage,
documentation, tutorials, and READMEs. Explain claims in terms another maintainer could verify, and keep personal
history and first-person narration out, except for the exceptions below. A tutorial may use "we" for the writer and
reader working through an example together.

**Author voice** is personal and first-person. Blog posts may explain how an idea arose, express excitement or
uncertainty, thank readers, or ask for direction. Preserve those choices when revising a human draft. Consistency
across the site does not require making a personal account sound institutional.

Two docs passages use the author's voice on purpose: the Contribute page's sponsorship section, with its personal
account of capacity and support, and the AI disclosure page's responsibility sentence. Another docs passage that
needs a personal statement makes the change of voice explicit rather than attributing the statement to an
impersonal project.

Never use "we" for the author alone. Use "CGP" for a project claim or "I" in a personal passage, and ground a
judgment by saying which use case CGP fits and why, rather than calling it the best approach without a comparison.

## Enthusiasm and its limits

Enthusiasm belongs to results the piece shows, and inflation belongs nowhere:

- **Enthusiasm** is a confident statement of a result the reader can see, in direct verbs and the present tense:
  "Rust rejects these two impls. With CGP, both compile, and each type picks the one it uses." The code beside it
  proves the claim, so it does not need a hedge. Enthusiasm may attach to a feature whenever the piece shows that feature's
  result, as well as to the author's pleasure in sharing the work.
- **Inflation** is praise the evidence does not support: "blazingly fast", "incredibly powerful", "seamless",
  "developers love it".
- **Direct verbs in first-contact copy:** "CGP lets each type choose its implementation" rather than "CGP can be
  useful when contexts need to choose". Keep "can" and "may" where the claim is conditional.
- **Concrete concessions over reassuring hedges:** where a surface states a cost, "this is more machinery than a
  plain trait needs" names it, while "the modest learning curve is outweighed by substantial benefits" leaves both
  sides vague.

[messaging.md](messaging.md#the-confident-claims) lists the claims a writer states plainly anywhere.

## The register

Explain CGP as a knowledgeable colleague would: carefully, with familiar words and enough detail to understand the
claim, in both voices.

Name the construct, operation, or limitation behind an abstract claim. Show the wiring entry behind "explicit", the
generated call behind "static dispatch", or a verified diagnostic behind "difficult errors". The evidence makes the
claim assessable. Remove an adjective or adverb that adds neither meaning nor a needed qualification.

Give an explanation the length its subject needs, and state a long piece's scope near the start. Simplify the entry
without removing advanced material that belongs on the page. The
[website rules](../website/writing-guides/README.md#layering-the-depth) set that obligation by page type.

Use literal, accessible English in agent-drafted pages: technical knowledge does not imply familiarity with English
idioms. Write "enable the feature" for "unlock the feature" and "essential" for "load-bearing", keep the domain
terms the reader needs, and define them where the intended reader needs it. When revising a human draft, preserve
the author's voice instead. Sentence-level style otherwise follows the optional `point-first-writing` skill, in
natural style for public pages.

## Explaining CGP

Introduce a construct as an answer to a problem the reader recognizes. Explain the ordinary Rust approach fairly,
show where it becomes insufficient for the example, then show what CGP changes. The area tutorial and the RustLab
account model that progression.

Show expansions where they explain or justify the abstraction. A first-principles explanation can start with an
explicit impl and then replace it with a macro. An applied introduction can start with the recommended syntax and
explain the generated code once the reader has a working model. Neither requires opening every introduction with
raw provider traits.

Use analogies to explain relationships, then state their limits. Wiring can be described as a settings table,
provided the passage says the compiler resolves it without a runtime table lookup. An analogy leads to the mechanism
rather than replacing it.

## Simulating the reader

Check a draft by predicting what one chosen reader understands after each passage, then repairing where the
prediction differs from the intended meaning. Choose the reader from [readers.md](readers.md), by default a
[working Rust developer](readers.md#the-working-rust-developer) who knows Rust but not CGP, and separate their Rust
knowledge from their CGP knowledge.

Review each passage in three steps:

1. **Predict:** what can this reader understand, infer, or reasonably question at this point?
2. **Compare:** does that match what the passage needs to establish?
3. **Repair:** supply the missing step, change the wording or order, or defer material that arrives too early.

Change the cause of confusion rather than adding reassurance: calling wiring "simple" does not explain it, and
showing how a context selects a provider does. Treat each prediction as an editing hypothesis, and use reader
feedback, under [readers.md](readers.md#keeping-the-model-observed), where it cannot settle a question. The research
behind the method is listed in [evidence.md](evidence.md#sources-for-the-reader-simulation).

A worked pass explains wiring to a reader who knows contexts, components, and providers but not the generated
delegation traits. This draft introduces implementation details before their purpose:

> Because `DelegateComponent` resolves the provider for each component key during monomorphization, and the
> consumer trait's blanket impl uses the context's provider choice, a call to `greet()` dispatches statically to the
> wired provider. This makes CGP zero-cost.

The opening needs a generated trait, a component key, and a blanket impl before it explains the selection, and the
runtime claim arrives without a basis. The revision starts with the choice the reader makes:

> A context selects a provider for each component through a wiring table written with `delegate_components!`. Rust
> resolves this selection at compile time, so `person.greet()` uses a direct call to the selected provider. The
> selection requires no runtime lookup.

It connects known roles before the macro name, says when selection happens, and limits the runtime claim to that
selection. The generated traits can follow once the reader understands what they implement, per
[the wiring-table guidance](readers.md#the-wiring-table-and-its-machinery).

## Canonical examples, diagrams, and diffs

Reuse established examples so readers can concentrate on the changing CGP idea. Choose among these before
introducing another domain:

- **Encoder pair:** `Display`-based and `AsRef<[u8]>`-based implementations motivate distinct providers and per-type
  wiring. The basic example uses a value context and a self-targeted component. If the value moves into a
  parameter, explain that change beside the code.
- **Greeter:** a method reads an implicit `name` from `Person`, then works on another matching context. Hello World
  uses `#[cgp_fn]`. Component examples introduce `CanGreet` and a provider.
- **Area calculation:** `Rectangle`, `Circle`, area providers, and a scaling wrapper introduce provider reuse and
  higher-order composition.
- **Object storage:** the example for test and production implementations. `App` fetches stored files from Amazon
  S3 through `FetchS3Object`, `GCloudApp` from Google Cloud Storage through `FetchGCloudObject`, and `TestApp` from a
  local folder through `FetchLocalObject`, all behind one `CanFetchStorageObject` component. These are environmental
  contexts with a self-targeted component whose method returns `anyhow` errors.
  - **Synchronous by default:** pages that teach a CGP idea through the example write `fetch_storage_object` as a
    synchronous method, so a beginner meets one idea at a time. The website's Overview and *Consumer and provider
    traits* page each say once that a real storage client would be async.
  - **Async where the scenario needs it:** the [profile-picture example](../examples/profile-picture.md), the `cgp`
    README, the website's storage tutorial, and the `#[async_trait]` reference page keep the async method, because
    they model a real client or teach async itself.
- **Configured notifier:** the example for a provider chosen at runtime. `App` holds a notifier in a
  field and wires its component to `UseDyn`, so a configuration file picks `NotifyByEmail` or
  `NotifyBySlack`, and a test stores a recording notifier. The [example
  document](../examples/configured-notifier.md) holds verified code.
- **Port parser:** `parse_port` raises and logs through `#[handle_error]` and `#[handle_log]`, and
  two applications, `Server` and `Cli`, wire different libraries behind it.
  [claims.md](claims.md#swappable-error-and-runtime-types) holds the code. It opens a piece for
  application developers, since its body reads like code they already write.

Use the verified code in [examples/](../examples/README.md) and the website's `example-code` crate. When a different
example is necessary, record why in the page's internal document and add it to this catalog. The website's
[Projects pages](../website/writing-guides/project.md) are the standing exception: each shows its own project's
programs. Identify the context and target whenever an example changes their roles.

Reuse a diagram when the same idea appears on several pages. Keep labels close to what they identify, omit
decoration, and keep the prose understandable without the image. The website draws three shared diagrams once each,
as SVGs among its static assets: a wiring table, the consumer/provider split, and coherence scoped to each provider.

Make before-and-after examples directly comparable. If the claim is that only annotations change, show the
unchanged bodies and highlight the changed lines with Docusaurus code comments, without eliding the part readers
need to verify the comparison.

Public code examples meet these requirements:

- **Declare their scope:** make examples runnable, or label them as fragments and name the omissions.
- **Use current idioms:** follow the [CGP guides](../cgp/guides/README.md).
- **Explain what code alone cannot:** comments identify a relevant dependency, assumption, or witness to an overlap
  rather than repeat the code.
- **Verify diagnostics:** quote actual compiler output from the relevant source and toolchain.

## Words and habits to avoid

Remove language that adds promotion without information:

- **Inflated adjectives:** "genuinely", "seamlessly", or "powerful" without a concrete meaning.
- **Unmeasured performance praise:** "blazingly fast" or unsupported comparisons.
- **Vague adjective lists:** "clean, modern, and maintainable" without saying what changed.
- **Stacked hedges:** "may potentially help" where "may help" keeps the claim.
- **An institutional voice for one person:** a corporate "we" or unsupported claims about "our users".
- **Invented evidence:** benchmarks, adoption figures, quotations, or claims that developers love a feature.
- **Dismissive comparisons:** describing another tool unfairly to make CGP look better.

[vocabulary.md](vocabulary.md#words-and-framings-to-avoid) holds the accuracy rules for terms such as "capability",
"zero-cost", and "AI-assisted".

## Improving published copy

Improve unclear or inflated prose within the requested scope. An unsupported claim goes even when existing wording
carries it, but a local revision is not permission to rewrite the site.

Docs pages describe current behavior and are corrected in place, apart from the release notes, which describe one
release each. Published blog posts are dated records under the restrictions in
[the website's AGENTS.md](https://github.com/contextgeneric/contextgeneric.dev/blob/main/AGENTS.md#blog-posts),
so record their drift in their internal documents rather than updating historical code or claims.

Preserve passages that deliberately carry the author's personal voice, such as the sponsorship section and personal
statements about capacity. Follow the page's provenance record and the [AI disclosure policy](ai-disclosure.md)
when distinguishing revision from authorship.
