# Claims: problems, strengths, objections, and the boundary

Lead with a result the reader wants, support each strength with its mechanism and scope, answer each objection
once, and keep the full decision guide for the evaluation pages.

This document owns CGP's claims and their conditions. Read it when a page makes a claim about what CGP is good
for, and in full for the evaluation pages that [messaging.md](messaging.md#tone-and-costs-by-surface) names.
Keep a problem, its strength, its objection, and its boundary consistent: a changed strength may need a matching
change to the others. [readers.md](readers.md) identifies who brings each problem, and
[vocabulary.md](vocabulary.md) governs the terms.

## Openings

Open first-contact content on the payoff, with the problem compressed into one clause, and open a body section on
the problem before the construct. The front page models the opening: its two code windows say "Rust rejects the
overlapping implementations" and "With CGP, both encoders compile". A problem holds a reader's attention when it reaches
the payoff within a sentence; an opening that stays on it reads as a complaint about Rust.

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
arbitrary `impl ForeignTrait for ForeignType` legal; it offers a different arrangement of provider traits and local
choices. Use this opening for library authors and experienced Rust developers, supported by
[coherence](../cgp/concepts/coherence.md) and the hand-written patterns in [evidence.md](evidence.md).

### Production and test contexts

Production and test contexts can choose different providers for the same operation, and callers use the same
consumer method while wiring selects the implementation. The
[object-storage example](voice.md#canonical-examples-diagrams-and-diffs) carries it: `FetchS3Object` reads the
application's S3 client and bucket, `FetchLocalObject` reads files from a folder the test context names, and the
provider marker types hold none of that state. Introduce `App` and `TestApp` as environmental contexts that hold
each application's choices and data; `CanFetchStorageObject` is self-targeted, because fetching a stored object is an
operation on the application. The [profile-picture example](../examples/profile-picture.md) holds verified code.

### Feature flags and existing variation

A separate context type can make an existing build-time distinction explicit. Look first for variation the program
already has: feature-gated backends, a backend enum, a trait object, a generic application type, or a test harness.
Pair that explanation with the production and test wiring rather than another example. Runtime choices stay in a
runtime representation: configuration read at startup may select an enum variant or a trait object stored in the
context.

### Swappable error and runtime types

Abstract types let generic logic avoid committing to a particular error or runtime: one wiring entry, such as
`ErrorTypeProviderComponent: UseType<anyhow::Error>`, selects the context's error type. Generic logic stays
unchanged when the replacement satisfies its bounds and the error-raising and wrapping providers remain compatible,
so do not promise that changing every error backend takes only this line. Use this opening for systems and
ML-module readers, link [modular error handling](../cgp/concepts/modular-error-handling.md), and distinguish
configurable associated types from representation hiding through module privacy.

### Monolithic traits

Reusable providers can satisfy separate operations without each implementation supplying an unrelated collection of
methods. CGP grew from the large `ChainHandle` interface that [voice.md](voice.md#who-the-author-is) describes. Split
along the choices real contexts make: keep items together when one provider choice determines them, separate
unrelated choices when that improves reuse, and use direct consumer impls for methods specific to one context, per
[sizing a component](../cgp/guides/sizing-a-component.md). A large component is legal, and size alone does not make a
split worthwhile.

### Structural programming

CGP derives encode a type's fields or variants as type-level data, so builders, serializers, and visitors can be
reusable and statically checked; see [extensible records](../cgp/concepts/extensible-records.md) and
[extensible variants](../cgp/concepts/extensible-variants.md). State the opt-in requirement beside the benefit: this
is compile-time structural reflection encoded in types, not runtime introspection, and the operation still does its
own work, such as reading fields or serializing values.

### Threaded generic parameters

A context can supply associated types and operations, so callers name the operation they need without repeating
every implementation dependency through a call chain. Lead with intermediate signatures that repeat dependencies
they do not use. `#[use_type]` imports a context's associated type where the code names it, and implementation
bounds stay explicit at their point of use. Use this for maintainers of deep call graphs, following
[naming a type dependency](../cgp/guides/naming-a-type-dependency.md).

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

Explain the repair rather than only the shorter output: the check forces verification of `RectangleArea` for
`Rectangle`, and adding a `height` field satisfies the dependency. The
[toolchain reference](../cgp/reference/cargo-cgp.md) explains how the driver presents the cause. Recheck the fixture
before publishing its output, and keep the [canonical qualification](vocabulary.md#terms-to-use) beside the tool
claim.

## The strengths worth advertising

Advertise a strength with its mechanism and the scope that keeps it true; the general costs stay on the evaluation
pages. The [confident claims](messaging.md#the-confident-claims) are the short forms a writer states anywhere.

- **Static provider selection:** wiring resolves at compile time and uses statically dispatched calls, without a
  runtime container or vtable lookup, and providers are type-level markers that need not be instantiated. Say
  "provider selection adds no runtime lookup", and avoid claims about comparative speed or the whole binary.
- **Interchangeable implementations:** implementations that would overlap on one `Self` type coexist on different
  provider types, and a context selects the provider for a component and any dispatch parameters. Rust still
  enforces coherence on the generated impls.
- **Inspectable choices:** "the application names its provider in a wiring table". Defaults, namespaces, and
  forwarding can add steps to the lookup, so explain them when present.
- **Checked dependencies:** a provider declares its requirements through bounds and attributes, and a component use
  or a `check_components!` assertion forces them to be checked; the delegation entry alone does not.
  Checks are code the writer supplies, and their raw diagnostics can be verbose.
- **Limited access through the context:** a generic provider uses the operations its bounds name rather than every
  field of a concrete application, which helps even in one application. It is not a sandbox: ordinary functions can
  still reach other in-scope APIs.
- **Dedicated tooling:** demonstrate `cargo cgp check` on a real fixture, with the canonical qualification.
- **Gradual adoption:** consumer traits support direct impls, providers use familiar impl syntax, and implicit
  arguments resemble parameters, so adoption starts with one operation. CGP generates code and adds wiring rather
  than eliminating boilerplate.
- **Abstract types:** generic code names an associated error, scalar, or runtime type and lets the context supply
  it, which simplifies intermediate signatures without removing every generic, bound, or visibility requirement.
  Say "the context determines the type".
- **Type-level shapes:** an opted-in type exposes field or variant information to statically checked generic code;
  state the derive requirement, and do not suggest that compile-time metadata makes the operation free.
- **Stable Rust:** CGP is a library, not a compiler fork or a language proposal. The optional `cargo-cgp` tool sets
  up its own pinned nightly, and stable compilation does not establish production maturity.

Blanket extension traits introduce the foundation for readers who know them: the pattern behind `Itertools` or
`StreamExt` shows how a generic impl adds methods to existing types, and CGP adds separate providers and
context-specific selection. Higher-order providers suit readers composing constrained functions: a type alias can
name `ScaledAreaCalculator<RectangleAreaCalculator>` without repeating its bounds, which must still hold when the
provider is checked or used; see [higher-order providers](../cgp/concepts/higher-order-providers.md).

## The objections readers bring

Answer an objection the reader raised, granting its valid part, then showing the mechanism; volunteer none the
reader did not raise. Distinguish a mistaken comparison from a real cost, and use
[evidence.md](evidence.md#cgps-reception) for observed reception rather than assuming every reader raises every
objection.

| Objection | Answer |
| --- | --- |
| DI is heavy and fails at runtime | CGP selects providers through the trait system, without a runtime object container. Compare the specific DI tool the reader knows, without calling all DI libraries reflection-based. |
| Values appear from nowhere | Show where the context holds values, how a provider requests them, and where wiring or defaults select implementations. CGP does not guess the developer's intent. |
| Coherence exists for a reason | Agree, then show that separate provider types permit alternatives while Rust checks the wiring impls for overlap, as the [RustLab explanation](../website/blog/rustlab-2025-coherence.md) does. |
| Extensible records produce huge errors | Concede that shape failures can show long generated types; opt-in use and explicit checks help localize them. |
| Is this an effect or reflection system? | Explain the fragment the analogy covers; CGP supplies neither continuations nor arbitrary runtime introspection. |
| Static dispatch loses runtime flexibility | Agree that static wiring cannot load unknown implementations; `dyn Trait` serves that need, and a CGP context may contain it. |
| This is over-engineered, or Rust does not need a DI framework | Show the problem before the declarations, and say where a plain trait, generic, or enum is enough, following [the boundary](#when-not-to-reach-for-cgp). |
| I only have one application | Look at needs within one application: overlapping providers for different targets, foreign target types, and dependencies kept out of intermediate interfaces. A plain trait or `#[cgp_fn]` may suffice; a future second context does not justify wiring by itself. |
| Can a component have only one method? | Components are ordinary multi-item traits: `CanCompute` and `CanHandle` carry an associated `Output` beside a method, and components may hold methods, types, and consts. Grouping is a reuse decision, per [sizing a component](../cgp/guides/sizing-a-component.md). |
| Will every configuration need its own context? | Separate types only where the program benefits; generics share a context definition across backends, and enums or trait objects hold runtime choices. Reusable logic on context traits also lets a downstream crate bring its own context and backend. |
| I cannot see what the macros generate | Show the ordinary Rust expansion and point to `cargo cgp expand`, after checking the installed tool has it, per the [tool reference](../cgp/reference/cargo-cgp.md). Debugging generated code remains a cost. |
| I cannot tell which code runs | Trace the consumer call through the wiring to the provider, including any namespace, forwarding, or wrapper. Static selection makes the route inspectable, not one step long. |
| What happens to compile times? | Macros, type checking, and monomorphization add compile-time work; give a magnitude only with measurements, never claim that each compile-time cost replaces a runtime cost, and separate observations from rough experiments, as the [Hypershell account](../website/blog/hypershell-release.md) does. |
| The errors are a wall of generated types | Concede the raw cost, and show checks and the tool on the actual failure, with the canonical qualification. |
| Why not traits, generics, or an enum? | Compare them fairly and recommend the lowest useful level, using the [modularity hierarchy](../cgp/concepts/modularity-hierarchy.md). |
| Is it mature enough for my codebase? | Point to the front page's cost section, which states the maturity, as the [homepage guide](../website/writing-guides/homepage.md#below-the-fold) specifies; incremental adoption permits a small evaluation, though removing an abstraction still takes work, and CGP does not need a framework runtime, which does not by itself prove production readiness. |
| There is a learning curve | Agree, and make the first task small: a function-style operation introduces context-generic code before components and wiring, and the later machinery comes when the reader needs it. |

## The agent skill

Present CGP's [agent skill](https://github.com/contextgeneric/cgp-skills) as a feature in pieces aimed at
developers who use coding assistants: it teaches an assistant to read and write CGP, use its vocabulary, read its
diagnostics, and write wiring, and the reader still reviews the code it writes. Elsewhere, mention it beside the
learning cost it helps with. Keep it out of the front page's hero, the tag line, the general feature panel, and
general openings, because a landing page that leads on AI reads to a general Rust audience as chasing attention.

Keep agent support separate from AI authorship: help using CGP belongs here, and claims about how CGP is built follow
[ai-disclosure.md](ai-disclosure.md). The website's "AI" navigation entry labels the section that holds the skill,
the knowledge-base pages, and the disclosure page, under
[information-architecture.md](../website/information-architecture.md#the-target-page-inventory); the label permits
navigation, not an AI-led pitch.

## When not to reach for CGP

Recommend the simplest abstraction that solves the actual problem. This section is the full decision guide for the
evaluation pages; other surfaces link it rather than restate it. Provider wiring is most useful when
interchangeable or reusable implementations justify explicit selection, and other constructs, such as `#[cgp_fn]`,
help without a wiring table.

| Alternative | Prefer it when | Consider CGP when |
| --- | --- | --- |
| Plain trait or generic | One implementation per type or a few explicit parameters suffice. | Interchangeable providers or repeated implementation dependencies make that arrangement awkward. |
| Direct consumer impl | An implementation belongs to one context and does not need provider composition. | Another context can reuse the provider, or a wrapper needs to compose with it. `#[cgp_impl(Self)]` also supports direct impls. |
| Enum | A small closed set and a match express the choices clearly. | Independent modules need extensible data patterns with statically checked operations. |
| `dyn Trait` | Heterogeneous values or runtime-selected implementations are required. | Static provider selection fits the choice. Runtime values can still live inside a CGP context. |
| DI library | Its object construction, lifecycle, and configuration model fits the application. | Trait-based selection and compile-time dependency checks fit better. Compare the specific library. |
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
