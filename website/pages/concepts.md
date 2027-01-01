# Concepts

Concepts is the site's explanation tier: one page per cross-cutting CGP idea, answering *why does
CGP work this way* rather than *how do I write it*.

- **URL:** <https://contextgeneric.dev/docs/concepts/>
- **Source:** [docs/concepts/](https://github.com/contextgeneric/contextgeneric.dev/tree/main/docs/concepts)
- **Written from:** [cgp/concepts/](../../cgp/concepts/README.md), one page per document under the
  same file name, which stays the source of truth. The pages stand in the directories of [their
  groups](../information-architecture.md#the-groups-of-the-concepts), and a `slug` keeps each
  address directly below `/docs/concepts/`
- **Status:** Current
- **How it was made:** written by an agent, level one of the four in
  [ai-disclosure.md](../../communication-strategy/ai-disclosure.md)

The [explanation guide](../writing-guides/explanation.md) holds the rules for these pages. Read it
with the entry below for the page you change.

## What every page keeps

- **The sidebar and the index follow [the five
  groups](../information-architecture.md#the-groups-of-the-concepts),** each in the order that a
  reader meets its ideas. The index has one line for each page. Three entries above them lead to the
  pages where most readers start.
- **The `cargo cgp check` sentence is the [short
  one](../../communication-strategy/vocabulary.md#terms-to-use),** with a link to the [classes that
  pass
  through](https://contextgeneric.dev/docs/tooling/cargo-cgp/reading-output#errors-that-pass-through-unchanged)
  where the page says more.
- **A page that moves between context shapes marks the change where it happens,** in prose beside
  the code.
- **The headings keep their anchors,** which other pages link. A reworded heading keeps its explicit
  id, such as `{#two-things-called-usetype}`, or gains one. Published posts link these nine, whose
  content can move on its page but has to keep the anchor:

  | Page | Anchors |
  | --- | --- |
  | Abstract types | `choosing-the-type-by-wiring` |
  | Bypassing coherence | `the-coherence-guarantee` |
  | Consumer and provider traits | `providers-as-type-level-names`, `splitting-one-trait-in-two` |
  | Higher-order providers | `a-provider-carried-by-a-value`, `wrapping-a-provider` |
  | Modularity Hierarchy | `tier-4-one-provider-per-target-type`, `value-contexts-and-application-contexts` |
  | Namespaces | `overriding-a-bound-entry` |

- **A cost section names a cost of its own idea.** A trim targets it first, and a page whose idea
  has no such cost leaves the section out.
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
  The limits at the end are those of the choice, and do not name a general cost of CGP.
- **Its opening code is the front page's rejected pair,** and the provider name `EncodeAsText`
  carries across. *Selecting one provider for each type* keeps the original wiring anchor.
- **`DelegateComponent` and `IsProviderFor` do not appear.**
- **Its pacing follows the [RustLab transcript](../blog/rustlab-2025-coherence.md),** and its
  verified code comes from `cgp-serde`, whose programs [modular
  serialization](../../examples/modular-serialization.md) summarizes.

### Consumer and provider traits

The page serves a reader who believes the pitch and wants to see through the macros, and its entry
is its specification. It answers *what is actually generated, and what does it cost?*, in this
order:

1. **One ordinary trait for two application types,** and the blanket implementations that Rust
   refuses.
2. **The component as a program writes it,** and then the two traits behind it, once, in plain Rust.
   [`cargo cgp expand`](../../cargo-cgp/reference/usage.md#expanding-a-target) shows the same.
3. **The wiring table** as a compile-time lookup, then one call traced through the
   `DelegateComponent` entry and both generated blanket impls. *Type-level tables* explains how a
   trait works as a table.
4. **What a call costs:** static wiring works without a vtable, a container, or a provider lookup at
   runtime. A component wired to `UseDyn`, whose calls go through a vtable, is the exception. Wiring
   is lazy, which is why a check exists.
5. **What callers see:** the consumer trait alone, which a context can also implement directly.

A revision keeps these properties:

- **Its context shape is environmental and self-targeted** throughout, on the `App` and `TestApp`
  object-storage swap with a synchronous method. It is one of the first places a reader meets a type
  that stands for an application, described without the qualifiers.
- **It separates two meanings of `Self`:** the context inside `#[cgp_impl]`, and the provider in a
  raw provider impl, with the exception for a provider's own associated types and constants.
- **It says that a component may hold several items,** and shows `fetch_profile_picture` as a
  generic caller bounded only by the consumer trait.
- **Its condition:** a direct and a wired implementation of one consumer trait cannot coexist for a
  context.
- **It names the `IsProviderFor` bound once,** and links *Checking your wiring*, the one page that
  explains it.

### Type-level tables

- **The page is plain Rust.** CGP appears only in its opening and in each section's closing
  sentence, which names the CGP construct built on that section's operation and links its page:
  `DelegateComponent`, its common mistakes, `UseDelegate` after *A lookup as a type* and *Nested
  tables*, the provider blanket impl and aggregate providers after *Prototype chains*,
  `RedirectLookup`, and the namespace entry.
- **Each lookup returns a `&'static str` asserted against `type_name::<…>()`,** never a literal,
  since `type_name` returns a full path. Each has a value-level `HashMap` counterpart, a global
  `static`, compiled beside it.
- **Two keyed traits have different roles:** `HasEntry<Key>` is the table, and
  `HasStaticStringFor<Key>` answers from one. *Prototype chains* implements the second over every
  table for the fixed key `FooKey`, with compile-fail fixtures for a generic key and for an own impl
  beside an entry.
- **The cross-crate `E0210` is stated in prose,** from a two-crate probe, because `example-code` is
  one crate. The `E0275` cycle is shown, and has a compile-fail fixture.

### Modularity Hierarchy

The page is where the front page's cost section sends a skeptic, and its entry is its specification.
It is an [evaluation page](../../communication-strategy/messaging.md#tone-and-costs-by-surface), and
the site's only full account of [when not to use
CGP](../../communication-strategy/claims.md#when-not-to-reach-for-cgp), which the group pages of the
reference point at. It explains the five tiers of the
[hierarchy](../../cgp/concepts/modularity-hierarchy.md), one section each, then ends on a shorter
decision guide that uses tables.

- **The table of the tiers comes before the first code,** so the code starts after about 260 words.
  A reader who comes to decide needs the overview first.
- **The decision guide** has a table that leads from a case to its tier, then each alternative with
  a case where it is better, and the cases where CGP does not help. It never disparages an
  alternative.
- **It weighs the newer constructs fairly:** `#[derive_dispatch]` against a `match`, and
  `#[derive_dyn]` against `dyn Trait`, which alone serves mixed collections and code that is loaded
  later.
- **It helps a reader choose a shape with two questions:** is the operation about a value or about
  the application, and, for a value, does it need the application too, or do applications treat the
  value differently? It says that most CGP code has the application shape, and introduces the
  application context by building it from code, since *Bypassing coherence* stops before it.
- **The agent skill appears beside the learning time,** as a smaller cost rather than a solved one,
  as [the skill's placement](../../communication-strategy/claims.md#the-agent-skill) sets. It never
  softens a boundary, since a plain trait or function still serves a case with one implementation.
- **It keeps the full [`cargo cgp check`
  qualification](../../communication-strategy/vocabulary.md#terms-to-use),** and, as an evaluation
  page, its section on the costs of CGP in general.
- **Its conditions:** every tier obeys coherence, the table of a foreign type takes neither `open`
  nor a namespace, tier 4's parameter cannot be added to an existing trait such as
  `serde::Serialize` without a breaking change, and one context can still justify providers.
- **Its code covers all three context shapes,** across tiers 3 and 4.

### Abstract types

- **The page starts from generic functions with a parameter,** and says what the parameters get
  wrong: each signature offers a choice that the program makes once.
- **Sharing a type choice does not make every provider accept it.** A provider restricted to one
  concrete type cannot serve a context that chooses another.
- **It shows one table of types for several applications,** under the prefix `@app.types`, as the
  author recommends. The group page of the reference has the rules on which prefix to choose.
- **A field of the context can name its abstract type,** with the two cases that fail with `E0275`.
  A compile-fail fixture holds the first.
- **The name of the key is the group page's subject.** The page only says that the `Scalar` of a
  table is not the type.

### Application builders

- **The page starts from a plain constructor,** and says what it does well: the struct literal
  refuses a missing field. Builder functions keep this, and a small struct does not gain from them.
- **It owns the building half of the subject,** with the table that compares builder functions and
  `BuildAndMergeOutputs`. *Dispatching* is about enums alone.
- **An unfinished application uses the wiring of the finished one,** so a function can raise errors
  and log before the application exists. The limits name the code that it does not reach.
- **The [group page](https://contextgeneric.dev/docs/reference/extensible-data/builder-functions)
  owns when to use each construct.**

### CGP modules

- **The form without a module comes first,** and works. Its cost is the repetition of the two
  parameters, which the page shows before it names the macro.
- **The hidden struct has the abstract types as its parameters,** and not the context, which decides
  what a derive needs.
- **The plain import comes before the open one,** and the page recommends it.
- **The limits stay:** a module has one implementation, its functions share their needs, and
  `check_components!` cannot check it.

### Aggregate providers

- **A bundle is checked through a context that uses it,** never as a context itself.
- **One entry can hand a whole path to a bundle,** which then does not need a list of components. An
  entry for one component below this path conflicts with it, which the limits say.
- **The comparison with namespaces is short,** and recommends a bundle for a few components that
  belong together.

### Checking your wiring

- **Three things stay distinct:** an ordinary trait assertion, a component check, and the rewriting
  of a diagnostic.
- **A check of the consumer trait names the missing field too.** Only a method call on stable Rust
  hides it. The macro saves a trait for each component, and gives each a line of its own.
- **The `IsProviderFor` section is the site's one explanation of the marker.** It runs from the
  provider macros' bounds, through the provider trait's supertrait, to the entry that
  `delegate_components!` writes, and says what the compiler does without the marker.
- **One broken `Rectangle` runs through the page:** unchecked, checked, and checked through the
  toolchain. It is the area example, which the checking tutorial also uses. The output of rustc is
  shortened, and that of the tool lacks only the source lines.
- **For `#[check_providers]`, rustc reports each provider that needs the missing field,** and the
  tool the inner one alone.

### Implicit arguments

- **The page starts from the argument,** and shows `HasField` and `PhantomData` only in *What the
  macro writes*, as the form that the macro replaces.
- **An owned argument copies its field,** and `CloneField` clones it. The page prefers a borrow
  where the body only reads the value.
- **The requirement is a matching `HasField` implementation,** by the field's name and type.
- **Getter traits get one paragraph,** and the group page on fields has the full list of their
  cases.
- ***What it costs* keeps its anchor,** which the comparison on dynamic dispatch links.

### Modular error handling

- **The page opens with one application and `anyhow`.** An application with an enum comes after it,
  because the choice of the type is the page's subject. `parse_port` is the same function in both.
- **The enum keeps the source error,** and a formatting provider loses it, which the limits say.
- **`CanRaiseError` appears as what `#[handle_error]` writes,** on a function without a receiver.
  One with a receiver calls the component that passes the context, which the page says with
  `WithBatch`.
- **Reusable code reports a failure, and the context selects its representation.** Propagation stays
  ordinary `Result` and `?`.
- **An application-specific raiser serves unrelated domain failures,** which a source type alone
  cannot tell apart.

### Namespaces

- **The page starts from two tables that differ in one entry,** and moves the rest into a namespace.
- **An inherited route differs from a bound destination.** Joining a namespace generates a
  forwarding impl for every key it answers, so a direct entry for a bound key overlaps it with
  `E0119`, the [override-conflict](../../cgp/errors/wiring/namespace-override-conflict.md) class.
  The page therefore teaches which entries to share and which to leave open.
- **The prefix examples use `#[prefix(@app in DefaultNamespace)]`,** and the shared entries are in a
  namespace that inherits it, `AppDefaults`.
- **A crate adds an entry for its own component to any namespace,** and entries for a path only in a
  namespace of its own. The page shows the impl behind an entry, checked with `cargo cgp expand`.
- **`open` on a component with a prefix fails with `E0119`,** and so does a shorter path beside a
  longer one. Fixtures hold both.
- **Three headings have explicit ids,** since posts and other pages link them.

### Modular logging

- **The page opens with one application,** `Server`, which logs to `tracing`. `Cli` with the `log`
  crate comes after it, because the choice of the library is the page's subject. Both wire `anyhow`,
  so that they differ in one entry.
- **The quoted lines come from a program called `ports`,** and the test of the page compares them.
  Those of the `log` crate come from `env_logger`.
- **It says what a filter saves:** after a refusal, neither the fields nor the message is computed.
- **The [group page](https://contextgeneric.dev/docs/reference/logging) owns what to wire for each
  purpose.** This page says why the level is a type, and why the filter and the logger are separate.

### Monadic handlers

- **The page starts from two attempts in plain Rust,** joined by `or_else`, and wires them with
  `OrElseMonadic`. This is the common case that `PipeHandlers` cannot do.
- **The word "monad" comes after the three markers,** as the name of the rule between two steps.
- **It says when a chain does not need a monad:** `PipeHandlers` already stops at the first error
  for `TryComputer` and `Handler`, where a marker also means something else.
- **The stacked markers are left to the
  [reference](https://contextgeneric.dev/docs/reference/providers/monad).**

### Type-level DSLs

- **The page opens on a calculation as a type,** and says at once that the type calculates nothing.
- **The addition provider uses `#[cgp_impl]`,** in the page and in its compiled counterpart.
- **Trait resolution selects the operations** without evaluating any function body.

### Recovering Send bounds

- **The signature lacks a guarantee.** CGP does not remove an auto-trait implementation, and its
  `#[async_trait]` only allows a lint.
- **The response bound is repeated at each generic use site.**
- **`Send` is distinct from an executor's other requirements,** on the task's lifetime and output.
- **Two other designs are named beside the companion trait:** the promise in the trait itself, and
  the boxed futures of the `async-trait` crate. Both need a `Sync` context.

### Choosing a provider at runtime

- **Two arrangements in order:** a context for each channel, and then one context with the notifier
  in a field. The page calls the first a good design for programs with a fixed channel.
- **`AsDyn` and `UseDyn` are the two halves of one step,** and the provider behind them resolves its
  dependencies at compile time. That is the difference from a field of the type `Box<dyn Notify>`.
- **The two checks verify different things:** the field, and the providers that the configuration
  can choose. A compile-fail fixture holds the quoted message.
- **The limits stay:** the program contains every provider that it can choose, and the context has
  the settings of all of them.
- **The [group page](https://contextgeneric.dev/docs/reference/runtime-choice) owns when to use the
  constructs.** This page says why a provider needs a value form.

### Dispatching

The page's sidebar label is *Dispatching on enum variants*.

- **The page starts from a `match`,** and says what it does well: it is short, and the compiler
  refuses a missing variant. Providers keep this check, so the check is not a reason to change.
- **It is about enums alone.** *Application builders* has the record side.
- **Two choices stay distinct:** the compiler chooses by the type of a payload, and the running
  program tests the variant.
- **The gain is shown twice:** another enum uses a provider again, and another application replaces
  one, which reads a setting of that application.
- **The table of other forms follows the [internal
  document](../../cgp/concepts/dispatching.md#choosing-how-to-dispatch),** and names the combinators
  only for the cases that `UseDispatch` leaves out.
- **An enum that contains itself needs a provider for a concrete context.** A program and a
  compile-fail fixture hold both halves of this limit.
- **The [group page](https://contextgeneric.dev/docs/reference/enum-dispatch) owns when to use each
  construct.**

### Extensible records

- **The page starts from a function that copies fields by hand,** and ends by recommending it for
  one place. Its structs hold settings and not shapes, because its subject is two sources for one
  target.
- **Every source field must match a target field.**
- **The strict builder needs every field,** an `Option` included, and the optional-field extensions
  are separate from it.
- **A tuple struct has a list as its shape too,** also one with a single field.
- **Building an application is left to *Application builders*.**

### Extensible variants

- **The page starts from a conversion by hand** between two enums of readings. A conversion needs
  two enums that share variants, which the shapes of *Dispatching* do not have.
- **Handlers are reused across closed enums.** A downstream crate defines a new enum and cannot add
  a variant to an upstream one.
- **`UseDispatch` is the form for a shared handler,** and the combinators are named only for
  variants that differ by name alone.
- **The chain of `extract_field` shows how the check for a missing variant works.** The page says
  that a program rarely writes one.
- **A structural cast needs matching payload types,** besides matching names.
- **The full derives accept one unnamed payload or none.**

### Handlers

- **The page starts from three functions and a fourth that calls them,** and then chains the same
  functions in the wiring of two applications.
- **The interface comes after the chain,** on a step written by hand. Its four parts are the input,
  the output, the context, and the code.
- **It says why there are four kinds of handlers:** a single kind would ask every caller for async
  and an error type. A promotion never takes a failure or an `await` away.
- **The limits are those of a chain:** a step sees one earlier output, the calls have general names,
  failing steps share the error type of the context, and a `Send` future needs a guarantee of its
  own.
- **The [group page](https://contextgeneric.dev/docs/reference/handlers) owns when to use each
  construct.**

### Higher-order providers

- **A value's type can carry a provider,** which a `#[cgp_fn]` binds through `#[use_provider]`. The
  trait that the function generates is not a provider.
- **Provider selection is static,** while the calculation runs at runtime.
- **An alias does not verify the composition's requirements.**
- **`UseContext` is traced from a collection trait to its element trait,** and an inner request must
  not route back to the same wrapper.
- **The switch from shape contexts to an application context is marked.**
- **`#[use_provider]` takes a list,** which a provider with two inner ones shows.

### Impl-side dependencies

- **A generic caller's bounds stay stable,** while each concrete context must satisfy a new
  requirement.
- **Its order:** ordinary functions and blanket implementations, then the storage providers, then a
  greeting with implicit field access.
- **`CanGreet` does not imply `HasName`.** A supertrait would, and is therefore public.
- **A type in a signature belongs to the interface,** as the error type does. The page says so in
  one short section, and leaves the choice of the type to *Abstract types*.
- **Runtime and storage requirements may stay on a provider** whose signatures do not expose their
  types.
- **The traits/values/types section keeps its original anchor.**

## Checks

- **Compile the code.** Every page has a file in the [`example-code`
  crate](../site.md#the-example-code-crate) under `tests/concepts/`, and every quoted error is real
  compiler output.
- **Compare the page with its internal document,** which wins a disagreement. A page and its
  document change together, under the [synchronization
  rule](../../AGENTS.md#the-synchronization-rule).

## What is owed

Nothing is known to be missing.
