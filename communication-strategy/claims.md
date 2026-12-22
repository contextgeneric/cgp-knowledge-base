# Claims: problems, strengths, objections, and the boundary

Lead with a result the reader wants, back each strength with its mechanism, answer an objection only
when a reader raises it, and keep the decision guide for the evaluation pages.

This document owns CGP's claims and their conditions. Read it when a page makes a claim about what CGP is good
for, and in full for the evaluation pages that [messaging.md](messaging.md#tone-and-costs-by-surface) names.
Keep a problem, its strength, its objection, and its boundary consistent: a changed strength may need a matching
change to the others. [readers.md](readers.md) identifies who brings each problem, and
[vocabulary.md](vocabulary.md) governs the terms.

## Openings

Open first-contact content on the payoff, with the problem compressed into one clause, and open a body section on
the problem before the construct. The front page models the opening: its two code windows say "Rust rejects the
overlapping implementations" and "With CGP, both encoders compile". A problem holds a reader's attention when it reaches
the payoff within a sentence. An opening that stays on it reads as a complaint about Rust.

In the body, show a recognizable workaround, then a small, fair before-and-after, so a feature arrives as the
answer to a problem the reader has just seen. Use the modern idioms the `/cgp` skill and
[guides](../cgp/guides/README.md) teach: providers use `#[cgp_impl]`, context fields use `#[implicit]`, and wiring
uses `delegate_components!` with explicit checks. Label incomplete examples and say what they omit, and identify
the context and target, using the [qualifiers](vocabulary.md#qualifying-a-context-and-a-target).

## The problems CGP removes

Each problem below gives an opening a reader recognizes and the scope that keeps the claim true.
[readers.md](readers.md#pains-by-reader) maps each to the reader it suits.

### Overlapping implementations

Rust rejects two blanket impls of one trait when a type satisfies both bounds, and CGP lets both exist as separate
providers. This complete example intentionally fails with `E0119`, because `String` satisfies both bounds:

```rust
use core::fmt::Display;

pub trait CanEncode {
    fn encode(&self) -> Vec<u8>;
}

impl<T: Display> CanEncode for T {
    fn encode(&self) -> Vec<u8> {
        self.to_string().into_bytes()
    }
}

impl<T: AsRef<[u8]>> CanEncode for T {
    fn encode(&self) -> Vec<u8> {
        self.as_ref().to_vec()
    }
}

fn main() {}
```

Keep the rejected example on a locally defined trait: a foreign trait such as `serde::Serialize` triggers an
orphan-rule error before the overlap. CGP gives each implementation its own provider type. This fragment omits
context definitions, wiring, checks, and calls:

```rust
use cgp::prelude::*;
use core::fmt::Display;

#[cgp_component(Encoder)]
pub trait CanEncode<Value> {
    fn encode(&self, value: &Value) -> Vec<u8>;
}

#[cgp_impl(new EncodeWithDisplay)]
impl<Value: Display> Encoder<Value> {
    fn encode(&self, value: &Value) -> Vec<u8> {
        value.to_string().into_bytes()
    }
}

#[cgp_impl(new EncodeBytes)]
impl<Value: AsRef<[u8]>> Encoder<Value> {
    fn encode(&self, value: &Value) -> Vec<u8> {
        value.as_ref().to_vec()
    }
}
```

Say that the encoded value moved from `Self` into `Value`: the consumer's `Self` is now an environmental context,
the component is parameter-targeted, and separate applications can choose different encoders for the same value
type, as the [modularity hierarchy](../cgp/concepts/modularity-hierarchy.md) explains. A shorter self-targeted
example can keep the value in `Self`, as the homepage does, but then each value type has one consumer
implementation program-wide.

### The orphan rule

A CGP provider implements a provider trait on its own marker type, with the foreign target supplied as a
parameter, so a local context can select behavior for a foreign type without wrapping it. CGP does not make an
arbitrary `impl ForeignTrait for ForeignType` legal. It offers a different arrangement of provider traits and local
choices. Use this opening for library authors and experienced Rust developers, supported by
[coherence](../cgp/concepts/coherence.md) and the hand-written patterns in [evidence.md](evidence.md).

### Production and test contexts

Production and test contexts can choose different providers for the same operation, and callers use the same
consumer method while wiring selects the implementation. The
[object-storage example](voice.md#canonical-examples-diagrams-and-diffs) carries it: `FetchS3Object` reads the
application's S3 client and bucket, `FetchLocalObject` reads files from a folder the test context names, and the
provider marker types hold none of that state. Introduce `App` and `TestApp` as environmental contexts that hold
each application's choices and data. `CanFetchStorageObject` is self-targeted, because fetching a stored object is an
operation on the application. The [profile-picture example](../examples/profile-picture.md) holds verified code.

### Feature flags and existing variation

A separate context type can make an existing build-time distinction explicit. Look first for
variation the program already has: feature-gated backends, a backend enum, a trait object, a generic
application type, or a test harness. Pair that explanation with the production and test wiring
rather than another example. A choice made while the program runs takes the next section's opening.

### Choosing a provider at runtime

One application can pick its implementation from a configuration file, without an application type
per choice. A component marked `#[derive_dyn]` takes its provider from a trait object in a field,
and the wiring says so in one entry: `NotifierComponent: UseDyn<Symbol!("notifier")>`. The providers
stay as they were written, and the compiler checks each one against the application, so a provider
whose setting is missing fails the build rather than the deployment. The field can also hold a value
with state, such as a test's notifier that records what it was asked to send.

Use this opening for a service developer whose operators choose email or Slack, one storage backend
or another. The [configured notifier](../examples/configured-notifier.md) carries it, and its second
check, `#[check_providers(...)]`, belongs in the example, because the check on the field alone does
not cover the providers it may hold. The scope is a choice among providers compiled into the
program, at the price of one indirect call. Loading code the program was not built with stays with
`dyn Trait` and a loading mechanism.

### Swappable error and runtime types

Generic code can fail and log without choosing a library for everyone who calls it.
`#[handle_error]` gives a function `raise_error!` and `.wrap_error(...)`, `#[handle_log]` gives it
`log_info!`, and each application picks the libraries behind them, in one wiring entry each:

```rust
#[cgp_fn]
#[handle_error]
#[handle_log]
pub fn parse_port(&self, raw: &str) -> Result<u16, Error> {
    let port = raw
        .parse::<u16>()
        .raise_and_wrap_error::<ParseIntError>("invalid port {raw:?}")?;

    log_info!(port = port; "using port {port}");
    Ok(port)
}

delegate_components! {
    Server {
        namespace DefaultNamespace;

        @cgp.core.error: UseAnyhowError,
        @cgp.core.log: LogToTracingComponents,
    }
}

delegate_components! {
    Cli {
        namespace DefaultNamespace;

        @cgp.core.error: UseEyreError,
        @cgp.core.log: LogToLogComponents,
    }
}
```

The fragment omits its imports and the two context definitions. Lead with it for a working
developer, since the body reads like code written against `anyhow` and `tracing`. A backend's entry
covers standard errors and formatted messages, and a source error of another kind needs an entry of
its own. A log call whose level the application filters out evaluates neither its fields nor its
message.

Abstract types extend the idea to a runtime or any other type the logic names but does not choose.
Use that opening for systems and ML-module readers, link [modular error
handling](../cgp/concepts/modular-error-handling.md), and distinguish configurable associated types
from representation hiding through module privacy.

### Monolithic traits

Reusable providers can satisfy separate operations without each implementation supplying an unrelated collection of
methods. CGP grew from the large `ChainHandle` interface that [voice.md](voice.md#who-the-author-is) describes. Split
along the choices real contexts make: keep items together when one provider choice determines them, separate
unrelated choices when that improves reuse, and use direct consumer impls for methods specific to one context, per
[sizing a component](../cgp/guides/sizing-a-component.md). A large component is legal, and size alone does not make a
split worthwhile.

### Structural programming

CGP derives encode a type's fields or variants as type-level data, so builders, serializers, and visitors can be
reusable and statically checked. See [extensible records](../cgp/concepts/extensible-records.md) and
[extensible variants](../cgp/concepts/extensible-variants.md). State the opt-in requirement beside the benefit: this
is compile-time structural reflection encoded in types, not runtime introspection, and the operation still does its
own work, such as reading fields or serializing values.

### Building an application

A constructor that sets up every subsystem gains a parameter with each field, and everyone who adds
a subsystem edits the same function. [Builder
functions](../cgp/concepts/extensible-records.md#builder-functions) turn it into ordinary functions,
one per field, each reading the fields built before it:

```rust
let app = App::builder()
    .build_config(text)?
    .build_database()
    .finalize_build();
```

The compiler rejects a chain that builds a field twice, calls a step before the fields it reads, or
finishes with a field missing. A plain constructor has the same guarantees, so lead with the split
into independent functions. Use this opening for a reader who knows dependency injection, since
builder functions cover the construction that provider wiring alone leaves to hand-written code.

### Enum variants with their own handlers

An operation over an enum usually needs a `match` that every new variant and every new operation
extends. With [`#[derive_dispatch]`](../cgp/reference/attributes/derive_dispatch.md) on the
component, each variant's payload keeps its own provider, and one entry,
`@EncoderComponent.FooBar: UseDispatch`, sends the enum to the right one. The benefit over a `match`
is that handlers are reused and chosen per application. The check is what it keeps: a checked
context that leaves a variant unwired fails to compile, with an error that names the payload. Say
that each variant holds one payload or none, since that is the shape the derives accept.

### Threaded generic parameters

A context can supply associated types and operations, so callers name the operation they need without repeating
every implementation dependency through a call chain. Lead with intermediate signatures that repeat dependencies
they do not use. `#[use_type]` imports a context's associated type where the code names it, and implementation
bounds stay explicit at their point of use. Use this for maintainers of deep call graphs, following
[naming a type dependency](../cgp/guides/naming-a-type-dependency.md).

The same relief reaches the data types that layers share. A struct that holds abstract types, such
as an `Amount` with a currency and a quantity, otherwise takes a type parameter for each and passes
them to every function that touches it. [`#[cgp_module]`](../cgp/reference/macros/cgp_module.md)
lets an inline module declare the struct beside its functions, name the abstract types directly, and
serve every context that supplies them.

### Impl-side dependencies

A provider can use `#[uses]` and `#[implicit]` without adding those dependencies to the consumer method signature,
which keeps implementation requirements from spreading to callers. Rust's privacy rules still hold: a type in a
public method signature needs appropriate visibility, and CGP does not make a private type valid in a public
interface. See [impl-side dependencies](../cgp/concepts/impl-side-dependencies.md).

### Long compiler errors

`cargo cgp check` names the root cause of a wiring failure it recognizes. This example is based on `cargo-cgp`'s
[missing-field fixture](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/fields/base_area_1_1.rs).
The provider needs both dimensions, but `Rectangle` supplies only `width`:

```rust
use cgp::prelude::*;

#[cgp_component(AreaCalculator)]
pub trait CanCalculateArea {
    fn area(&self) -> f64;
}

#[cgp_impl(new RectangleArea)]
impl AreaCalculator {
    fn area(&self, #[implicit] width: f64, #[implicit] height: f64) -> f64 {
        width * height
    }
}

#[derive(HasField)]
pub struct Rectangle {
    pub width: f64,
}

delegate_components! { Rectangle { AreaCalculatorComponent: RectangleArea } }
check_components! { Rectangle { AreaCalculatorComponent } }

fn main() {}
```

The fixture's
[diagnostic snapshot](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/fields/base_area_1_1.cgp.stderr)
contains this root-cause note:

```text
   = note: root cause: [CGP-E110] missing field `height` on `Rectangle`
           this is required through the dependency chain:
             [CGP-E101] consumer trait impl `CanCalculateArea` for context `Rectangle`
             └─ [CGP-E102] provider trait impl `AreaCalculator` with context `Rectangle` for provider `RectangleArea`
               └─ [CGP-E110] missing field `height` on `Rectangle`
```

Explain the repair rather than only the shorter output: the check forces verification of
`RectangleArea` for `Rectangle`, and adding a `height` field satisfies the dependency. The
[toolchain reference](../cgp/reference/cargo-cgp.md) explains how the driver presents the cause.
Recheck the fixture before publishing its output, and word the tool claim as
[vocabulary.md](vocabulary.md#terms-to-use) gives it for the page.

## The strengths worth advertising

Advertise a strength with its mechanism, which is what makes the claim believable. The scope beside
each one sets how far the wording may go. It guides the writer and stays out of the copy, unless the
piece passes [the test for a related downside](messaging.md#when-a-downside-is-directly-related).
The [confident claims](messaging.md#the-confident-claims) are the short forms a writer states
anywhere.

- **Static provider selection:** wiring resolves at compile time and uses statically dispatched
  calls, without a runtime container or vtable lookup, and providers are type-level markers that
  need not be instantiated. Say "provider selection adds no runtime lookup", and avoid claims about
  comparative speed or the whole binary. A component wired to `UseDyn` is the exception a context
  opts into, so keep this claim to static wiring where a page shows one.
- **Runtime selection when wanted:** a context can take one component's provider from a field, so
  configuration or a test chooses it, while every other component keeps its direct calls. The choice
  is among providers the program was built with, each checked against the context.
- **Interchangeable implementations:** implementations that would overlap on one `Self` type coexist on different
  provider types, and a context selects the provider for a component and any dispatch parameters. Rust still
  enforces coherence on the generated impls.
- **Inspectable choices:** "the application names its provider in a wiring table". Defaults, namespaces, and
  forwarding can add steps to the lookup, so explain them when present.
- **Checked dependencies:** a provider declares its requirements through bounds and attributes, and
  a component use or a `check_components!` assertion verifies them at compile time. Show the check
  in the example, because the delegation entry alone does not verify them.
- **Construction in parts:** builder functions assemble a context from one function per field, and
  the compiler still verifies that every field is built once and after the fields it reads.
- **Familiar function bodies:** `raise_error!`, `.wrap_error(...)`, and `log_info!` read like the
  libraries Rust developers already use, and an `#[implicit]` argument reads like a parameter. The
  attribute adds the bounds, so the signature stays short.
- **Visible costs:** a field read by value copies, and a clone appears in the code as `CloneField`.
  A log call that the application filters out does no work beyond the filter's check. This covers
  the code CGP generates, not a provider's own body.
- **Limited access through the context:** a generic provider uses the operations its bounds name rather than every
  field of a concrete application, which helps even in one application. It is not a sandbox: ordinary functions can
  still reach other in-scope APIs.
- **Dedicated tooling:** `cargo cgp check` leads with the root cause for the classes it recognizes,
  common mistakes in builder chains, enum dispatch, runtime wiring, and error handling included, and
  adds a `help` where the fix is known. `cargo cgp expand` shows the generated code. Demonstrate
  either on a real fixture. In an editor, hover and go-to-definition work on the names written in
  wiring entries and magic methods.
- **Gradual adoption:** consumer traits support direct impls, providers use familiar impl syntax,
  and implicit arguments resemble parameters, so adoption starts with one operation. Let the code
  show how much CGP asks for, and never write "no boilerplate".
- **Abstract types:** generic code names an associated error, scalar, or runtime type and lets the context supply
  it, which simplifies intermediate signatures without removing every generic, bound, or visibility requirement.
  Say "the context determines the type".
- **Type-level shapes:** an opted-in type exposes field or variant information to statically checked generic code.
  State the derive requirement, and do not suggest that compile-time metadata makes the operation free.
- **Stable Rust:** CGP is a library, not a compiler fork or a language proposal. The optional
  `cargo-cgp` tool sets up its own pinned nightly.

Blanket extension traits introduce the foundation for readers who know them: the pattern behind `Itertools` or
`StreamExt` shows how a generic impl adds methods to existing types, and CGP adds separate providers and
context-specific selection. Higher-order providers suit readers composing constrained functions: a type alias can
name `ScaledAreaCalculator<RectangleAreaCalculator>` without repeating its bounds, which must still hold when the
provider is checked or used. See [higher-order providers](../cgp/concepts/higher-order-providers.md).

## The objections readers bring

Answer an objection the reader raised, starting with what CGP does about it, and grant a real cost
in one clause rather than opening on it. Volunteer none the reader did not raise. This table serves
replies and the evaluation pages, so a writer drafting a post, a thread, or an announcement can skip
it. [evidence.md](evidence.md#cgps-reception) records which objections have come up.

| Objection | Answer |
| --- | --- |
| DI is heavy and fails at runtime | CGP selects providers through the trait system, without a runtime object container, and [builder functions](../cgp/concepts/extensible-records.md#builder-functions) check the assembly order at compile time. Compare the specific DI tool the reader knows, without calling all DI libraries reflection-based. |
| Values appear from nowhere | Show where the context holds values, how a provider requests them, and where wiring or defaults select implementations. An `#[implicit]` argument names its field, a value read by value copies, and a clone is written out. CGP does not guess the developer's intent. |
| Coherence exists for a reason | Agree, then show that separate provider types permit alternatives while Rust checks the wiring impls for overlap, as the [RustLab explanation](../website/blog/rustlab-2025-coherence.md) does. |
| Extensible records produce huge errors | Show `cargo cgp check` on a builder chain or a dispatch entry: it names the missing field or payload in words. A shape failure it does not recognize can still print long generated types. |
| Is this an effect or reflection system? | Explain the fragment the analogy covers; CGP supplies neither continuations nor arbitrary runtime introspection. |
| Static dispatch loses runtime flexibility | A component marked `#[derive_dyn]` lets a context choose among the providers the program was built with, from configuration or while it runs, through a trait object in a field. Loading implementations the program does not know still needs `dyn Trait` and a loading mechanism, which a CGP context may contain. |
| This is over-engineered, or Rust does not need a DI framework | Show the problem before the declarations, on code the reader would write anyway, such as a function that raises and logs. If the reader's case has one implementation, say that a plain trait or function serves it, following [the boundary](#when-not-to-reach-for-cgp). |
| I only have one application | Look at needs within one application: a test build, a provider chosen by configuration, an error or logging library kept out of the core logic, overlapping providers for different targets, foreign target types, and dependencies kept out of intermediate interfaces. `#[cgp_fn]` serves several of these without wiring. |
| Can a component have only one method? | Components are ordinary multi-item traits: `CanCompute` and `CanHandle` carry an associated `Output` beside a method, and components may hold methods, types, and consts. Grouping is a reuse decision, per [sizing a component](../cgp/guides/sizing-a-component.md). |
| Will every configuration need its own context? | One context can serve every configuration: a component wired to `UseDyn` takes its provider from a field, generics share a context definition across backends, and enums hold runtime choices. Separate types only where the program benefits. Reusable logic on context traits also lets a downstream crate bring its own context and backend. |
| I cannot see what the macros generate | Show the ordinary Rust expansion and point to `cargo cgp expand`, after checking the installed tool has it, per the [tool reference](../cgp/reference/cargo-cgp.md). |
| I cannot tell which code runs | Trace the consumer call through the wiring to the provider, including any namespace, forwarding, or wrapper, and show go-to-definition on the wiring entry. Static selection makes the route inspectable, not one step long. |
| `tracing` already lets the application choose | It chooses where the events go, and the code still depends on `tracing`. Under `#[handle_log]` the function names no logging library, an application can send its calls to `tracing`, `log`, or `slog`, and wiring a level to `IgnoreLog` removes it at compile time for that application alone. |
| What happens to compile times? | Macros, type checking, and monomorphization add compile-time work; give a magnitude only with measurements, never claim that each compile-time cost replaces a runtime cost, and separate observations from rough experiments, as the [Hypershell account](../website/blog/hypershell-release.md) does. |
| The errors are a wall of generated types | Show the tool on the actual failure, with the [canonical qualification](vocabulary.md#terms-to-use), and the check that forces it. The raw compiler output is long, which is why the tool exists. |
| Why not traits, generics, or an enum? | Compare them fairly and recommend the lowest useful level, using the [modularity hierarchy](../cgp/concepts/modularity-hierarchy.md). |
| Is it mature enough for my codebase? | Point to the front page's cost section, which states the maturity, as the [homepage guide](../website/writing-guides/homepage.md#below-the-fold) specifies, and suggest trying one component in a small part of the project. Do not claim production readiness. |
| There is a learning curve | Make the first task small: a function-style operation introduces context-generic code before components and wiring, and the later machinery comes when the reader needs it. Agree that the full model takes time. |

## The agent skill

Present CGP's [agent skill](https://github.com/contextgeneric/cgp-skills) as a feature in pieces aimed at
developers who use coding assistants: it teaches an assistant to read and write CGP, use its vocabulary, read its
diagnostics, and write wiring, and the reader still reviews the code it writes. Elsewhere, mention it beside the
learning cost it helps with. Keep it out of the front page's hero, the tag line, the general feature panel, and
general openings, because a landing page that leads on AI reads to a general Rust audience as chasing attention.

Keep agent support separate from AI authorship: help using CGP belongs here, and claims about how CGP is built follow
[ai-disclosure.md](ai-disclosure.md). The website's "AI" navigation entry labels the section that holds the skill,
the knowledge-base pages, and the disclosure page, under
[information-architecture.md](../website/information-architecture.md#the-target-page-inventory). The label permits
navigation, not an AI-led pitch.

## When not to reach for CGP

Recommend the simplest abstraction that solves the actual problem. This section is the full decision guide for the
evaluation pages. Other surfaces link it rather than restate it. Provider wiring is most useful when
interchangeable or reusable implementations justify explicit selection, and other constructs, such as `#[cgp_fn]`,
help without a wiring table.

| Alternative | Prefer it when | Consider CGP when |
| --- | --- | --- |
| Plain trait or generic | One implementation per type or a few explicit parameters suffice. | Interchangeable providers or repeated implementation dependencies make that arrangement awkward. |
| Direct consumer impl | An implementation belongs to one context and does not need provider composition. | Another context can reuse the provider, or a wrapper needs to compose with it. `#[cgp_impl(Self)]` also supports direct impls. |
| Enum | A small closed set and a match express the choices clearly. | Several operations dispatch on the same enum, which `#[derive_dispatch]` wires per variant, or independent modules need extensible data patterns with statically checked operations. |
| `dyn Trait` | Heterogeneous values, or implementations the program does not know when it is built, are required. | Static provider selection fits the choice, or a runtime choice is among providers the program already has, which `#[derive_dyn]` serves. Runtime values can still live inside a CGP context. |
| DI library | Its lifecycle and configuration model fits the application, such as scopes or objects created on demand. | Trait-based selection, compile-time dependency checks, and construction checked by builder functions fit better. Compare the specific library. |
| A library such as `frunk` | A focused structural operation needs a smaller tool. | Structural programming belongs within a broader component design. |
| A bespoke macro | The generation task is narrow. | The macro would otherwise recreate CGP's provider and wiring mechanism. |
| A future language facility | Waiting is acceptable and its eventual design may fit better. | The required pattern is available in CGP now. Do not promise what a proposal will stabilize into. |

Preserve global consistency where the program relies on it: a map key's `Ord` implementation is an example where
one program-wide meaning matters, and per-context alternatives are not automatically an improvement on that
contract. State the boundary plainly: "For one implementation, start with a plain trait. Add providers when
interchangeable implementations or reuse justify them."

The evaluation pages state the costs in full: additional declarations and wiring, compile-time work, verbose raw
diagnostics, learning time, and the project's maturity, which the front page's cost section states.

## Keeping the claims honest

Check claims and examples against the source and the `/cgp` skill under the
[synchronization rule](../AGENTS.md#the-synchronization-rule), and keep each problem, strength, objection, and
boundary consistent. A shorter sentence keeps the conditions that make the claim true. Use
[related-work](../related-work/README.md) for comparisons and [evidence.md](evidence.md) for audience findings.
