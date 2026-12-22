# Reference

The reference is the site's canonical construct reference, one page per named construct, ported from
the internal reference.

- **URL:** <https://contextgeneric.dev/docs/reference/>
- **Source:** [docs/reference/](https://github.com/contextgeneric/contextgeneric.dev/tree/main/docs/reference)
- **Written from:** [cgp/reference/](../../cgp/reference/README.md), which stays the source of truth
- **Status:** Current
- **How it was made:** ported by an agent from [cgp/reference/](../../cgp/reference/README.md);
  level one of the four in [ai-disclosure.md](../../communication-strategy/ai-disclosure.md)

The [reference guide](../writing-guides/reference.md) holds the rules for these pages. The
[compile-errors page](compile-errors.md) and the [glossary](glossary.md) have records of their own.

## The groups

Every construct of `cgp` v0.8.0 has a page or a named place in one. The counts below change when a
page is added or split.

- **`macros/`:** twenty-two pages; the three argument-free macros have no grammar section.
- **`attributes/`:** ten pages, including `#[default_impl(...)]`, `#[impl_generics(...)]`, and
  `#[prefix(...)]`.
- **`derives/`:** eight pages.
- **`components/`:** seventeen pages, one per component: `has_error_type`, `can_raise_error`,
  `can_wrap_error`, `has_type`, `has_runtime`, `has_runtime_type`, `runner`, and `send_runner`, plus
  a nine-page `handler/` subsection (`handler`, `computer`, `try_computer`, `producer`,
  `async_computer`, `computer_ref`, `try_computer_ref`, `handler_ref`, `async_computer_ref`) with
  its own overview. These use the guide's [built-in-component
  variant](../writing-guides/reference.md#the-layered-page).
- **`providers/`:** fifty pages: sixteen singletons, including the five `With…` aliases
  (`WithContext`, `WithType`, `WithField`, `WithFieldRef`, `WithDelegatedType`), and the subsections
  `error/` (7), `handler/` (13), `dispatch/` (11), and `monad/` (3), each with an overview.
- **`traits/`:** fifty-eight construct pages in eleven importance-ordered subdirectories mirroring
  the internal trait families: `wiring` (3), `field-access` (7), `shape` (5), `builder` (7),
  `optional` (8), `variant` (7), `casting` (4), `type-level` (7), `namespace` (3), `formatting` (3),
  and `monad` (4). A top-level overview and one per subdirectory make twelve overviews; the group's
  `_category_.json` links the top-level one, and `sidebar_position` carries the ordering. Every
  trait page carries the guide's [Definition
  section](../writing-guides/reference.md#the-layered-page) and states where its traits are imported
  from.
- **`types/`:** eleven construct pages and an overview, flat with no subdirectory, in importance
  order: `phantom_data`, `field`, `index_type` (the `Index` type, renamed because `index.md` is the
  overview), `life`, the lists `cons`, `nil`, `either`, `void`, `chars`, and `path_cons`, and `mref`
  last. Each list family's explanation lives on its head cell (`Cons`, `Either`, `Chars`,
  `PathCons`). The overview frames `mref` as the one ordinary runtime type among the building
  blocks.

## The map from internal documents

The mapping is one internal document to one or more pages, depending on the group. In `macros/`,
`attributes/`, `components/`, and `providers/` the file names match and most relative links port
unchanged. In `derives/`, `traits/`, and `types/` the site's [one page per named
construct](../writing-guides/reference.md#granularity) splits a family document across pages:
`traits/has_builder.md` feeds seven, `traits/extract_field.md` six, `traits/optional_fields.md`
eight. Each internal document names the pages it feeds in a note under its Source section. The
special cases:

- `derives/derive_cgp_record.md` and `derives/derive_cgp_variant.md` both come from
  [derive_cgp_data.md](../../cgp/reference/derives/derive_cgp_data.md).
- `cgp_provider.md` covers `#[cgp_new_provider]` too, the one surviving consolidation.
- The internal `type_level_spines.md` is split into one page per list type.
- The internal `chars.md`, which documents `Chars` and `Symbol`, feeds the `chars` page; the
  `Symbol` type stays on the [`Symbol!`](../../cgp/reference/macros/symbol.md) macro page.
- The internal `index.md` becomes `index_type.md`.
- `PhantomData` has no internal document; its page is authored on the site.
- `use_field.md` became `use_field`, `use_field_ref`, and `use_fields`.

## What to keep

- **The running example is the `Rectangle` area calculation** from [area
  calculation](../../examples/area-calculation.md), a value context whose component targets `Self`,
  because a reference page illustrates a construct rather than teaching a design.
- **The internal [guides](../../cgp/guides/README.md) reach the site through *When to use it*.**

## Checks

- **Compile the code.** Every page with code has a file under `tests/reference/` in the
  [`example-code` crate](../site.md#the-example-code-crate), with a `check_components!` assertion
  per wired context. `UseFieldRef` has none, since its wireable example is on `with_field_ref`, and
  `use_delegated_type`'s covers only the direct form.

## What is owed

- **The constructs that [v0.9.0](../../releases/v0-9-0.md) adds have no page:** CGP modules, dyn
  providers, builder functions, `#[derive_dispatch]`, `#[handle_error]`, the logging constructs, and
  the field providers among them.
- **The pages for what v0.9.0 changes describe v0.8.0.** They say that an owned implicit argument or
  getter clones its field, use the monads' old names, and show the earlier `#[cgp_auto_dispatch]`.
