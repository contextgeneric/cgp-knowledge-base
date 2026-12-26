# CGP Guides

This directory holds the *guides* to writing Context-Generic Programming code: documents that direct
the **choices** an author makes, rather than explaining what a construct is. Where the
[reference](../reference/README.md) tells you what a construct means and the
[concepts](../concepts/README.md) explain the ideas that tie constructs together, a guide answers
the question that comes up once you already understand the pieces: *given several ways to express
something, which should I use, and how do I evolve code from one form to another?* Two of the guides
answer a decision of a different kind: not which construct to reach for, but how to shape the
component itself, which is settled before any construct is chosen and is the harder decision to
revise afterwards.

## How guides differ from concepts, reference, and examples

The four sections answer four different questions, and a reader in a hurry can pick the one that
matches their need. A [reference document](../reference/README.md) answers "what does `#[prefix]`
mean and what does it expand to?" A [concept document](../concepts/README.md) answers "what is a
namespace, as an idea?" An [example](../../examples/README.md) answers "show me a namespace solving
a real problem end to end." A **guide** answers "my `delegate_components!` table has grown unwieldy;
what should I do about it, and in what order?" A guide is prescriptive: it recommends a default,
names the trade-offs of the alternatives, and often walks a concrete before/after refactoring so the
recommendation is grounded in real code rather than stated in the abstract.

A guide leans on the other three rather than restating them. It links to the reference for the exact
syntax of each construct it recommends, to the concepts for the mechanism behind a recommendation,
and to the examples for a fuller worked scenario. Keep the guide focused on the decision and the
migration path; when a guide finds itself explaining what a construct *is* at length, that
explanation belongs in the reference or a concept, linked from the guide.

## The catalog

The authoring rules for these documents live in [../writing-guide.md](../writing-guide.md). Each
guide below names a decision you face when writing CGP and walks through how to make it; the
[Summary](#summary) at the end condenses all of them into one cheat-sheet, so read it first for the
recommendations and follow a link for the full before/after mapping and the rules.

- [Choosing a component's shape](choosing-a-component-shape.md): what goes in the `Self` position,
  and whether the component targets `Self` or a type parameter; the decision that comes before every
  other one here, since it cannot be revised without a breaking change.
- [Sizing a component](sizing-a-component.md): which items belong in one component (the ones a
  single provider choice decides together, often one method and sometimes several), with the
  three costs of grouping unrelated decisions and how to split a trait that has.
- [Writing providers](writing-providers.md): `#[cgp_impl]` in consumer-trait shape, omitting the
  context parameter, instead of the inside-out provider forms.
- [Declaring a provider's dependencies](declaring-dependencies.md): `#[uses]` and `#[use_provider]`
  instead of hand-written `where` bounds.
- [Reading context fields](reading-context-fields.md): `#[implicit]` arguments instead of getter
  traits, for the fields of the context and of another argument.
- [Naming a type dependency](naming-a-type-dependency.md): where a type the implementation needs
  should live (inferred from a field with `#[impl_generics]`, or declared as an abstract type the
  context supplies), why a generic parameter on the trait is the form both exist to avoid, and a
  `#[cgp_module]` for concrete types that hold abstract ones.
- [Importing abstract types](importing-abstract-types.md): `#[use_type]` aliases and the
  concrete-type equality form instead of a supertrait plus `Self::Type`, and a `#[cgp_module]`'s
  types imported plain or open.
- [Adding method supertraits](method-supertraits.md): `#[extend]` instead of native `:` supertrait
  syntax.
- [Dispatching a component per type](dispatching-per-type.md): the `open` statement or a namespace
  instead of a `UseDelegate` table, and longer path keys instead of a `UseInputDelegate` table for a
  later parameter such as a handler's input.
- [Organizing wiring with namespaces and prefixes](namespaces-and-prefixes.md): keeping a growing
  `delegate_components!` table short with path prefixes, namespaces, and per-type defaults, worked
  as a refactoring of a real application.
- [Debugging CGP compile errors](debugging.md): reaching for
  [`cargo-cgp`](../reference/cargo-cgp.md) first (it traces the cause for you), then tracing a
  wiring failure by hand as the fallback: reading the error's shape, moving the error to the wiring
  site with checks, reducing to a minimal reproduction, inspecting the macro expansion, and a
  decoder for the errors you actually see.

## Summary

This section condenses every guide above into one quick reference. Read it for the recommendation
and the reason; follow a link when you need the full before/after mapping, the corner cases, or a
worked example.

**Write CGP that looks like ordinary Rust.** The explicit forms (an inside-out provider-trait
`impl`, `where`-clause dependencies, `<Self as Trait>::Type` abstract types, `UseDelegate` dispatch
tables) are exactly what the macros desugar to, so you keep reading them in generated code and older
codebases, but you should *write* the vanilla-looking form in all new code and reach for an explicit
form only when a construct genuinely cannot express the case. Each row below is one such shift:

| When you… | Prefer | Instead of |
|---|---|---|
| define a component ([guide](choosing-a-component-shape.md)) | an operation about the application, self-targeted on an environmental context, and a `Value` parameter only when the target type is one you do not own | inheriting whichever shape the last example you read used |
| decide which items go in one component ([guide](sizing-a-component.md)) | the items one provider choice decides together: a method, plus an associated type only that provider fixes | grouping decisions a context would want to make separately, as an entity trait does |
| write a provider ([guide](writing-providers.md)) | `#[cgp_impl]` with the header `impl Trait` (omit `for Context`, keep `self`/`Self`) | raw `#[cgp_provider]`/`#[cgp_new_provider]` in inside-out shape |
| require a trait on the context or an inner provider ([guide](declaring-dependencies.md)) | `#[uses(Trait)]` / `#[use_provider(P: Trait)]`: several traits comma-separated in one `#[uses]`, one `#[use_provider]` per inner provider; `#[uses]` covers ordinary Rust traits too (`#[uses(AsRef<[u8]>)]`) | hand-written `Self:`/`P: Trait<Self>` `where` bounds |
| read a value from the context's own field ([guide](reading-context-fields.md)) | an `#[implicit]` argument | a getter trait declared only to read it |
| read a field of another argument whose type is abstract or generic ([guide](reading-context-fields.md#read-an-arguments-fields-with-a-source)) | an `#[implicit(in request)]` argument | a getter trait on the argument's type, with a `where` bound for it |
| give a type the implementation needs a home ([guide](naming-a-type-dependency.md)) | `#[impl_generics]` while the type only flows through implicit arguments; an abstract type once it appears in a signature or two such types must agree | a generic parameter on the trait, which every caller and every intermediate has to declare and bound |
| name an abstract type ([guide](importing-abstract-types.md)) | `#[use_type(Trait.Type)]` + the bare alias (`Trait.Type in Context` for a foreign type, `{Type = Concrete}` to pin one, `{open Type}` to build a `#[cgp_module]` type's struct) | a `: Trait` supertrait + qualified `Self::Type`, or `where Context: Trait` + `Context::Type` |
| share a concrete type that holds abstract types ([guide](naming-a-type-dependency.md#concrete-types-that-hold-abstract-types)) | a `#[cgp_module]` that declares the type beside the functions that build and read it | a struct with a generic parameter per abstract type, or one over the context, whose derives demand the context's own `Clone` |
| add a non-type supertrait that contributes methods ([guide](method-supertraits.md)) | `#[extend(Trait)]` | native `: Supertrait` inheritance syntax |
| dispatch a generic-parameter component per type ([guide](dispatching-per-type.md)) | the `open` statement or a [namespace](namespaces-and-prefixes.md), with one path segment per dispatched parameter | `#[derive_delegate]` + a `UseDelegate` or `UseInputDelegate` nested table |
| dispatch a component's argument or context on an enum's variant ([reference](../reference/attributes/derive_dispatch.md)) | `#[derive_dispatch]` with `#[dispatch]` on the value, and `UseDispatch` wiring for the enum beside its payloads | a hand-written provider that matches the enum's variants |
| choose a component's provider at runtime ([reference](../reference/attributes/derive_dyn.md)) | `#[derive_dyn]` on the component, a field holding `dyn Dyn{Provider}<Context>`, `UseDyn<Tag>` wiring, and a `#[check_providers]` check of each selectable provider | a hand-written provider that matches on an enum or calls a `dyn Trait` field |

**When an explicit form is still right.** Keep a hand-written `where` clause for an
associated-type-equality bound on a trait you would not `#[use_type]` from (`Iterator<Item = u8>`,
`From<X>`), but move an *abstract-type* pin like `Self: HasErrorType<Error = AppError>` into the
`#[use_type]` equality form. Name the context explicitly (`impl<Context> Trait for Context`) only
for a lifetime or higher-ranked bound the sugar cannot carry, or reach for `#[cgp_getter]` only when
a context must choose per-wiring which field a getter reads. And a construct's own local associated
type stays qualified as `Self::Output` always; it is never a `#[use_type]` import.

**Keep a growing wiring table short with namespaces and prefixes**
([guide](namespaces-and-prefixes.md)). As component counts rise, group components under path
prefixes with `#[prefix(@path in DefaultNamespace)]`, forward a whole prefix to a bundle (which must
itself join the namespace when it is keyed by paths), lift a backend's provider choices into a
reusable namespace (via `#[default_impl]` or namespace body entries) so a context joins it with one
`namespace N;` line, and pull a separate concern's table in with a `for … in` loop. Two rules bite:
a context can only supply a path its namespace routes *to* but does not itself register (binding a
key the namespace registers is an `E0119` overlap), and a prefixed component's `#[default_impl]`
must live in the namespace's own crate.

**When a wiring fails to compile, run [`cargo-cgp`](../reference/cargo-cgp.md) first (it traces the
cause for you) and trace by hand only as a fallback** ([guide](debugging.md)). CGP wiring is lazy,
so one broken link surfaces as many errors on distant lines naming generated types; when you do read
the raw output yourself, read the failing *trait* (an unmet `IsProviderFor` means a dependency is
missing, a failed `DelegateComponent` means the lookup has no entry), move the error to the wiring
site with `check_components!`, and when a large program puzzles you, reduce it to the smallest
reproduction, or snapshot the expansion, rather than reasoning about coherence on paper.
