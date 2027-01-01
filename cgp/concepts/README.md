# CGP concepts

Each document here explains one idea that spans several CGP constructs, with only the mechanism that
the idea needs. It links the [reference](../reference/README.md) for the exact behavior of each
construct. [The section's README](../README.md#how-it-is-organized) says how the other directories
differ, and [the writing guide](../writing-guide.md#concept-and-guide-documents) says when an idea
gets a document of its own.

## The catalog

- [Bypassing coherence](coherence.md): what Rust's coherence rules forbid, and the
  incoherent-impl-plus-local-wiring strategy CGP uses to work around them.
- [Modularity hierarchy](modularity-hierarchy.md): the hierarchy from a single blanket impl to
  per-type-per-provider wiring, the two axes that decide a tier (whether the context is a **value
  context** or an **environmental** one, and whether the component is **self-targeted** or
  **parameter-targeted**), and how to pick the lowest tier a use case needs. Read it before writing
  a document whose examples span more than one of those shapes, since nothing in a signature marks
  the difference and a reader who generalizes from one loses the meaning of "context".
- [Choosing a provider at runtime](runtime-choice.md): a context that takes a component's provider
  from a field, why a provider needs a value form for it, what the checks cover, and the limits.
- [Application builders](application-builders.md): a context built from one function per field, or
  from providers whose results are merged, and when to use which.
- [CGP modules](cgp-modules.md): functions that share a struct whose fields have types that the
  context chooses, and how code outside the module uses the struct.
- [Consumer and provider traits](consumer-and-provider-traits.md): the trait duality at the heart of
  CGP and how it sidesteps coherence.
- [Type-level tables](type-level-tables.md): a trait with an associated type as a compile-time map,
  in plain Rust beside the value-level code it mirrors, and how CGP's wiring uses it.
- [Impl-side dependencies](impl-side-dependencies.md): dependency injection through the `where`
  clause of blanket impls.
- [Implicit arguments](implicit-arguments.md): writing providers as ordinary functions whose
  arguments come from fields of the context or of another argument.
- [Higher-order providers](higher-order-providers.md): providers parameterized by other providers.
- [Check traits](check-traits.md): why wiring is lazy and how to verify it at compile time.
- [Abstract types](abstract-types.md): abstract associated types shared and swapped across contexts.
- [Modular error handling](modular-error-handling.md): an abstract error type plus raising and
  wrapping components, with the error type and construction strategy chosen by wiring, formatted
  messages, and details from the context.
- [Modular logging](modular-logging.md): log calls that name no library, with the library, the
  levels, and the common fields chosen by wiring.
- [Aggregate providers](aggregate-providers.md): bundling a group of component wirings into a
  reusable provider that contexts delegate to as a unit, why such a bundle is a provider rather than
  a context, and how a context forwards a namespace path to one.
- [Namespaces](namespaces.md): wiring tables that several crates fill in and many contexts join, how
  a component is found through one, why its bindings are final, and presets.
- [Handlers](handlers.md): the Computer/Producer/Handler family of computation components and their
  sync/async/fallible/by-reference variants.
- [Extensible records](extensible-records.md): a struct as a list of named fields, partial records,
  and merging one record into another.
- [Extensible variants](extensible-variants.md): constructing and deconstructing an enum by its
  named variants, and the extensible visitor pattern.
- [Dispatching](dispatching.md): routing extensible-data inputs to per-field and per-variant
  handlers, and which construct to choose for it.
- [Monadic handlers](monadic-handlers.md): composing handlers through the identity, `and_then`, and
  `or_else` monads.
- [Type-level DSLs](type-level-dsls.md): encoding a small language as types and interpreting it at
  compile time through CGP wiring.
- [Recovering `Send` bounds](send-bounds.md): restoring the `Send` guarantee an async trait method
  drops, as a stand-in for the Return Type Notation stable Rust lacks.
