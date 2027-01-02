# Comparisons

Comparisons places CGP among related ideas for a reader who arrives knowing one: an index that
routes by background, and one page per related-work document.

- **URL:** <https://contextgeneric.dev/docs/comparisons/>
- **Source:** [docs/comparisons/](https://github.com/contextgeneric/contextgeneric.dev/tree/main/docs/comparisons)
- **Written from:** [related-work/](../../related-work/README.md), one page per document under the
  same file name, which stays the source of truth
- **Status:** Current
- **How it was made:** written by an agent, level one of the four in
  [ai-disclosure.md](../../communication-strategy/ai-disclosure.md). The author has read each page's
  two judging sections, per the [authorship
  rule](../../communication-strategy/ai-disclosure.md#authorship-and-review-claims).

The [comparison guide](../writing-guides/related-work.md) holds the rules for these pages. Read it
with the entry below for the page you change.

## What every page keeps

- **The sidebar follows the internal catalog's order:** *Rust's own proposals*, then *Type classes*,
  *ML modules*, *Implicit parameters*, *Algebraic effects*, and *Row polymorphism*, then *Dependency
  injection*, *Dynamic dispatch*, *Reflection*, and *Capabilities*, and last *Policy-based design*
  and *Traits without coherence*, labelled *Without coherence*.
- **The section where the other tool wins stands on its own,** and no sentence tells the reader what
  to think of their own tool. Those two properties are the first that a trim loses.
- **The context shape is stated beside the code.** The encoder contexts (`ApiServer`, `Firmware`,
  `AppA`, `AppB`), the reflection page's `App`, and the serializer's `App` on *Traits without
  coherence* are environmental and parameter-targeted. The error and storage examples, and the
  greeters on `App`, are environmental and self-targeted. The formatter on *Row polymorphism* is
  environmental and parameter-targeted. The area, rectangle, person, and cast examples wire value
  contexts.
- **Each page's Sources separates examples that were compiled** from those checked against
  documentation or taken from a proposal, as the index promises.
- **The Concepts pages link the relevant comparison** at the end of *Where to go next*, labelled
  *Comparison:*. *Dispatching*, *Monadic handlers*, *Namespaces*, *Type-level DSLs*, and *Recovering
  `Send` bounds* have none.

## The pages

Each entry gives the limits of the analogy, which a revision keeps beside the resemblance.

### Rust's own proposals

- **Proposal syntax is kept apart from runnable Rust.** The specialization snippet is shown as
  rejected on stable.
- **The page says what CGP cannot do:** it does not infer an implementation from scope, nest a
  choice in a block, or let a provider need its own instance, which overflows with `E0275`. That
  last limit sits beside the work on sound cyclic impls.
- **Reading the context as a dictionary, and the limits of a single context,** are stated as the
  project's analysis. What the [RustLab transcript](../blog/rustlab-2025-coherence.md) argues is
  attributed to it.

### Type classes

- **Coherence is scoped to a context and key,** against global uniqueness.
- **A canonical instance is the simpler choice** where a program needs one meaning per type.

### ML modules

- **Selecting an associated type is not sealing it.** Rust's module privacy hides a representation.
- **Modular implicits select by scope.** They do not require one global instance.
- **The Functoria analogy covers provider assembly alone.**
- **`ScaledArea` needs an explicit inner provider,** because `new` adds no `UseContext` default.
- **A CGP module is not an ML structure.** Its opaque struct resembles an abstract type, but the
  importing code decides whether it stays opaque.

### Implicit parameters

- **Three mechanisms stay apart:** Scala's scoped givens, Haskell's named implicit parameters, and
  global type-class instances.
- **CGP keeps Rust's coherence checks,** and Scala can express a choice per scope.
- **`#[implicit(in request)]` takes a value from an earlier argument.** A Scala `using` clause takes
  only the type from one.

### Algebraic effects

- **Checking dependencies is not effect typing.** A provider body can perform effects it does not
  declare.
- **A provider returns normally,** without a guarantee of termination. The comparison is with
  handlers that resume in place, and CGP captures no continuation.
- **The error example raises with `#[handle_error]` and wires `anyhow` once.** The same entry
  carries the part on abstract types.
- **The coeffect reading is the project's analysis,** without a claim of a coeffect calculus.

### Row polymorphism

- **CGP follows the design that uses predicates,** without a row kind, a row variable, or row
  inference.
- **Matching fields do not select a provider,** except through a `#[cgp_fn]` blanket implementation.
- **`UseDispatch` shows branching.** The dispatch combinators stay on the Concepts page that it
  links.

### Dependency injection

- **Selecting a provider is not constructing an object.** Builder functions construct a context, and
  the page leaves scopes and lifetimes to the application.
- **A choice at startup uses the page's storage providers** in place of the configured notifier, so
  that the page keeps one example.
- **Plain Rust traits and generics already inject dependencies,** which the page shows before CGP.

### Dynamic dispatch

- **Dynamic typing and runtime dispatch are separate questions,** and CGP coexists with trait
  objects.
- **One greeting runs through every family:** names looked up in JavaScript and Python objects, with
  one level of prototype; method tables in Java, Rust `dyn`, and Go; and reuse of a method across
  types with different fields. C++ and multiple dispatch stay in the internal document.
- **CGP answers each piece of it:** the consumer trait, providers that read `#[implicit]` fields, a
  table on the context, checks that reject the wrong greeter and the missing entry, and an aggregate
  provider as the prototype. A `UseDyn` entry, whose provider changes on a live value, closes the
  part on CGP.
- **The page supports the front page's zero-cost feature,** which links it.

### Reflection

- **The vocabulary maps roles,** without equating language features.
- **Zig constructs types with `@Struct` and its siblings since 0.16,** which removed `@Type`.
- **The example is a local field writer,** `WriteFields` over a `FieldsWriter` recursion, modeled on
  `cgp-serde`'s `SerializeRecordFields` and linking it.
- **Rust's `type_info` API is unstable.** A revision rereads [tracking issue
  #146922](https://github.com/rust-lang/rust/issues/146922) and the project goal.

### Capabilities

- **Wiring is fixed, and authority is a runtime value.** Confinement comes from the value's type and
  its environment, not from a trait bound.
- **`capability` names only the external mechanisms,** as
  [vocabulary.md](../../communication-strategy/vocabulary.md#words-and-framings-to-avoid) requires.

### Policy-based design

- **C++ checks nondependent code at definition** and dependent code at instantiation. The page
  acknowledges concepts and policy aliases.
- **Const generics and runtime polymorphism stay available** beside CGP.
- **The greeting uses `this->`** for lookup in a dependent base.

### Traits without coherence

This is the one page that compares several systems on one question: how each chooses among several
impls of one trait. This entry is its specification, which adjusts the [comparison guide's
shape](../writing-guides/related-work.md#the-page-shape):

- **Its scope is the question alone.** Each system gets one short snippet in its own language and
  links its own comparison page where the site has one, so each keeps one full account.
- **The families of answer organize it, not the systems:** one answer for the whole program, and a
  search of what is in scope at the call, beside CGP's choice fixed on a type. *The idea* has one
  subsection per system, and *How CGP expresses it* is one section.
- **The opening names the question and the systems,** and says that CGP keeps Rust's coherence rules
  while each context chooses its providers.
- ***In your terms* has one row per system:** how it resolves the choice, where the choice lives,
  and the CGP construct that plays the same part.
- **The costs and the other systems' wins have one entry per system,** each as its community states
  it.
- **Sources has one toolchain sentence per language,** and a sentence for a snippet that cannot run.
  The Cairo snippet and its `E2313` errors are quoted as Cairo 2.21.0 runs them.
- **The reading of Cairo is the project's analysis.**
- **The title names the question,** with a `description` that names the reader and a short sidebar
  label.

## Checks

- **Compile the CGP code** in the [`example-code` crate](../site.md#the-example-code-crate), under
  `tests/comparisons/`, one file per page. The specialization snippet is a compile-fail fixture.
- **Take a foreign snippet from the internal document,** whose Sources section names the toolchain
  that verified it. A prose revision does not recompile a snippet.
- **Change the page and its document together,** when a CGP construct or a compared tool changes,
  under the [synchronization rule](../../AGENTS.md#the-synchronization-rule).
- **Keep the encoder pair.** Where the internal documents on type classes, implicit parameters, and
  Rust's proposals show `UseSerde` and `SerializeBytes` on `cgp-serde`'s `ValueSerializer`, the
  pages show `EncodeWithDisplay`, `EncodeBytes`, and `EncodeAsHex` on `CanEncode<Value>`, which
  compiles without `serde`.

## What is owed

- The author has not read the changed parts of the two judging sections on *Dependency injection*,
  *Dynamic dispatch*, *ML modules*, and *Policy-based design*, and of the section on where
  *Reflection* is the better choice.
