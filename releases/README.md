# CGP release history

This directory holds one document per official CGP release: what it introduced, what it broke, and
**how much of it still stands today**, which is the question the whole section exists to answer. A construct
that shipped in v0.3.0 may be current, may have been renamed twice, or may have been deleted
outright, and an agent reading old code, an old blog post, or an old book chapter needs to know which
before it can interpret what it is looking at.

**Each release's history has two layers: this document and a page on the website's
[Release notes](https://contextgeneric.dev/docs/release-notes/).** The page lists the user-visible
changes and the steps to upgrade, for a reader moving to the release, and is dated and never
rewritten. This document is its finer-detail companion and stays current: it keeps the internal
changes, the names discarded during development, where the old changelog or a post was wrong, why
the release took its shape, and how much of it still stands. Every finding of a release's diff review
lands in one of the two, and the [release-notes guide](../website/writing-guides/release-notes.md)
says which.

## Why a release history is worth keeping

The rest of this base deliberately [documents the present](../AGENTS.md#document-the-present):
a reference document describes how a construct works now, with no trace of how it got there. That rule
keeps those documents readable, but it leaves a real gap, because CGP's public material is full of
history that a reader cannot date from the text alone. Almost every blog post on the
[website](../website/blog/README.md) predates the current release, the
[CGP Patterns book](https://patterns.contextgeneric.dev/) was last revised for v0.4.0, and
codebases in the wild are pinned to whatever version they adopted. Meeting `#[cgp_context]`,
`cgp_preset!`, or `HasAsyncErrorType` in any of them raises the same question, and this is where the
answer lives.

So this section is the base's one sanctioned home for the historical view. The rule elsewhere is
unchanged: a reference document still describes only current behavior, and a construct that no longer
exists is deleted from it rather than annotated. What a release document adds is the **timeline**:
when a construct arrived, what it was called at each point, and where it went.

## The removal ledger

The fastest way to date an unfamiliar construct is this table. Each row names something that shipped
in a release and no longer exists under that name, with where it went. Every entry is verified against
the [`cgp`](https://github.com/contextgeneric/cgp) source at the relevant tag.

| Construct | Shipped in | Fate |
|---|---|---|
| `#[derive_component]` | [v0.1.0](v0-1-0.md) | Renamed `#[cgp_component]` in [v0.2.0](v0-2-0.md) |
| `define_components!` | [v0.1.0](v0-1-0.md) | Renamed `cgp_preset!` in [v0.2.0](v0-2-0.md), removed in [v0.8.0](v0-8-0.md) |
| `HasField::Field` | [v0.1.0](v0-1-0.md) | Renamed `HasField::Value` in [v0.2.0](v0-2-0.md) |
| `HasInner` / `cgp-inner` | [v0.1.0](v0-1-0.md) | Removed in [v0.5.0](v0-5-0.md), superseded by `UseField` |
| `DelegateErrorRaiser` | [v0.1.0](v0-1-0.md) | Replaced by `UseDelegate` in [v0.2.0](v0-2-0.md) |
| `ProvideEyreError`, `RaiseStdError`, `RaiseDebugError`, `RaiseDisplayError` | [v0.1.0](v0-1-0.md) | Renamed `UseEyreError`, `RaiseEyreError`, `DebugEyreError`, `DisplayEyreError` in [v0.3.0](v0-3-0.md) |
| `HandleErrorsWithStdError` | [v0.1.0](v0-1-0.md) | Split into `UseBoxedStdError` and `RaiseBoxedStdError` in [v0.3.0](v0-3-0.md) |
| `Async`, `MaybeSend`, `MaybeSync`, `MaybeStatic` | [v0.2.0](v0-2-0.md) | `MaybeStatic` and the `'static` bound dropped in [v0.4.0](v0-4-0.md); the rest removed in [v0.5.0](v0-5-0.md) |
| `DelegateTo` | [v0.2.0](v0-2-0.md) | Renamed `UseDelegate` within [v0.2.0](v0-2-0.md) |
| `symbol!` (lowercase) | [v0.2.0](v0-2-0.md) | Renamed `Symbol!` in [v0.5.0](v0-5-0.md) |
| `cgp_type!` (function macro) | [v0.3.0](v0-3-0.md) | Became the `#[cgp_type]` attribute in [v0.4.0](v0-4-0.md) |
| `ErrorTypeComponent` / `ProvideErrorType` | [v0.3.0](v0-3-0.md) | Renamed `ErrorTypeProviderComponent` / `ErrorTypeProvider` in [v0.4.0](v0-4-0.md) |
| `RuntimeTypeComponent` / `ProvideRuntimeType` | [v0.3.0](v0-3-0.md) | Renamed `RuntimeTypeProviderComponent` / `RuntimeTypeProvider` in [v0.4.0](v0-4-0.md) |
| `HasAsyncErrorType`, `CanRaiseAsyncError`, `CanWrapAsyncError`, `HasAsyncRuntimeType` | [v0.3.0](v0-3-0.md)/[v0.3.1](v0-3-1.md) | Removed in [v0.5.0](v0-5-0.md) with `Async` |
| `HasComponents` | pre-[v0.4.0](v0-4-0.md) | Renamed `HasProvider` then `HasCgpProvider` in [v0.4.0](v0-4-0.md), removed in [v0.6.0](v0-6-0.md) |
| `#[trait_alias]` | [v0.4.0](v0-4-0.md) | Renamed `#[blanket_trait]` within [v0.4.0](v0-4-0.md) |
| `#[new_cgp_provider]` | [v0.4.0](v0-4-0.md) | Renamed `#[cgp_new_provider]` within [v0.4.0](v0-4-0.md) |
| `#[cgp_context]` | [v0.4.0](v0-4-0.md) | Deprecated in [v0.6.0](v0-6-0.md), removed in [v0.7.0](v0-7-0.md) |
| `cgp_preset!`, `#[cgp::re_export_imports]`, `IsPreset` | [v0.4.0](v0-4-0.md) | Removed in [v0.8.0](v0-8-0.md), superseded by [namespaces](../cgp/concepts/namespaces.md) |
| `#[wrap_provider]` | [v0.4.1](v0-4-1.md) | Removed in [v0.8.0](v0-8-0.md) with the rest of the preset system |
| `derive_delegate:` key of `#[cgp_component { … }]` | [v0.4.1](v0-4-1.md) | Became the separate `#[derive_delegate(...)]` attribute in [v0.8.0](v0-8-0.md) |
| `{Type}Of` type alias | [v0.4.0](v0-4-0.md) | Removed in [v0.7.0](v0-7-0.md), superseded by `#[use_type]` |
| `Char` | [v0.4.0](v0-4-0.md) | Renamed `Chars` in [v0.5.0](v0-5-0.md) |
| `ι` field abbreviation | [v0.4.0](v0-4-0.md) | Replaced by `ζ` in [v0.5.0](v0-5-0.md) |
| `#[cgp_dispatch]` | [v0.5.0](v0-5-0.md) | Renamed `#[cgp_auto_dispatch]` within [v0.5.0](v0-5-0.md) |
| `cgp-async`, `cgp-sync` | [v0.1.0](v0-1-0.md) | Removed in [v0.5.0](v0-5-0.md) with `Async` |
| `#[cgp_handler]` | [v0.4.2](v0-4-2.md) | Folded into `#[cgp_computer]`, which accepts `async` functions, in [v0.5.0](v0-5-0.md) |
| `Promote2`, `Promote3` | [v0.4.2](v0-4-2.md) | Removed in [v0.5.0](v0-5-0.md); `PromoteAsync<Promote<P>>` lifts a `Computer` to a `Handler` |
| `PartialFoo` generated types | [v0.4.2](v0-4-2.md) | Prefixed to `__PartialFoo` in [v0.5.0](v0-5-0.md) |
| `#[cgp_inherit]` | [v0.6.0](v0-6-0.md) | Removed in [v0.8.0](v0-8-0.md) with the presets it inherited from |
| `for_each_replace!` | [v0.2.0](v0-2-0.md) | Removed in [v0.4.0](v0-4-0.md) |
| `replace_with!` | [v0.2.0](v0-2-0.md) | Removed in [v0.8.0](v0-8-0.md) with the presets that expanded through it |
| `UseAnyhowError`, `UseEyreError`, `UseBoxedStdError` as type providers | [v0.3.0](v0-3-0.md) | Renamed `UseAnyhowErrorType`, `UseEyreErrorType`, `UseBoxedStdErrorType` in [v0.9.0](v0-9-0.md); the old names denote the backends' aggregate providers |
| A preset's struct `{Preset}` and traits `Is{Preset}`, `DelegatesTo{Preset}` | [v0.2.0](v0-2-0.md) | Replaced by the module `{Preset}` with `Provider` and `IsPreset` in [v0.4.0](v0-4-0.md) |
| `cgp-component-macro`, `cgp-component-macro-lib`, `cgp-field-macro`, `cgp-field-macro-lib` | [v0.1.0](v0-1-0.md) | Replaced by `cgp-macro` and `cgp-macro-lib` in [v0.4.0](v0-4-0.md) |
| Greek-letter type names (`π`, `ε`, `σ`, `θ`, `ω`, `δ`, then `ψ` and `ζ`) | [v0.4.0](v0-4-0.md), [v0.5.0](v0-5-0.md) | Removed in [v0.8.0](v0-8-0.md); the types keep only their English names |
| `ProvideType` / `TypeComponent` | pre-[v0.7.0](v0-7-0.md) | Renamed `TypeProvider` / `TypeProviderComponent` in [v0.7.0](v0-7-0.md) |
| `check_components! { Name for Context … }` and `delegate_and_check_components! { Name for Context; Table … }` | [v0.4.0](v0-4-0.md) | Changed in [v0.7.0](v0-7-0.md) to a bare context name with `#[check_trait(...)]`; the fused macro takes no separate table type |
| `#[use_type(Trait::Type)]` separator | [v0.7.0](v0-7-0.md) | Changed to `#[use_type(Trait.Type)]` in [v0.8.0](v0-8-0.md) |
| `#[use_type(@Context::Trait::Type)]` | [v0.7.0](v0-7-0.md) | Changed to `#[use_type(Trait.Type in Context)]` in [v0.8.0](v0-8-0.md) |
| `#[use_namespace]`, then `#[namespace]` | never released | Both are mid-development names for [v0.8.0](v0-8-0.md)'s `#[prefix]` |
| `ErrMonadic`, `ErrMonadicTrans`, `BindErr` | [v0.5.0](v0-5-0.md) | Renamed `AndThenMonadic`, `AndThenMonadicTrans`, `AndThen` in [v0.9.0](v0-9-0.md), in the module `monadic::and_then` |
| `OkMonadic`, `OkMonadicTrans`, `BindOk` | [v0.5.0](v0-5-0.md) | Renamed `OrElseMonadic`, `OrElseMonadicTrans`, `OrElse` in [v0.9.0](v0-9-0.md), in the module `monadic::or_else` |
| The `Compute{Method}` providers that `#[cgp_auto_dispatch]` generated per method | [v0.5.0](v0-5-0.md) | Removed in [v0.9.0](v0-9-0.md); the macro generates hidden walk traits instead |
| `AppendProduct`, `ConcatProduct` | [v0.8.0](v0-8-0.md) | Removed in [v0.9.0](v0-9-0.md); a trait of the program's own replaces them |
| `MapField` | [v0.4.0](v0-4-0.md) | Removed in [v0.9.0](v0-9-0.md); `FieldMapper` on `UseField<Tag>` stays |
| `IsOwned` | [v0.5.0](v0-5-0.md) | Removed in [v0.9.0](v0-9-0.md) |
| `FieldsExtractor` | [v0.4.2](v0-4-2.md) | Private since [v0.9.0](v0-9-0.md); a bound names the cast, such as `CanUpcast` |
| The feature `full` of `cgp-extra` | [v0.3.0](v0-3-0.md) | Removed in [v0.9.0](v0-9-0.md); `alloc` replaces it |
| `ContainsValue`, `LiftValue` | [v0.5.0](v0-5-0.md) | Replaced by `MonadLayer` in [v0.9.0](v0-9-0.md) |
| `#[cgp_auto_dispatch]` in `cgp-extra`'s prelude | [v0.5.0](v0-5-0.md) | Moved to `cgp-core`'s prelude in [v0.9.0](v0-9-0.md), without a re-export from `cgp-extra`; `cgp::prelude` keeps it |

Three constructs are still present but demoted rather than removed, which is a distinction worth
keeping: [`#[cgp_provider]` and `#[cgp_new_provider]`](../cgp/reference/macros/cgp_provider.md) work
but are what you read rather than write since
[`#[cgp_impl]`](../cgp/reference/macros/cgp_impl.md) arrived in [v0.6.0](v0-6-0.md);
[`UseDelegate`](../cgp/reference/providers/use_delegate.md) and
[`#[derive_delegate]`](../cgp/reference/attributes/derive_delegate.md) remain the mechanism CGP's own
error and handler components are defined with, but the `open` statement supersedes them for new code
as of [v0.8.0](v0-8-0.md); and getter traits remain useful in the narrow cases
[reading-context-fields](../cgp/guides/reading-context-fields.md) names, having lost the general case
to [`#[implicit]`](../cgp/reference/attributes/implicit.md) arguments in [v0.7.0](v0-7-0.md).

## The catalog

Thirteen documents, oldest first. Each names its git tag and date, links to its announcement post
and that post's [internal document](../website/blog/README.md), and closes with what still stands.

- [v0.1.0](v0-1-0.md): 2 September 2024. The first publication to crates.io, three months before the
  paradigm was announced. Components, wiring, fields, and errors are all recognizably present under
  older names.
- [v0.2.0](v0-2-0.md): 8 December 2024. The pre-launch cleanup: `#[derive_component]` becomes
  `#[cgp_component]`, and the type-level vocabulary (`Cons`/`Nil`, `Either`/`Void`, `Field`,
  `Product!`, `Sum!`) arrives essentially in its final form.
- [v0.3.0](v0-3-0.md): 8 January 2025. The first release after the public launch: abstract types,
  the getter macros, `CanWrapError`, and the error and runtime crates.
- [v0.3.1](v0-3-1.md): 16 January 2025. A patch release adding the async error aliases, all of which
  were removed two releases later.
- [v0.4.0](v0-4-0.md): 9 May 2025. The release that made CGP debuggable, and the largest by change
  count: `IsProviderFor`, `check_components!`, presets, `#[cgp_context]`, and the first
  datatype-generic support.
- [v0.4.1](v0-4-1.md): 14 June 2025. The `cgp-handler` crate, introducing the computation family
  that most of CGP's later abstractions are built on.
- [v0.4.2](v0-4-2.md): 7 July 2025. Extensible records and variants: the builder and visitor
  patterns, and safe enum upcasting and downcasting.
- [v0.5.0](v0-5-0.md): 12 October 2025. The stabilization release: `#[derive(CgpData)]`,
  `#[cgp_auto_dispatch]`, monadic computation, and the removal of the `Async` trait.
- [v0.6.0](v0-6-0.md): 26 October 2025. `#[cgp_impl]` and direct delegation on the context, which
  together are why current CGP reads like ordinary Rust.
- [v0.6.1](v0-6-1.md): 1 February 2026. Implicit context types, `#[check_providers]`, and associated
  types in getter traits.
- [v0.7.0](v0-7-0.md): 28 February 2026. The ergonomics release: `#[cgp_fn]`, `#[implicit]`,
  `#[uses]`, `#[extend]`, `#[use_provider]`, `#[use_type]`, and the removal of `#[cgp_context]`.
- [v0.8.0](v0-8-0.md): 18 November 2026. Namespaces and paths, the `open` statement, the removal of
  presets, and the adoption of `cargo-cgp`.
- [v0.9.0](v0-9-0.md): Easier error handling, through `#[handle_error]`'s magic methods and the
  error components with a context, whose providers read the context that raised the error.

There is **no v0.7.1**. It was planned as a minor namespace release, grew past that, and was
renumbered to v0.8.0; the announcement drafted under the old number is documented at
[website/blog/v0-8-0-release.md](../website/blog/v0-8-0-release.md).

## Release scope and sources

A document exists here for every tag in [`cgp`](https://github.com/contextgeneric/cgp) that names a
published version. Pre-release tags are test runs of a release and are not tracked, per the base's
[rule on versions](../AGENTS.md#document-official-versions); the work in them is
recorded against the release it shipped in.

Every claim in these documents is verified against the tag rather than taken from a summary, because
the summaries disagree with the code in at least three places. The repository's
[CHANGELOG.md](https://github.com/contextgeneric/cgp/blob/v0.7.0/CHANGELOG.md), removed once the release notes replaced it, headed its most recent
entry **"v0.6.2 (2026-03-01)"** for work that actually shipped as **v0.7.0 on 2026-02-28**: the
release was renumbered when its breaking changes were counted, and the heading was never updated. And
that same changelog credits v0.5.0 with a `MatchStr` trait that had already been deleted before the
tag was cut. And both the changelog and the v0.7.0 announcement say owned getter and implicit values
require `Copy` from that release, while the published macro still calls `.clone()` with no `Copy`
bound. Read the changelog for the shape of a release and the tagged source for what it contains.

## Adding a release document

When a version is tagged, add its document following the shape of the existing ones: a one-sentence
summary, a framed list of identifying facts that names its release-notes page, then **what it
introduced**, **what it changed or removed**, **the changes the release notes leave out**, and **how
it relates to the current release**. Update the removal ledger above with anything the release
renamed or deleted, add the entry to the catalog, register the document in
[../summary.md](../summary.md), and add or revise the announcement post's document under
[../website/blog/](../website/blog/README.md) so the two point at each other. There is no `AGENTS.md`
here: the base-wide [../AGENTS.md](../AGENTS.md) governs these documents, with the single exception
that this is the one section allowed to describe the past.

Each release of `cgp` also gets its notes page, written to the
[release-notes guide](../website/writing-guides/release-notes.md) in these steps:

1. **Before the tag**, write the page on the website's release branch from the source diff since the
   previous tag, the release document, and the post, as though the release had shipped, and add each
   finding the page leaves out to the document's section for them.
2. **On release day**, set the page's date to the crates.io publish date, check its tag, compare,
   and crates.io links, and record the tag's date in the document when it differs.
3. **Publish the page with the website**, before the release's GitHub Release, which holds one
   sentence and a link to the page.
4. **Register the page** in its record, [website/pages/release-notes.md](../website/pages/release-notes.md).

A `cargo-cgp` release follows the same steps from the tool's own diff, and has no document here. For
its first release, v0.1.0, the [cargo-cgp/](../cargo-cgp/README.md) section, which documents the
tool as it is, holds the finer detail; where a later release's detail lives is not yet chosen.
