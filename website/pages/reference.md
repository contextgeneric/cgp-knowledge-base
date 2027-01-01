# Reference

The reference is the site's canonical construct reference, with one page per named construct,
written from the internal reference.

- **URL:** <https://contextgeneric.dev/docs/reference/>
- **Source:** [docs/reference/](https://github.com/contextgeneric/contextgeneric.dev/tree/main/docs/reference)
- **Written from:** [cgp/reference/](../../cgp/reference/README.md), which stays the source of truth
- **Status:** Current
- **How it was made:** ported by an agent from [cgp/reference/](../../cgp/reference/README.md);
  level one of the four in [ai-disclosure.md](../../communication-strategy/ai-disclosure.md)

The [reference guide](../writing-guides/reference.md) holds the rules for these pages. The
[compile-errors page](compile-errors.md) and the [glossary](glossary.md) have records of their own.

## The directories

Every construct of `cgp` v0.8.0 has a page or a named place in one. The pages stand in directories
by kind, and [what is owed](#what-is-owed) gives the move into the guide's
[groups](../writing-guides/reference.md#the-groups). The counts below change when a page is added or
split.

- **`macros/`:** twenty-two pages; the three argument-free macros have no grammar section.
- **`attributes/`:** ten pages, including `#[default_impl(...)]`, `#[impl_generics(...)]`, and
  `#[prefix(...)]`.
- **`derives/`:** eight pages.
- **`components/`:** seventeen pages, one per component: `has_error_type`, `can_raise_error`,
  `can_wrap_error`, `has_type`, `has_runtime`, `has_runtime_type`, `runner`, and `send_runner`, plus
  a nine-page `handler/` subsection (`handler`, `computer`, `try_computer`, `producer`,
  `async_computer`, `computer_ref`, `try_computer_ref`, `handler_ref`, `async_computer_ref`) with
  its own overview. Each has a *Definition* section after its overview.
- **`providers/`:** fifty pages: sixteen singletons, including the five `With…` aliases
  (`WithContext`, `WithType`, `WithField`, `WithFieldRef`, `WithDelegatedType`), and the subsections
  `error/` (7), `handler/` (13), `dispatch/` (11), and `monad/` (3), each with an overview.
- **`traits/`:** fifty-eight construct pages in eleven importance-ordered subdirectories mirroring
  the internal trait families: `wiring` (3), `field-access` (7), `shape` (5), `builder` (7),
  `optional` (8), `variant` (7), `casting` (4), `type-level` (7), `namespace` (3), `formatting` (3),
  and `monad` (4). A top-level overview and one per subdirectory make twelve overviews; the group's
  `_category_.json` links the top-level one, and `sidebar_position` carries the ordering. Every
  trait page has a *Definition* section, and states where its traits are imported from.
- **`types/`:** eleven construct pages and an overview, flat with no subdirectory, in importance
  order: `phantom_data`, `field`, `index_type` (the `Index` type, renamed because `index.md` is the
  overview), `life`, the lists `cons`, `nil`, `either`, `void`, `chars`, and `path_cons`, and `mref`
  last. Each list family's explanation lives on its head cell (`Cons`, `Either`, `Chars`,
  `PathCons`). The overview frames `mref` as the one ordinary runtime type among the building
  blocks.

## The map from internal documents

A document of [cgp/reference/](../../cgp/reference/README.md) feeds the page with its file name, in
the subdirectory of the same kind or below it, as `traits/from_variant.md` feeds
`traits/variant/from_variant`. A change to the document goes to each of its pages. This table has
the documents that feed several pages, or a page of another name:

| Document | Pages under `docs/reference/` |
| --- | --- |
| `derives/derive_cgp_data` | `derives/`: `derive_cgp_data`, `derive_cgp_record`, `derive_cgp_variant` |
| `components/can_raise_error` | `components/`: `can_raise_error`, `can_wrap_error` |
| `components/has_runtime` | `components/`: `has_runtime`, `has_runtime_type` |
| `components/runner` | `components/`: `runner`, `send_runner` |
| `components/computer` | `components/handler/`: `computer`, `computer_ref`, `async_computer`, `async_computer_ref` |
| `components/try_computer` | `components/handler/`: `try_computer`, `try_computer_ref` |
| `components/handler` | `components/handler/`: `handler`, `handler_ref` |
| `providers/error_providers` | every page of `providers/error/` |
| `providers/handler_combinators` | every page of `providers/handler/` |
| `providers/dispatch_combinators` | every page of `providers/dispatch/` |
| `providers/monad_providers` | every page of `providers/monad/`, and every page of `traits/monad/` |
| `providers/with_provider` | `providers/`: `with_provider`, and the alias pages `with_context`, `with_type`, `with_field`, `with_field_ref`, `with_delegated_type` |
| `providers/use_context` | `providers/`: `use_context`, and the example of `with_context` |
| `providers/use_type` | `providers/`: `use_type`, and the example of `with_type` |
| `providers/use_field` | `providers/`: `use_field`, and the example of `with_field` |
| `providers/use_field_ref` | `providers/`: `use_field_ref`, and the wiring form and the example of `with_field_ref` |
| `providers/use_delegated_type` | `providers/`: `use_delegated_type`, and the wiring form and the example of `with_delegated_type` |
| `attributes/implicit` | `attributes/implicit`, and `traits/field-access/option_as_ref` |
| `traits/has_field` | `traits/field-access/`: `has_field`, `has_field_mut`, `field_getter`, `mut_field_getter`, `field_mapper`, and `derives/derive_has_field` |
| `traits/value_getter` | `traits/field-access/value_getter`, and `providers/`: `copy_field`, `clone_field` |
| `traits/has_fields` | `traits/shape/`: `has_fields`, `has_fields_ref`, `to_fields`, `to_fields_ref`, `from_fields`, and `derives/derive_has_fields` |
| `traits/has_builder` | every page of `traits/builder/` |
| `traits/optional_fields` | every page of `traits/optional/` |
| `traits/extract_field` | every page of `traits/variant/` but `from_variant` |
| `traits/cast` | every page of `traits/casting/` |
| `traits/map_type` | `traits/type-level/`: `map_type`, `map_type_ref`, `transform_map`, `transform_map_fields` |
| `traits/default_namespace` | every page of `traits/namespace/` |
| `types/path_cons` | `types/`: `path_cons`, and `traits/formatting/concat_path` |
| `macros/product` | `types/`: `cons`, `nil`, and `macros/product` |
| `macros/sum` | `types/`: `either`, `void`, and `macros/sum` |
| `macros/symbol` | `types/`: `chars`, `macros/symbol`, `traits/formatting/static_format`, and `traits/formatting/static_string` |
| `types/index` | `types/index_type`, since `index.md` is the overview there |

`types/phantom_data` has no document, and is written on the site. The rustdoc links the pages by
these names too, so a page that moves [keeps its address](../site.md#addresses-and-redirects).

## What to keep

- **The running example is the `Rectangle` area calculation** from [area
  calculation](../../examples/area-calculation.md), a value context whose component targets `Self`,
  because a reference page illustrates a construct rather than teaching a design. The groups on
  errors, logging, runtime choice, modules, and data take [the example of their
  subject](../../communication-strategy/voice.md#canonical-examples-diagrams-and-diffs).
- **The internal [guides](../../cgp/guides/README.md) reach the site through *When to use it* on the
  group pages.**
- **The anchors that posts and the rustdoc link,** which [the
  guide](../writing-guides/reference.md#anchors-to-keep) lists.

## Checks

- **Compile the code.** Every page with code has a file under `tests/reference/` in the
  [`example-code` crate](../site.md#the-example-code-crate), with a `check_components!` assertion
  per wired context. `UseFieldRef` has none, since its wireable example is on `with_field_ref`, and
  `use_delegated_type`'s covers only the direct form.

## What is owed

- **The pages have the form of v0.8.0.** Each explains its construct in six sections, often with a
  long overview before the code, and repeats what its neighbours say. The guide asks for 15 [group
  pages](../writing-guides/reference.md#the-group-page) and about 210 short [construct
  pages](../writing-guides/reference.md#the-construct-page), in directories by subject. The 23
  overview pages below the index give way to the group pages.
- **The index lists constructs by kind of item,** and *Crates, features, and imports* does not exist
  yet.
- **The constructs that [v0.9.0](../../releases/v0-9-0.md) adds have no page:** CGP modules, dyn
  providers, builder functions, `#[derive_dispatch]`, `#[handle_error]`, the error components with a
  context, the logging constructs, and the field providers among them. The rustdoc already links
  some of those pages.
- **The pages for what v0.9.0 changes describe v0.8.0.** They say that an owned implicit argument or
  getter clones its field, use the monads' old names, and show the earlier `#[cgp_auto_dispatch]`.
  `map_field`, `append_product`, `concat_product`, `contains_value`, and `lift_value` are the pages
  of traits that v0.9.0 removes.
