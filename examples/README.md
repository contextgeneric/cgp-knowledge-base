# CGP examples

Each worked example develops one realistic use case with CGP, from its simplest form to the wired
program. Use this page to choose one: an example shows constructs at work together, and the
[reference](../cgp/reference/README.md) explains each construct. The rules for writing an example
are in [writing-guide.md](writing-guide.md).

## Which shape each example wires

Every entry below says what kind of context it wires, since the code does not show it. The wired
type of a **value context** is the data that the operation acts on, as in
`Rectangle: CanCalculateArea`. An **environmental context** stands for an application, and carries
its choices. The second label says what the components target: `Self`, or a type parameter. The
[modularity hierarchy](../cgp/concepts/modularity-hierarchy.md) defines both pairs.

Almost all examples wire an environmental context, as most CGP code does.
[Area calculation](area-calculation.md) wires a value context, and the website's tutorial series on
areas is built from it. Say so when a document draws on both kinds, because no signature marks the
change.

## The catalog

Each entry names the use case, the steps from the first form to the last, and the shape:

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
