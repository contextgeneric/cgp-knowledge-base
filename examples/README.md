# CGP Examples

This directory holds self-contained worked examples of CGP in use. Each document develops one
realistic use case end to end (the contexts, the components and providers, and the wiring that
connects them) so that the example reads as a coherent program rather than a list of isolated
snippets. The examples are the preferred source of code snippets for the rest of the knowledge base:
when a [reference document](../cgp/reference/README.md) needs a worked illustration, it should draw
on the patterns shown here so that the same vocabulary and the same running example appear
everywhere a reader looks.

## How examples differ from reference documents

An example demonstrates a *use case and the design patterns that solve it*, whereas a reference
document explains a *single construct completely*. The two are complementary. A reference document
for `#[cgp_fn]` states its syntax, its exact expansion, and its corner cases; an example shows
`#[cgp_fn]` working alongside `delegate_components!` and higher-order providers to actually compute
something. Because the constructs are documented in full in the reference, an example does not
re-explain them. It carries only enough prose to make the code legible, leaves a short note on which
CGP concept each step demonstrates, and links to the reference document that owns that concept. A
reader who wants the mechanics follows the link; a reader who wants the shape of a solution stays in
the example.

The audience for these examples is an agent writing expanded documentation: a tutorial, a guide, a
how-to. An example is the raw material such an agent draws on: a verified, idiomatic progression it
can quote, adapt, and elaborate, confident that the code reflects current CGP. The examples
therefore optimize for being *quotable and correct* rather than exhaustive.

## Which shape each example wires

Every entry below records **what kind of context it wires**, because that fact decides how safely
its code can be quoted alongside another example's and it is invisible in the code itself. A **value
context** is one whose wired type *is* the data the operation acts on
(`Rectangle: CanCalculateArea`), while an **environmental context** is a type standing for an
application, carrying choices and often no data at all. The companion label says what the components
**target**: `Self`, or a type parameter that `Self` only decides for. Both pairs are defined in the
[modularity hierarchy](../cgp/concepts/modularity-hierarchy.md).

The distribution is the useful part. **Nine of the ten examples wire an environmental context**,
which is what almost all real CGP code does, and the tenth is
[area calculation](area-calculation.md), the one the website's area-calculation tutorial series is
built from. So the teaching material introduces the least representative shape first, and any
document that draws on both it and one of the others is crossing between shapes without a signature
change to mark it. Say so when that happens, per [writing-guide.md](writing-guide.md).

## The catalog

The authoring rules for examples, including how to add a new one, live in
[writing-guide.md](writing-guide.md), on top of the base-wide rules in [../AGENTS.md](../AGENTS.md).

- [Area calculation](area-calculation.md): computing the area of several shapes, progressing from
  field-driven functions to a wireable area component with composable higher-order providers.
  **Value context, self-targeted**: the wired types are the shapes themselves.
- [Shell-scripting DSL](shell-scripting-dsl.md): a type-level DSL whose programs are types
  interpreted at compile time, built on the [Hypershell](../projects/hypershell/README.md) crates,
  progressing from a fixed CLI program through the handler component, bundles that dispatch on the
  syntax and the input, and the namespace that assembles the language, to a custom context and an
  extension adding new syntax and a new error type. **Environmental context, parameter-targeted**:
  `MyApp` carries the wiring and the program is a type-level `Code` selector.
- [Profile picture lookup](profile-picture.md): fetching a user's profile picture across a database
  query and an object-storage download, progressing from field-driven async functions through
  impl-only generics that vary the database engine to a storage component wired per context.
  **Environmental context, self-targeted**: `App` and `GCloudApp` carry the wiring, and the
  operations are about the application.
- [Money-transfer API](money-transfer-api.md): the backend for a balance-query and funds-transfer
  web service, progressing from abstract domain types and a status-coded error component through a
  per-endpoint-dispatched async handler and reusable wrappers to a namespace-organized context
  wiring served over HTTP with a recovered `Send` bound. **Environmental context**, mostly
  self-targeted with a per-endpoint dispatched handler.
- [Application builder](application-builder.md): assembling an application context from independent
  per-subsystem builder providers, progressing from a hand-written constructor through merged
  builder outputs to swapping subsystems and producing several application variants from one builder
  via the [extensible builder pattern](../cgp/concepts/extensible-records.md), and finally building
  the application from builder functions on its own partial records. **Environmental
  context, self-targeted**: the builder contexts carry the wiring.
- [Expression interpreter](expression-interpreter.md): a modular interpreter for an arithmetic
  language that solves the expression problem, progressing from a closed enum through per-variant
  evaluation providers and a second to-Lisp operation to code-based dispatch and an extended
  language, using the [extensible visitor pattern](../cgp/concepts/extensible-variants.md).
  **Environmental context, parameter-targeted**: `Interpreter` carries the wiring and the expression
  is the handler's input.
- [Extensible shapes](extensible-shapes.md): operations over geometric shapes modeled as enum
  variants, progressing from an auto-dispatched per-variant operation through mutating and
  argument-taking methods and enum upcasting/downcasting to context-wired dispatch with the
  [visitor combinators](../cgp/reference/providers/dispatch_combinators.md); the non-recursive
  companion to the expression interpreter. **Environmental context, parameter-targeted**: `App`
  carries the wiring and the shape is the input.
- [Social media app](social-media-app.md): the CRUD backend for a users-and-posts service,
  progressing from coarse per-domain manager traits through fine-grained per-operation traits and a
  higher-order input filter to provider bundles and namespace-grouped wiring that keeps the
  top-level configuration short as the component count grows. **Environmental context,
  self-targeted**: `ProductionApp` carries the wiring, and every operation is about the application.
- [Modular serialization](modular-serialization.md): Serde's `Serialize` and `Deserialize` as CGP
  components, built on the [cgp-serde](../projects/cgp-serde/README.md) crates, progressing from the
  two serialization components through the library's family of overlapping per-type providers to two
  contexts that encode the same data into different JSON formats by a few wiring lines, and a
  context-supplied arena for deserialization, demonstrating the
  [coherence](../cgp/concepts/coherence.md) bypass on a real-world trait. **Environmental context,
  parameter-targeted**: `AppA` and `AppB` carry the wiring and the serialized value is a parameter.
- [Configured notifier](configured-notifier.md): a service that sends notifications by email or by
  Slack as its configuration chooses, progressing from a notifier component with two providers
  through one context per choice to one context that calls the provider a field holds, through
  [`#[derive_dyn]`](../cgp/reference/attributes/derive_dyn.md), with a check of every selectable
  provider and a recording notifier for tests. **Environmental context, self-targeted**: `App`
  carries the settings and the wiring, and sending a notification is about the service.
