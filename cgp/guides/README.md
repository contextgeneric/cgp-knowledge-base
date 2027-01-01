# CGP guides

A guide directs a choice that you make when you write CGP code: it recommends a default, names the
trade-offs of the alternatives, and mostly shows code before and after the change. [The
table](#summary) has every recommendation in one row each. Follow the link of a row for the reasons,
the full mapping, and the corner cases.

[The section's README](../README.md#how-it-is-organized) says how the other directories differ, and
[the writing guide](../writing-guide.md#concept-and-guide-documents) has the rules for a guide.

## Summary

Decide the shape and the size of a component first. They come before the choice of any construct,
and a later change of the shape breaks its users.

**Write CGP that looks like ordinary Rust.** The explicit forms (an inside-out provider-trait
`impl`, `where`-clause dependencies, `<Self as Trait>::Type` abstract types, `UseDelegate` dispatch
tables) are exactly what the macros desugar to, so you keep reading them in generated code and older
codebases, but you should *write* the vanilla-looking form in all new code and reach for an explicit
form only when a construct genuinely cannot express the case. Most rows below are such a shift:

| When you… | Prefer | Instead of |
|---|---|---|
| define a component ([guide](choosing-a-component-shape.md)) | an operation about the application, self-targeted on an environmental context, and the data as a parameter when the operation needs the application beside it or applications treat it differently | inheriting whichever shape the last example you read used |
| decide which items go in one component ([guide](sizing-a-component.md)) | the items one provider choice decides together: a method, plus an associated type only that provider fixes | grouping decisions a context would want to make separately, as an entity trait does |
| write a provider ([guide](writing-providers.md)) | `#[cgp_impl]` with the header `impl Trait` (omit `for Context`, keep `self`/`Self`) | raw `#[cgp_provider]`/`#[cgp_new_provider]` in inside-out shape |
| require a trait on the context or an inner provider ([guide](declaring-dependencies.md)) | `#[uses(Trait)]` / `#[use_provider(P: Trait)]`: several traits or providers comma-separated in one attribute; `#[uses]` covers ordinary Rust traits too (`#[uses(AsRef<[u8]>)]`) | hand-written `Self:`/`P: Trait<Self>` `where` bounds |
| read a value from the context's own field ([guide](reading-context-fields.md)) | an `#[implicit]` argument | a getter trait declared only to read it |
| read a field of another argument whose type is abstract or generic ([guide](reading-context-fields.md#read-an-arguments-fields-with-a-source)) | an `#[implicit(in request)]` argument | a getter trait on the argument's type, with a `where` bound for it |
| give a type the implementation needs a home ([guide](naming-a-type-dependency.md)) | `#[impl_generics]` while the type only flows through implicit arguments; an abstract type once it appears in a signature or two such types must agree | a generic parameter on the trait, which every caller and every intermediate has to declare and bound |
| name an abstract type ([guide](importing-abstract-types.md)) | `#[use_type(Trait.Type)]` + the bare alias (`Trait.Type in Context` for a foreign type, `{Type = Concrete}` to pin one, `{open Type}` to build a `#[cgp_module]` type's struct) | a `: Trait` supertrait + qualified `Self::Type`, or `where Context: Trait` + `Context::Type` |
| share the choice of abstract types between contexts ([guide](namespaces-and-prefixes.md#sharing-abstract-types-under-a-prefix)) | a common `#[prefix]` on the types, and one entry that forwards it to a bundle of `type` statements, as `@app.types: AppTypes` | the same `type` statements in every context, or a `UseDelegatedType` table |
| give a context's field a type that the context chooses ([guide](abstract-types-in-fields.md)) | `Amount<App>` or `<App as HasQuantityType>::Quantity`, with another field last, or the concrete type | an abstract type as the last field, or a type trait with `Send` as its supertrait, which overflow (`E0275`) |
| share a concrete type that holds abstract types ([guide](naming-a-type-dependency.md#concrete-types-that-hold-abstract-types)) | a `#[cgp_module]` that declares the type beside the functions that build and read it | a struct with a generic parameter per abstract type, or one over the context, whose derives demand the context's own `Clone` |
| add a non-type supertrait that contributes methods ([guide](method-supertraits.md)) | `#[extend(Trait)]` | native `: Supertrait` inheritance syntax |
| dispatch a generic-parameter component per type ([guide](dispatching-per-type.md)) | the `open` statement or a [namespace](namespaces-and-prefixes.md), with one path segment per dispatched parameter | `#[derive_delegate]` + a `UseDelegate` or `UseInputDelegate` nested table |
| dispatch a component's argument or context on an enum's variant ([reference](../reference/attributes/derive_dispatch.md)) | `#[derive_dispatch]` with `#[dispatch]` on the value, and `UseDispatch` wiring for the enum beside its payloads | a hand-written provider that matches the enum's variants |
| choose a component's provider at runtime ([reference](../reference/attributes/derive_dyn.md)) | `#[derive_dyn]` on the component, a field holding `dyn Dyn{Provider}<Context>`, `UseDyn<Tag>` wiring, and a `#[check_providers]` check of each selectable provider | a hand-written provider that matches on an enum or calls a `dyn Trait` field |
| keep a growing wiring table short ([guide](namespaces-and-prefixes.md)) | path prefixes, a bundle or a namespace that contexts share, and defaults by type | one entry per component in every context |
| find out why a wiring does not compile ([guide](debugging.md)) | [`cargo cgp check`](../../cargo-cgp/reference/usage.md), which traces the cause, then a check at the wiring site and a smaller program | reading the raw cascade from top to bottom |

**When an explicit form is still right.** Keep a hand-written `where` clause for an
associated-type-equality bound on a trait you would not `#[use_type]` from (`Iterator<Item = u8>`,
`From<X>`), but move an *abstract-type* pin like `Self: HasErrorType<Error = AppError>` into the
`#[use_type]` equality form. Name the context (`impl<Context> Trait for Context`) for an `unsafe`
component trait, and otherwise only when a name reads better, since the short header takes every
bound on `Self`. Use `#[cgp_getter]` only when a context must choose per-wiring which field a
getter reads. And a construct's own local associated type stays qualified as `Self::Output`
always; it is never a `#[use_type]` import.
