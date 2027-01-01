# Area calculation tutorial series

The site's only sustained teaching material: a four-page series that carries a reader from ordinary
Rust functions, through the coherence wall, to configurable compile-time dispatch with composable
higher-order providers, and finally to catching a wiring mistake at the line that made it, with one
running example the whole way.

- **URL**: <https://contextgeneric.dev/docs/tutorials/area-calculation/>
- **Source**: [docs/tutorials/area-calculation/](https://github.com/contextgeneric/contextgeneric.dev/tree/main/docs/tutorials/area-calculation)
- **Pages**: an unnumbered `index.md` framing the problem, then `context-generic-functions.md`
  (position 1), `static-dispatch.md` (position 2), and `checking.md` (position 3)
- **Status**: Current
- **How it was made**: the index, Context-Generic Functions, and Static Dispatch were drafted by the
  author and revised by an agent, level two of the four in
  [ai-disclosure.md](../../communication-strategy/ai-disclosure.md). An agent wrote Checking and
  Debugging, level one. Each page's provenance line says so.

## What it teaches

The index teaches no CGP, deliberately. It writes `rectangle_area(width, height)` as a plain
function and `scaled_rectangle_area` forwarding parameters it does not use (the first problem:
parameter threading grows with the call chain), then groups the fields into a `Rectangle` struct
with methods (the second: the methods are coupled to one type, so a third party wanting another
field must ask upstream or fork). *What is missing* states what would fix both, without naming a
construct, and a list introduces the three tutorials.

**Context-Generic Functions** sets up the project and delivers the fix: `#[cgp_fn]` with
`#[implicit]` arguments on any context with `width` and `height` fields, `#[derive(HasField)]` to
opt a struct in, `#[uses(RectangleArea)]` so `scaled_rectangle_area` calls it without knowing its
requirements, and a `print_rectangle_area` showing `#[cgp_fn]`'s value with no implicit arguments.
Two contexts, `PlainRectangle` and `ScaledRectangle`, coexist without knowing about each other. An
optional ***How it works*** section shows the desugaring (a `RectangleArea` trait, a simplified
`RectangleFields` getter trait, and a blanket impl, with `#[uses]` as `Self: RectangleArea`), and
borrowed against owned implicit arguments. For the cost and for the general `HasField`, it links
[Hello World](hello-world.md). A short comparison with **Scala's implicit parameters** separates
CGP's field of a name from Scala's search for a type, and links the comparison page.

Static Dispatch is where the series earns its length. A second shape duplicates the scaled function,
a unified `CanCalculateArea` trait is proposed, and two blanket impls fail: the tutorial **shows the
compiler error** and explains it with a struct that has `width`, `height`, and `radius`.
`#[cgp_component]` then introduces the provider trait and `#[cgp_impl]` names implementations, which
are **called explicitly**, as `RectangleAreaCalculator::area(&rectangle)`, before any wiring exists,
including both on the ambiguous struct. A hand-written consumer impl binds a provider to a context
before `delegate_components!` replaces it, presented as a lookup table with a table in the prose.
*What the table costs* says that a table does the same as the implementations by hand: a direct
call, without a vtable or unsafe code. It makes no claim about compile time, which nothing has
measured. `#[use_provider]` and `ScaledAreaCalculator<Inner>` close the page, with a note that
composed providers are generic types that can be aliased. Once `area` includes the scale factor,
`scaled_area` would apply it a second time, so the page lets that function go at this step.

**Checking and Debugging** shows what happens when the wiring is wrong. It gives the part of the
program that it needs, so a reader can start here and see the same line numbers. It mis-wires
`PlainCircle` to `RectangleAreaCalculator`, shows the program still compiles because wiring is lazy,
and carries that one mistake through three diagnostics: the raw `E0599` at the call site, naming
neither the missing field nor the provider; the `E0277` that `check_components!` moves to the wiring
site, spelling the field as a `Chars` list; and `cargo cgp check`, which leads with the missing
fields in English. It fixes the wiring, shows the check passing, and ends with an optional *How it
works* giving the hand-written equivalent of a check, which leaves `IsProviderFor` to the concept
page *Checking your wiring*.

## The teaching contract

**Objective.** A reader can define a component, write two named implementations that would otherwise
conflict, wire each context to the one it needs, compose implementations with a higher-order provider,
and say why each step was necessary.

**Prerequisites.** Basic Rust, with "some practice with traits" per the index. It does *not* assume
blanket implementations, coherence, or the orphan rule, and teaches coherence when it hits it. It
does not assume [Hello World](hello-world.md), though the two overlap.

**Register and shape.** First-principles, on a **value context** whose component targets `Self`:
`Rectangle` is the thing whose area is computed.

Payoffs, one per part, from basic to advanced. Each stays after the steps that motivate it, and a
part added later records its own:

- **Index**: the closing statement of what would fix both problems, parameter threading and methods
  tied to one type, which tells the reader what to look for.
- **Context-Generic Functions**: `PlainRectangle` and `ScaledRectangle` both use the same
  `rectangle_area` without knowing about each other.
- **Static Dispatch**: two payoffs. First, contexts that two blanket impls could not serve are each
  wired to their own named provider and both work, after the coherence error that motivates it. Then
  `ScaledAreaCalculator<Inner>` wraps another provider, teaching higher-order providers, the concept
  that covers what middleware and aspect-oriented programming do.
- **Checking and Debugging**: one mis-wiring through three diagnostics, ending with `cargo cgp check`
  naming the missing fields at the wiring site, where the raw error pointed at a correct line.

**Concept sequence.** Plain functions → concrete-context methods → `#[cgp_fn]` + `#[implicit]` →
`#[uses]` → *(optional desugaring)* → a second shape → the need for a unified trait → the coherence
error → `#[cgp_component]` → `#[cgp_impl]` → explicit provider calls → hand-written consumer impls →
`delegate_components!` → `#[use_provider]` → higher-order providers → lazy wiring → the call-site
failure → `check_components!` → `cargo cgp check` → *(optional desugaring)*.

The two orderings of the [tutorial guide](../writing-guides/tutorial.md#the-two-orderings) carry the
series and must not be disturbed: every step opens with code that is unsatisfactory for a stated
reason, and providers are called by name and the consumer trait implemented by hand before
`delegate_components!` replaces it.

**Level of explanation.** Deeper than Hello World but gated. Desugaring lives in marked optional
sections in Context-Generic Functions and is largely absent from Static Dispatch; `IsProviderFor`,
`DelegateComponent`, and the generated blanket impls are never named there, though the lookup they
perform is described as a table built and consulted at compile time.

**Vocabulary.** "Context", "consumer trait", "provider trait", "provider", "named implementation",
and "wiring", each introduced when it becomes necessary, matching
[vocabulary.md](../../communication-strategy/vocabulary.md).

Checking and Debugging extends the contract in one way, deliberately. `CanUseComponent` and
`IsProviderFor` appear there because the diagnostics it quotes name them, and a page about reading
errors cannot hide the errors' words. The optional desugaring says only that CGP generates both, and
links the concept page for the reason. `DelegateComponent` is still never named.

## How it relates to the knowledge base

The constructs are [`#[cgp_fn]`](../../cgp/reference/macros/cgp_fn.md),
[`#[implicit]`](../../cgp/reference/attributes/implicit.md),
[`#[uses]`](../../cgp/reference/attributes/uses.md),
[`#[derive(HasField)]`](../../cgp/reference/traits/has_field.md),
[`#[cgp_component]`](../../cgp/reference/macros/cgp_component.md),
[`#[cgp_impl]`](../../cgp/reference/macros/cgp_impl.md),
[`delegate_components!`](../../cgp/reference/macros/delegate_components.md), and
[`#[use_provider]`](../../cgp/reference/attributes/use_provider.md). The concepts, in the order the
series meets them, are [implicit arguments](../../cgp/concepts/implicit-arguments.md),
[impl-side dependencies](../../cgp/concepts/impl-side-dependencies.md),
[coherence](../../cgp/concepts/coherence.md),
[consumer and provider traits](../../cgp/concepts/consumer-and-provider-traits.md), and
[higher-order providers](../../cgp/concepts/higher-order-providers.md).

The [area calculation example](../../examples/area-calculation.md) is the series' verified
counterpart, following the same progression; draw code from its crate when revising, and keep the
two in step. The Scala comparison rests on
[implicit-parameters](../../related-work/implicit-parameters.md). The series follows the tutorial
playbook in [formats.md](../../communication-strategy/formats.md) for the working developer in
[readers.md](../../communication-strategy/readers.md).

## Where it diverges from current CGP

**Nothing.** One form needs care in a revision. Static Dispatch shows
`impl<Context> AreaCalculator for Context where Self: RectangleArea` before it simplifies to
`impl AreaCalculator`. This is deliberate. The page then says that the short form with `#[uses]` is
the one to write, as [writing-providers](../../cgp/guides/writing-providers.md) teaches.

## Maintaining it

The author wrote the first version of the index, Context-Generic Functions, and Static Dispatch. By
the author's decision of 2027-01-01, their examples, the order of their steps, and their key moments
stay, and the wording may change freely. Checking and Debugging takes ordinary revisions.

Preserve the two orderings above all. They make the series work, and an addition can break them
without looking wrong.

The series is sequential up to Static Dispatch, which continues the file of Context-Generic
Functions. Checking and Debugging brings its own program, with the version of the providers that
uses `RectangleArea` and `CircleArea`. Static Dispatch keeps the same version, because its later
steps call the two functions directly. The last page routes on to the [storage-backend
tutorial](storage-backend.md) for the same constructs on an application context.

**The code and the output are checked.** The website's [`example-code`
crate](../site.md#the-example-code-crate) has a file for each page under `tests/tutorials/`, with
one module for each step, and two fixtures under `tests/compile_fail/tutorials/`: the overlapping
implementations and the mis-wired circle. The quoted errors of Checking and Debugging come from runs
of the page's program: `cargo check` at the call, `cargo check` with the check, and
`cargo cgp check`. A revision that changes the program takes all three again. A plain `cargo check`
abbreviates the `Chars` list, and the blessed `.stderr` spells it out.

**A further tutorial on namespaces**, drawn from the
[social media app example](../../examples/social-media-app.md), is the natural next step. Namespaces
pay off only once a wiring table is long, and this series' table has one entry, so it needs a bigger
running example rather than a bolt-on section.
