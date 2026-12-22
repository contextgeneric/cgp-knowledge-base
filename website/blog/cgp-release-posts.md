# The release posts from v0.3.0 to v0.7.0

The posts that announced each `cgp` release between the launch and v0.8.0. Each release's document
says what it shipped and how much survives, so this record holds only what is particular to the
post.

All seven are **Historical** and tagged `release`:

| Post | URL | Published |
| --- | --- | --- |
| [v0.3.0](#v030) | <https://contextgeneric.dev/blog/v0-3-0-release> | 2025-01-09 |
| [v0.4.0](#v040) | <https://contextgeneric.dev/blog/v0-4-0-release> | 2025-05-09 |
| [v0.4.1](#v041) | <https://contextgeneric.dev/blog/v0-4-1-release> | 2025-06-14 |
| [v0.5.0](#v050) | <https://contextgeneric.dev/blog/v0-5-0-release> | 2025-10-12 |
| [v0.6.0](#v060) | <https://contextgeneric.dev/blog/v0-6-0-release> | 2025-10-26 |
| [v0.6.1](#v061) | <https://contextgeneric.dev/blog/v0-6-1-release> | 2026-02-01 |
| [v0.7.0](#v070) | <https://contextgeneric.dev/blog/v0.7.0-release> | 2026-02-28 |

Each post's code predates some of [the shared breaking
changes](README.md#reading-the-drift-at-a-glance). Leave every post alone, and take current code
from the reference.

## v0.3.0

[Release document](../../releases/v0-3-0.md). The post announces abstract types, the getter macros,
`CanWrapError`, and the error and runtime crates, and its first half summarizes three chapters of
the patterns book. Nearly all its code is dead syntax.

- **Unique drift:** `cgp_type!` is now [`#[cgp_type]`](../../cgp/reference/macros/cgp_type.md), its
  generated names follow another convention, and `HasComponents` is gone. `UseFields` still exists
  but is no longer the usual getter wiring.
- **Worth knowing:** it records that the launch audience read CGP as a dependency-injection
  framework.

## v0.4.0

[Release document](../../releases/v0-4-0.md). The post announces the release that made CGP
debuggable, with `IsProviderFor`, `CanUseComponent`, and `check_components!`, then introduces
presets at length.

- **Unique drift:** `check_components! { CanUsePerson for Person { … } }` became a bare context name
  with an optional `#[check_trait(…)]` in v0.7.0. The `ι` of the Greek letters became `ζ`, and
  `Char` became `Chars`.
- **A stale name:** one example is annotated `#[trait_alias]`, the development name of
  `#[blanket_trait]`, which no release carries.
- **Worth reusing:** the account of why `IsProviderFor` exists is still accurate and clear.

## v0.4.1

[Release document](../../releases/v0-4-1.md). A short note that introduces the `cgp-handler` crate,
whose `Code` parameter was made for [Hypershell](hypershell-release.md).

- **Unique drift:** `CanHandle` no longer names `HasAsyncErrorType`, and the family has grown well
  past three components, as [handlers](../../cgp/concepts/handlers.md) describes.
- **A dead link:** it links `CHANGELOG.md` on `main`, which `cgp` no longer has. The [release
  notes](https://contextgeneric.dev/docs/release-notes/cgp/v0.4.1) hold the changes.

## v0.5.0

[Release document](../../releases/v0-5-0.md). The post covers `#[derive(CgpData)]`,
`#[cgp_auto_dispatch]`, the optional builder, monadic computation, and the removal of `Async`.

- **Unique drift:** the brace form `#[cgp_component { provider: …, derive_delegate: … }]` no longer
  parses `derive_delegate`, which is an attribute of its own.
- **Before repeating it:** the claim that Return Type Notation is not close to stabilizing was true
  then and needs a check. The proxy trait that the post calls temporary is CGP's current answer.
- **Transitional advice:** copying `Async` locally still works, for a version-old codebase only.
- **Worth reusing:** its section on removing `Async` is the project's fullest published prose on
  `Send` bounds. [Recovering `Send` bounds](../../cgp/concepts/send-bounds.md) holds the reasoning
  in current form.

## v0.6.0

[Release document](../../releases/v0-6-0.md). The post covers `#[cgp_impl]`, direct delegation on
the context, and the removal of `HasCgpProvider`.

- **Unique drift:** `#[cgp_inherit]` went with the presets. The consumer trait's blanket impl was
  simplified again in v0.7.0, so the generated code it shows is one revision old. Its examples write
  `for Context`, which v0.6.1 made unnecessary.
- **Worth knowing:** it is the only published account of why `HasCgpProvider` existed. Read it
  before anyone proposes shared context providers again. Its `Hash` example shows CGP added to an
  existing trait without breaking an impl.

## v0.6.1

[Release document](../../releases/v0-6-1.md). The post covers implicit context types,
`#[check_providers]`, and associated types in getter traits, all still current.

- **Quote only the "after" side.** Half its code is deliberately old.
- **Unique drift:** an inner provider's bound now uses `#[use_provider]`, and an abstract type is
  imported with `#[use_type]`.
- **An AI disclaimer** at its top, which no other post has, says that Claude Haiku co-authored it.
- **Worth reusing:** its account of `#[check_providers]` is the clearest published one.

## v0.7.0

[Release document](../../releases/v0-7-0.md). The post covers `#[cgp_fn]`, `#[implicit]`, `#[uses]`,
`#[extend]`, `#[use_provider]`, and `#[use_type]`, and the removal of `#[cgp_context]`. Its code is
the closest of these to current CGP, so expect it to be copied.

- **The line most likely to be copied wrong:** `#[use_type(HasScalarType::Scalar)]`. Current syntax
  separates with `.`, as in `#[use_type(HasScalarType.Scalar)]`.
- **A claim that was never true of the release:** the post says that owned getter and implicit
  values "now require `Copy` rather than `Clone`". Through v0.8.0 the macro called `.clone()` and
  required `Clone`. Since v0.9.0, a bare owned argument [copies its
  field](../../cgp/reference/attributes/implicit.md).
- **A consequence it misplaces:** the ambiguity of a static call with both traits in scope, `E0034`,
  also occurs on v0.6.0 and v0.6.1.
- **A slip:** `type Scalar: Mul<Output = Scalar> + Copy;` names `Scalar` bare inside its own
  definition.
- **Worth reusing:** the distinction it draws between Scala's scope-based resolution and CGP's named
  fields, grounded in [implicit parameters](../../related-work/implicit-parameters.md). An answer to
  that question now starts with what CGP does, as
  [claims.md](../../communication-strategy/claims.md#the-objections-readers-bring) asks.
