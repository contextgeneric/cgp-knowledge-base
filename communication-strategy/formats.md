# Formats: guidance and worked drafts

Shape each piece for its format: its row of the tone table, its opening, its depth, and one next step.

This document covers launch posts, blog deep dives, READMEs, talks, social posts, and comparisons. The
[homepage](../website/writing-guides/homepage.md), [tutorial](../website/writing-guides/tutorial.md), and
[comparison page](../website/writing-guides/related-work.md) guides own those website formats and govern where they
overlap with this document. The knowledge base leaves the choice of channels to the author.

## Deciding in order

Settle these choices before drafting:

- **Surface:** the piece's row of [the tone-and-costs
  table](messaging.md#tone-and-costs-by-surface), which sets its tone and what it says about
  downsides.
- **Reader:** the profile in [readers.md](readers.md) whose problem the piece answers.
- **Opening:** the payoff or a concrete result for a first-contact piece, as
  [claims.md](claims.md#openings) describes, and a problem the reader recognizes for a body section.
- **Depth:** the format's and the reader's needs. A long piece states its scope first.
- **Next step:** one action the reader is ready to take, from [the conversion ladder](#the-conversion-ladder). A
  README may serve both a reader trying the code and an evaluator.

## The link-aggregator launch post

Write a short, author-voiced introduction that gives unfamiliar readers a reason to look at the code. Use
"pluggable trait implementations for Rust, at compile-time" in the title rather than the paradigm name.

Open with the payoff and a runnable example or a clearly labeled before-and-after, link deeper material rather than
reproducing it, and end on the Quickstart or a runnable example. Answer substantive questions in the discussion from
[claims.md](claims.md#the-objections-readers-bring), addressing the question actually asked. Publication and
replies are separate actions from preparing a draft.

## The blog deep-dive

Use the author's first-person voice and give a complex explanation the space it needs. State the reading time or
scope up front and preview the sections.

Develop one running example from a concrete problem. Begin with familiar Rust where possible,
introduce each CGP construct when it solves a problem the reader has seen, and show relevant
generated code before expecting readers to debug it. State a limit only where it is [directly
related](messaging.md#when-a-downside-is-directly-related) to the argument, such as behavior the
design leaves open. The [Hypershell post](../website/blog/hypershell-release.md) is a long-form
example whose length carries explanation rather than repetition.

## The release announcement

Lead with what the reader can now do, shown in code, and give the features that remove a common
complaint the most room. A release is news, so state each result in the present tense and leave out
what CGP in general does not do. Breaking changes are directly related: name each one with its
replacement, in a section of its own. The [release-announcement
guide](../website/writing-guides/release-announcement.md) owns the post's parts.

## The README and project front matter

Write a README under its row of [the tone-and-costs table](messaging.md#tone-and-costs-by-surface): an
enthusiastic opening, a confident body, and one short, objective section for the costs and the maturity. Use the project voice, in natural style, and make the first screen say what the
project does: the settled descriptor beneath the name, a short reassurance line, installation, and code early.
Keep any feature summary compact, so readers reach the example before a full panel.

State that the library uses stable Rust, link readers trying it to the Quickstart and evaluators to the README's cost
section and the front page's, and use the [headline features](messaging.md#the-headline-feature-set) for a fuller panel.

Check every README surface a release exposes. The repository's root README and the file a crate's `Cargo.toml`
`readme` field selects may differ, so inspect the manifest. Check the package page and the Rustdoc entry
separately, since crate-level Rustdoc may come from source attributes.

Give each entry page enough substance to justify its links: a tag line, useful code, and a clear documentation link
work better than a page that only redirects readers or dismisses its own documentation.

## The conference talk or video

Use the author's voice to explain one central idea through a familiar problem: why Rust works as it
does, the limitation at issue, and CGP's approach, with one consistent example. Close on what the
audience can now try, and leave limits to the questions.

Build from the [RustLab transcript](../website/blog/rustlab-2025-coherence.md) when its structure fits: it explains
coherence, considers workarounds, and develops the CGP comparison through Serde. Publish a transcript with the slides
and recording when available, so readers can search and follow the explanation without the video.

## The social post

Give a social post or thread one striking result and one link to the full explanation. Open with the payoff, with
the Rust constraint in one clause, in familiar Rust terms, and introduce CGP's terminology only when it explains the
result. Use the [confident claims](messaging.md#the-confident-claims) and [the pitch at three
lengths](messaging.md#the-pitch-at-three-lengths), and end on a confident call to action.

## The comparison or positioning piece

Describe each alternative as its users would recognize it, including where it is the better choice. Use
[related-work](../related-work/README.md) for the comparison and [claims.md](claims.md#when-not-to-reach-for-cgp)
for CGP's boundary. This format belongs to the objective row of the tone table.

Compare the same attributes across tools. A table works when its rows explain actual differences and trade-offs.
Avoid criteria chosen to make CGP win, and end with guidance for the reader's case rather than a universal verdict.
Explain both the useful analogy and where it stops, especially for type classes, ML modules, and effects.

The website's comparison pages are the standing form of this piece, and the
[comparison page guide](../website/writing-guides/related-work.md) governs them: it fixes how an internal
related-work document is ported, applying its positioning guidance as page structure rather than publishing it, and
how another community's tool is written about in public. A comparison written elsewhere follows the same rules.

## Titles, first lines, and search

Write each page's title and opening for someone arriving from a link or search result, who may not have seen the
homepage, following the [Every Page is Page One approach](evidence.md#sources-for-the-craft-this-section-borrows).

Use titles that name the result the reader wants for tutorials, explanations, and posts:

| Construct-led title | Result-oriented title |
| --- | --- |
| Using `#[cgp_component]` | Give one interface several implementations |
| Namespaces | Keep a growing wiring table short |
| Abstract types | Let each application choose its error type |
| Context-generic programming for library authors | Add behavior for a type you do not own |

Reference pages are the exception: use the construct name readers look up, then explain its purpose in the
overview's first sentence.

Orient unfamiliar readers in the first paragraph: name the project and relate the tag line's idea to the page, as
[the naming rule](messaging.md#the-naming-rule) sets out, then say what this page covers. Use established problem
names, such as "orphan rule", "conflicting implementations", and `E0119`, where they apply, without repeating them
for ranking. Qualify bridge terms such as "structural typing", following
[vocabulary.md](vocabulary.md#the-name-and-the-bridge-terms).

Write an explicit page description and blog excerpt: Docusaurus `description` front matter for a concise summary,
and a checked excerpt above a post's truncate marker that states what the post delivers. Search engines may choose
another snippet, so the description does not control every preview.

## Calls to action

End a first-contact piece on one confident, specific step, such as "Try the Quickstart". Hedged invitations, such as
"you can try one component before deciding whether it belongs in more of your code", give the reader a weaker reason
to act. A time in the call, such as "in ten minutes", waits until a
[friction log](readers.md#keeping-the-model-observed) measures it.

## The conversion ladder

Match the next step to what the reader is ready to evaluate:

| Reader | Next step |
| --- | --- |
| First-contact skimmer | A quickstart, runnable example, or repository |
| Working developer | A tutorial addressing their problem |
| Evaluator | The front page's cost section, incremental adoption, and a real system using CGP |
| Enthusiast | The Concepts pages, the comparisons, and contribution guidance |

Check that the destination supports the promise. Dated examples may need version context, so do not send a
newcomer to incompatible code without saying what they will find.

## Worked model drafts

Study these drafts' structure, then adapt them to the intended reader. They are examples, not approved copy:
replace placeholder destinations before publication, and verify the snippets against the source and `/cgp` skill
under the [synchronization rule](../AGENTS.md#the-synchronization-rule).

### A link-aggregator launch post

> **Pluggable trait implementations for Rust, at compile-time**
>
> Rust rejects blanket impls of the same trait for every `T: Display` and every `T: AsRef<[u8]>`, because `String`
> satisfies both. With CGP, both implementations compile, and each application picks the one it uses.
>
> CGP gives each implementation its own provider type. In this example the value moves from `Self` into a `Value`
> parameter, and `Self` becomes the application context:
>
> ```rust
> use cgp::prelude::*;
> use core::fmt::Display;
>
> #[cgp_component(Encoder)]
> pub trait CanEncode<Value> {
>     fn encode(&self, value: &Value) -> Vec<u8>;
> }
>
> #[cgp_impl(new EncodeWithDisplay)]
> impl<Value: Display> Encoder<Value> {
>     fn encode(&self, value: &Value) -> Vec<u8> {
>         value.to_string().into_bytes()
>     }
> }
>
> #[cgp_impl(new EncodeBytes)]
> impl<Value: AsRef<[u8]>> Encoder<Value> {
>     fn encode(&self, value: &Value) -> Vec<u8> {
>         value.as_ref().to_vec()
>     }
> }
> ```
>
> Each application now selects an encoder for `String`. Append this wiring, checks, and entry point to run the
> example:
>
> ```rust
> pub struct ApiServer;
> pub struct Firmware;
>
> delegate_components! {
>     ApiServer {
>         open EncoderComponent;
>         @EncoderComponent.String: EncodeWithDisplay,
>     }
> }
>
> delegate_components! {
>     Firmware {
>         open EncoderComponent;
>         @EncoderComponent.String: EncodeBytes,
>     }
> }
>
> check_components! { ApiServer { EncoderComponent: String } }
> check_components! { Firmware { EncoderComponent: String } }
>
> fn main() {
>     let value = String::from("hello");
>     assert_eq!(ApiServer.encode(&value), b"hello".to_vec());
>     assert_eq!(Firmware.encode(&value), b"hello".to_vec());
> }
> ```
>
> The two applications choose independently, and the compiler resolves each choice, so the call is a direct call
> with no runtime lookup. CGP is a library on stable Rust, so you can start with one trait in an existing project.
>
> Try the Quickstart: [insert quickstart link].

The opening states the payoff with the Rust restriction in one clause. The code changes the implementation
arrangement and names the move from value `Self` to an environmental context. Both contexts check their wiring, and
the close names one action. Keep the example's scope when adapting it: it shows separate provider choices, not a
repeal of coherence or a claim that both bodies differ for every input. [claims.md](claims.md#overlapping-implementations)
supplies the rejected ordinary-Rust code when the format has room for a full before-and-after.

### A post for application developers

> **One Rust function, with the error and logging libraries each application prefers**
>
> Generic Rust code shouldn't have to pick `anyhow` or `tracing` for everyone who calls it. With
> CGP, you write the function once:
>
> ```rust
> #[cgp_fn]
> #[handle_error]
> #[handle_log]
> pub fn parse_port(&self, raw: &str) -> Result<u16, Error> {
>     let port = raw
>         .parse::<u16>()
>         .raise_and_wrap_error::<ParseIntError>("invalid port {raw:?}")?;
>
>     log_info!(port = port; "using port {port}");
>     Ok(port)
> }
> ```
>
> Then each application names its libraries. The server uses `anyhow` and `tracing`:
>
> ```rust
> delegate_components! {
>     Server {
>         namespace DefaultNamespace;
>
>         @cgp.core.error: UseAnyhowError,
>         @cgp.core.log: LogToTracingComponents,
>     }
> }
> ```
>
> The command-line tool swaps in `UseEyreError` and `LogToLogComponents`, and `parse_port` stays
> as it is. `Server.parse_port("80a")` fails with an `anyhow` error that `{:#}` prints as:
>
> ```text
> invalid port "80a": invalid digit found in string
> ```
>
> CGP is a library on stable Rust, so you can start with one function.
>
> Try the Quickstart: [insert quickstart link].

The opening names a choice the reader has had to make, and the function's body reads like code they
already write. The wiring arrives second, as the answer to "who picks the library?", and the quoted
message shows the result. The draft leaves out coherence, providers, and components, which the
Quickstart introduces. [claims.md](claims.md#swappable-error-and-runtime-types) gives the scope for
the writer.

### A README above the fold

> **Context-Generic Programming**
>
> A language extension for Rust, with pluggable trait implementations at compile-time.
>
> A library on stable Rust, adopted one component at a time. Install it with `cargo add cgp`.
>
> This example selects a greeting provider for `Person` and checks that the context supplies the field the provider
> needs:

```rust
use cgp::prelude::*;

#[cgp_component(Greeter)]
pub trait CanGreet {
    fn greet(&self) -> String;
}

#[cgp_impl(new GreetHello)]
impl Greeter {
    fn greet(&self, #[implicit] name: &str) -> String {
        format!("Hello, {name}!")
    }
}

#[derive(HasField)]
pub struct Person {
    pub name: String,
}

delegate_components! { Person { GreeterComponent: GreetHello } }
check_components! { Person { GreeterComponent } }

fn main() {
    let person = Person { name: "World".to_owned() };
    println!("{}", person.greet()); // Hello, World!
}
```

> Another context can wire a different greeter behind the same `greet()` call, and the compiler checks each
> context's wiring.
>
> [Insert quickstart link] · [Insert tutorials link]

The descriptor, installation, and code give an unfamiliar reader a concrete start. This is a self-targeted component
on a value context, `Person`. The README's one objective section, lower down, carries the costs and the maturity, and
the fuller [feature panel](messaging.md#the-headline-feature-set) can follow the example.

### A social thread

> **1/** Rust won't accept two blanket impls of one trait when a type like `String` matches both. CGP lets you keep
> both implementations and have each type pick the one it uses, resolved at compile time on stable Rust.

> **2/** Each implementation gets its own provider type, and a short wiring table records which one each type uses.
> The compiler resolves the choice, so the call is a direct call.

> **3/** You can start with one trait in an existing project. Here's the Quickstart: [insert quickstart link]

The thread states one result, explains the arrangement, and ends on an action, using ordinary Rust vocabulary before
the provider terminology. Every claim is one of the confident claims.

### Adapting these

Change the motivating problem to fit the [reader](readers.md#pains-by-reader): a foreign target may suit a library
author, an abstract error type a systems programmer, and trait decomposition an evaluator. Keep the settled
descriptor, verified code, and a fair account of Rust in every adaptation. Add a worked draft here when a distinct
format needs one, as example copy followed by a short explanation of its choices.
