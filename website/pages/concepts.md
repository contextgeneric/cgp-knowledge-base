# Concepts

Concepts is the site's explanation tier: one page per cross-cutting CGP idea, answering *why does
CGP work this way* rather than *how do I write it*.

- **URL:** <https://contextgeneric.dev/docs/concepts/>
- **Source:** [docs/concepts/](https://github.com/contextgeneric/contextgeneric.dev/tree/main/docs/concepts)
- **Written from:** [cgp/concepts/](../../cgp/concepts/README.md), one page per document under the
  same file name, which stays the source of truth
- **Status:** Current
- **How it was made:** written by an agent, level one of the four in
  [ai-disclosure.md](../../communication-strategy/ai-disclosure.md)

The [explanation guide](../writing-guides/explanation.md) holds the rules for these pages. Read it
with the entry below for the page you change.

## What every page keeps

- **The sidebar follows the order a reader meets the ideas:** the coherence problem, the trait
  split, and the table that connects its two traits, then the three kinds of dependency injection,
  then composition and scale, then the applied ideas, with *Recovering `Send` bounds* and
  *Modularity Hierarchy* last. The index groups its links by the question they answer.
- **The `cargo cgp check` sentence is the [short
  one](../../communication-strategy/vocabulary.md#terms-to-use),** with a link to the [classes that
  pass
  through](https://contextgeneric.dev/docs/tooling/cargo-cgp/reading-output#errors-that-pass-through-unchanged)
  where the page says more.
- **A page that moves between context shapes marks the change where it happens,** in prose beside
  the code.
- **The pages share three diagrams** in `static/img/`: coherence scoped to each provider on
  *Bypassing coherence*, and the split and the wiring table on *Consumer and provider traits*.

## The pages

Each entry gives the qualifications that a shortening revision is likely to drop.

### Bypassing coherence

This page is the one the front page links most, and its entry is its specification. It answers *why
can't Rust do this already?*, in five movements:

1. **The trait system doubles as dependency injection.** A generic impl requires `where T: Display`
   without any caller naming it, and the compiler resolves that bound and every one beneath it.
2. **This works only if every lookup finds the same implementation,** which the overlap and orphan
   rules ensure, so coherence is a guarantee.
3. **What the guarantee costs:** two blanket impls that could both match one type are rejected, and
   a foreign trait cannot be implemented for a foreign type.
4. **The workarounds,** the newtype and the marker struct with a helper trait, named rather than
   taught.
5. **The move:** the implementation's `Self` becomes a type the implementing crate owns, so both
   rules are satisfied, and each type names one provider. Coherence is scoped rather than repealed.

A revision keeps these properties:

- **It stays at the basic tier.** Its examples wire a self-targeted trait, `CanEncode`, onto the
  value types that use it. It has no parameter-targeted component, no dispatch per value, and no
  type that stands for an application. It ends by routing to *Modularity Hierarchy*, for a reader
  who asks how far to take the idea.
- **Its order:** transitive trait resolution before the overlap and orphan checks, then complete
  provider bodies and explicit calls that encode one `String` as text and as hexadecimal, then
  wiring.
- **Its conditions:** the wiring makes one program-wide choice per value type, and ownership of the
  component key still stops a downstream crate from wiring a foreign component onto a foreign type.
- **Its opening code is the front page's rejected pair,** and the provider name `EncodeAsText`
  carries across. *Selecting one provider for each type* keeps the original wiring anchor.
- **`DelegateComponent` and `IsProviderFor` do not appear.**
- **Its pacing follows the [RustLab transcript](../blog/rustlab-2025-coherence.md),** and its
  verified code comes from [modular serialization](../../examples/modular-serialization.md).

### Consumer and provider traits

The page serves a reader who believes the pitch and wants to see through the macros, and its entry
is its specification. It answers *what is actually generated, and what does it cost?*, in this
order:

1. **The two traits** that one definition produces, and why the split makes the overlap legal.
2. **The plain Rust of that pair,** ideally from
   [`cargo cgp expand`](../../cgp/reference/cargo-cgp.md), so the reader can reproduce it.
3. **The wiring table** as a compile-time lookup, then one call traced through the
   `DelegateComponent` entry and both generated blanket impls. *Type-level tables* explains how a
   trait works as a table.
4. **Why static wiring costs nothing at runtime:** no vtable, no container, and no provider lookup.
   A component wired to `UseDyn`, whose calls go through a vtable, is the exception.
5. **That wiring is lazy,** briefly, which is why a check exists.

A revision keeps these properties:

- **Its context shape is environmental and self-targeted** throughout, on the `App` and `TestApp`
  object-storage swap with a synchronous method. It is one of the first places a reader meets a type
  that stands for an application, described without the qualifiers.
- **It separates two meanings of `Self`:** the context inside `#[cgp_impl]`, and the provider in a
  raw provider impl, with the exception for a provider's own associated types and constants.
- **It says that a component may hold several items,** and shows `fetch_profile_picture` as a
  generic caller bounded only by the consumer trait.
- **Its conditions:** a direct and a wired implementation of one consumer trait cannot coexist for a
  context, and the simplified providers keep the context bounds of the rejected blanket impls.
- **It names the `IsProviderFor` bound once,** and links *Checking your wiring*, the one page that
  explains it.

### Type-level tables

Type-level lookup in plain Rust, with no CGP outside its opening and each section's closing
sentence. Each lookup returns a `&'static str` asserted against `type_name::<…>()`, never a literal,
since `type_name` returns a full path, and each has a value-level `HashMap` counterpart, a global
`static`, compiled beside it. The cross-crate `E0210` is stated in prose, from a two-crate probe,
because `example-code` is one crate; the `E0275` cycle is shown and has a compile-fail fixture. The
keyed trait is `HasStaticStringFor<Key>`, and *Prototype chains* implements it over every table for
the fixed key `FooKey`, with compile-fail fixtures for a generic key and for an own impl beside an
entry. Each section closes by naming the CGP construct built on its operation (`DelegateComponent`,
its common mistakes, `UseDelegate` after *A lookup as a type* and *Nested tables*, the provider
blanket impl and aggregate providers after *Prototype chains*, `RedirectLookup`, and the namespace
entry) and linking its page.

### Modularity Hierarchy

The page is where the front page's cost section sends a skeptic, and its entry is its specification.
It is an [evaluation page](../../communication-strategy/messaging.md#tone-and-costs-by-surface), and
the site's only full account of [when not to use
CGP](../../communication-strategy/claims.md#when-not-to-reach-for-cgp), which the reference's *When
to use it* sections point at. It explains the five tiers of the
[hierarchy](../../cgp/concepts/modularity-hierarchy.md), one section each, then ends on a shorter
decision guide that uses tables.

- **The decision guide** gives the rule of thumb, then each alternative with a case where it wins,
  and the cases where CGP is the wrong tool. It never disparages an alternative.
- **It helps a reader choose a shape with two questions:** is the operation about the data or about
  the application, and does it concern a type the reader does not own that different applications
  must treat differently? It says that most CGP code has the application shape, and it introduces
  the application context by building it from code, since *Bypassing coherence* stops before it.
- **The agent skill appears beside the learning time,** as a smaller cost rather than a solved one,
  as [the skill's placement](../../communication-strategy/claims.md#the-agent-skill) sets. It never
  softens a boundary, since a plain trait or function still serves a case with one implementation.
- **It keeps the full [`cargo cgp check`
  qualification](../../communication-strategy/vocabulary.md#terms-to-use).**
- **Its conditions:** every tier obeys coherence, tier 4's parameter cannot be added to an existing
  trait such as `serde::Serialize` without a breaking change, one context can still justify
  providers, and generic instantiations of a context stay distinct types.
- **Its code covers all three context shapes,** across tiers 3 and 4.

### Abstract types

Shared type selection against provider compatibility, and when a type dependency must appear in the
interface.

### Aggregate providers

Bundles checked against actual contexts; namespace customization needs unbound paths.

### Checking your wiring

Ordinary trait assertions, component checks, and diagnostic rewriting kept distinct; the
`IsProviderFor` section, the site's one explanation of the marker, from the provider macros' bounds
through the provider trait's supertrait to the entry `delegate_components!` writes; one broken
context followed unchecked, checked, and checked through the toolchain; its quoted output is
abbreviated.

### Implicit arguments

Matching `HasField` implementations; cloning against borrowing, named getters, and wireable field
selection.

### Modular error handling

Reusable failure reporting against context-selected error representation; configurable construction
and wrapping against propagation through `Result` and `?`; a `#[cgp_fn(CanParsePort)]` blanket trait
through a string context with per-source dispatch and a domain-error enum whose `From` conversions
keep the parse error; `CanParseConfigPort` showing wrapping and transitive dependencies without
wrapper wiring; formatting losing source structure; and an application-specific raiser for unrelated
domain failures. Keep the conversion requirements and the separate raising and wrapping checks when
changing types or backends.

### Namespaces

Inherited routes against bound destinations; inherited components need explicit checks. Joining a
namespace generates a forwarding impl for every key it answers, so a direct entry for a bound key
overlaps it with `E0119`, the
[override-conflict](../../cgp/errors/wiring/namespace-override-conflict.md) class; only an unbound
path is open to a context, which is why the page teaches namespace design as *what varies?*. Its
prefix examples are `#[prefix(@app in AppNamespace)]`, whose route the macro completes with the
marker; *Registering from the component's side* shows a namespace as a table written from the key's
side, checked with `cargo cgp expand`; and *Presets and per-type dispatch* shows a shorter path key
overlapping a longer one with `E0119`.

### Monadic handlers

The direct-composition mismatch limited to `Computer`; the outer error propagation fallible handlers
already supply; the continuation cases for a nested result transformer.

### Type-level DSLs

`#[cgp_impl]` for the addition provider, in the page and its counterpart; trait resolution selects
operations without evaluating function bodies.

### Recovering Send bounds

An absent signature guarantee rather than a removed auto-trait implementation; the response bound
repeated at generic use sites; `Send` distinct from executor lifetime and output requirements.

### Dispatching

Handler selection and coverage checked statically while variant tests and calls run at runtime;
dependencies between record-building steps; the wrapper recursive matchers need.

### Extensible records

Generic assembly beside ordinary constructors; every source field must match a target field; the
strict builder against optional-field extensions.

### Extensible variants

Handlers reused across closed enums; structural casts need matching payload types; the
single-payload derive restriction.

### Handlers

The interfaces compared in a table; promotion's error and borrowing requirements; sequential
pipelines; the separate need for `Send` futures.

### Higher-order providers

A provider carried by a value's type and bound by a `#[cgp_fn]` through `#[use_provider]`, whose
generated trait is not a provider; static provider selection against runtime computation; aliases do
not verify a composition's requirements; `UseContext` traced from a collection trait to its element
trait; the switch from shape contexts to an application context marked; an inner request must not
route back to the same wrapper.

### Impl-side dependencies

Stable generic caller bounds against what concrete contexts satisfy; ordinary functions and blanket
implementations first, then storage providers and a greeting with implicit field access; `CanGreet`
does not imply `HasName`; the shared error stays in the public interface while `CanRunJob` remains a
dependency of the generated `RunJobs`; `run_batch` requires only `RunJobs` and names its result
through the implied `HasErrorType`; one error choice per context against a generic function's
per-call choice; runtime and storage requirements may stay on a provider whose signatures do not
expose their types. The traits/values/types and type-choice sections keep their original anchors.

## Checks

- **Compile the code.** Every page has a file in the [`example-code`
  crate](../site.md#the-example-code-crate) under `tests/concepts/`, and every quoted error is real
  compiler output.
- **Compare the page with its internal document,** which wins a disagreement. A page and its
  document change together, under the [synchronization
  rule](../../AGENTS.md#the-synchronization-rule).
- **Keep the heading anchors,** which other pages link.
- **Keep an explicit heading id,** such as `{#two-things-called-usetype}`, when rewording its
  heading. It holds the anchor that older links use.

## What is owed

- *Bypassing coherence* opens its cost section on wiring that must be read and maintained, which is
  a cost of CGP in general.
- *Consumer and provider traits* says that every wired call is static, without the exception for a
  component wired to `UseDyn`.
- *Modularity Hierarchy* does not say that most CGP code has the application shape. Its rows for an
  enum and for `dyn Trait` predate `#[derive_dispatch]` and `#[derive_dyn]`, which
  [claims.md](../../communication-strategy/claims.md#when-not-to-reach-for-cgp) now weighs.
- *Implicit arguments* says that an owned argument clones its field. It copies the field in v0.9.0,
  and `CloneField` clones it.
- *Modular error handling* raises and wraps by hand, without `#[handle_error]`, and *Extensible
  records* and *Dispatching* do not cover builder functions or `UseDispatch`.
- *Monadic handlers* and *Dispatching* use the monads' v0.8.0 names, such as `ErrMonadic`.
