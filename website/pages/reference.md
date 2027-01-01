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

Every public name of `cgp` has a page or a named place in one. The pages stand in the directories
of the guide's [groups](../writing-guides/reference.md#the-groups), and keep the addresses from an
earlier order by kind, such as `reference/macros/cgp_fn`. The counts below change when a page is
added or split.

| Directory | Construct pages |
| --- | ---: |
| `components/` | 4 |
| `functions/` | 5 |
| `dependencies/` | 5 |
| `fields/` | 18 |
| `abstract-types/` | 7 |
| `wiring/` | 12 |
| `checking/` | 4 |
| `runtime-choice/` | 3 |
| `enum-dispatch/` | 3 |
| `namespaces/` | 10 |
| `error-handling/` | 18 |
| `logging/` | 12 |
| `handlers/`, in `components/` (15), `combinators/` (14), `dispatch/` (11), and `monads/` (6) | 46 |
| `extensible-data/`, in `shapes/` (14), `builder-functions/` (4), `builder-traits/` (7), `optional-fields/` (8), `extraction/` (7), `casts/` (4), and `maps/` (5) | 49 |
| `type-level/` | 14 |

Three pages stand beside the groups: *Crates, features, and imports*, the
[compile errors](compile-errors.md), and the [glossary](glossary.md). The index leads to all of
them.

- **The sidebar's order** is the order of the table, with the three other pages at the end.
- **The index starts from seven constructs,** the three for a function and the four of a component,
  and has one line for each group in the words of a reader's task. It has no code, because the page
  only leads to others. Its last part has four tables for the small names: those in a reader's code,
  the consumer and provider traits, the variants of a combinator, and those in expansions and
  errors. A new name without a page of its own gets a row there.
- **`crates-and-features.md` is the page *Crates, features, and imports*.** It owns the table of the
  modules, the complete list of the prelude's names apart from the macros, the name of the
  dependency, and the error of a derive without its trait. The group pages name the modules of their
  own constructs.
- **All groups have the form of the guide.** The code of a group page is in `tests/reference/`, in a
  file with the name of the group, such as `runtime_choice.rs`. That of `components/` is in
  `components_and_providers.rs`, because the addresses of an earlier order have a directory
  `components/` there. That of `handlers/components/` is in `handler_components.rs`, that of
  `handlers/combinators/` in `handler_combinators.rs`, that of `handlers/dispatch/` in
  `dispatch_combinators.rs`, and that of `handlers/monads/` in `monads.rs`.
- **`Window` and `Plate` are the contexts of `components/`,** with the providers `RectangleArea` and
  `CircleArea`. The page of `#[cgp_component]` lists the forms of a trait that do not work, and each
  one has a fixture `cgp_component_errors_*` that fails when the macro starts to accept it.
- **`Room` is the context of `dependencies/`,** with `ScaledArea<RectangleArea>` in its table and
  the function `carpet_cost`. The group page sets a need of the implementation against a promise of
  the trait, and the pages of the attributes link that part.
- **`fields/` has three tables of constructs,** since its page lists 18: those that a reader writes,
  the providers, and the traits behind them. The table of the argument types is on the page of
  `#[implicit]`, and the getter pages name only their differences from it.
- **`Window` and `Screen` are the contexts of `abstract-types/`,** one with `f64` and one with `u32`
  for `Scalar`. The group page owns the difference between a type and its key, the types that
  several contexts share under a prefix, and the error of a type that misses its bound. Tables use
  the `type` statement, and name the key through its module, as
  `type scalar_type_provider::Scalar = f64;`, since the trait stands beside the table.
- **`Planner`, `Estimator`, and `Exporter` are the contexts of `wiring/`.** The first has its own
  table, and the other two share `PlanComponents`. The group page owns the way a lookup ends and the
  shared table, and the page of `delegate_components!` owns each form. That page lists the refused
  forms with their messages, and each one has a fixture `delegate_components_errors_*`.
- **`Person` is the context of `checking/`,** with a provider that reads the field `name`. The group
  page owns the reason for a check, and the choice between the two macros. The page of
  `check_components!` has a table of the entries that compile and check nothing.
- **`WebShop`, `Kiosk`, and `Outlet` are the contexts of `namespaces/`,** with the paths
  `@shop.price` and `@shop.text`. The group page owns the way a component is found, the rule that
  entries are final, and the choice of a prefix. The page of `cgp_namespace!` owns the `namespace`
  statement and the loop, the page of `#[prefix]` the paths of CGP's own components, and the page
  of `Path!` the rule on names and types.
- **`type-level/` starts from an error.** The group page prints the message for a `Rectangle`
  without the field `width`, and has the table of the short and the long forms. Its code is in
  `type_level.rs`, and the program of the error is the fixture `type_level_missing_field`. Each page
  on a cell of a list, such as `Cons` and `Nil`, has an example of its own.
- **`hire` is the example of `extensible-data/`,** which moves the fields of a `Person` into an
  `Employee`, with an upcast of `RoundShape` into `Shape` beside it. Its page owns the choice
  between the parts. In `extensible-data/shapes/`, the group page walks the fields of a `Config`,
  and owns the choice between the derives. The page of `#[derive(CgpData)]` owns the rule on
  variants, the types that the derives refuse, and the wiring of an unfinished struct, which
  `builder-functions/` links. The page of `#[derive(HasFields)]` owns the shape of each struct and
  variant.
- **`stamp` is the example of `extensible-data/builder-traits/`,** which sets one field of any
  unfinished struct, and `parse_login` that of `extensible-data/optional-fields/`. The first page
  owns the states of a field and the choice between the traits, and the second the difference
  between the two kinds of builder. The page of `UpdateField` has the table of the three states.
  The page of `FinalizeBuild` has the choice between the three ends of a build, and that of
  `FinalizeOptional` the type `MissingField`.
- **`bail` is the example of `extensible-data/extraction/`,** which handles the variant `Failed` of
  any enum and returns the rest. Its page owns the rest of a match, the choice between the three
  ways to start one, and the errors that several of its pages have.
- **`handle` is the example of `extensible-data/casts/`,** which sends an `Event` to a handler for
  the keyboard or the mouse. Its page owns the difference between an upcast and a downcast, and the
  page of `CanDowncastFields` has the downcast of a borrowed enum.
- **`Trim` is the example of `extensible-data/maps/`,** which trims every field of a `Contact`. Its
  page has the table of the four markers, which the pages of `MapType` and `TransformMap` link.
- **The reading of a weather station is the example of `handlers/`.** The group page chains three
  functions, `parse_celsius`, `to_fahrenheit`, and `show_degrees`, and owns the choice between a
  handler and a component of one's own. In `handlers/components/`, the group page has the provider
  `Calibrate` of a `Station`, which reads a field. It owns the table of the components with their
  calls, the promotion for each kind of provider, and the codes that name several computations. The
  page of `#[cgp_computer]` owns the components that a function serves, and that of `ComputerRef`
  the limits of a borrowed input. The runners share the task `CleanCache`, and the page of
  `HasRuntime` has a clock.
- **In `handlers/combinators/`, the group page chains a file, a parser, and `Calibrate`.** It owns
  the rule that a chain has one kind, and the table of the single promotions. The table of the
  bundles is on the page of `handlers/components/`. The page of `PipeHandlers` owns the chains with
  a name, a value at the start, or a borrowed input, and that of `TryPromote` the step that handles
  an error.
- **`Reading` and `Settings` are the types of `handlers/dispatch/`.** The first is an enum with two
  variants of one payload type, and the second a struct that a station joins from parts. The group
  page owns the choice between a combinator and `UseDispatch` or builder functions, and the table of
  the errors for a wrong list. The page of `MatchWithValueHandlers` owns the input that is a
  reference, and that of `MatchFirstWithHandlers` the table of the short forms.
- **A parser that hands its text to the next one is the example of `handlers/monads/`.** The group
  page owns the markers, and the choice between a monad and `PipeHandlers`. The page of
  `PipeMonadic` owns the nested results and the components that can fail. The pages of
  `MonadicBind`, `MonadLayer`, and `MonadicTrans` build one monad for `Option` in three steps.
- **The pages of `UseDelegate` and `#[derive_delegate]` are for existing code.** The first shows how
  to replace a nested table with `open`, and the second the keys and the wrappers.
- **`parse_port` is the example of `error-handling/`.** The group page defines it, and the pages of
  the providers show only the wiring and the changed output. `serve` does the same in `logging/`,
  where the test function `printed` reads the lines of `tracing` from a run.
- **The enum of `enum-dispatch/` is called `AnyShape`,** because the component's type parameter is
  `Shape`. In `builder-functions/`, the group page defines `App` with its three steps, and the other
  pages chain them.
- **A file has the last part of its address as its name,** with one exception. The pages of the
  attribute `#[use_type]` and of the provider `UseType` are both in `abstract-types/`, so the
  provider's file is `use_type_provider.md`.
- **`type-level/index_type.md` is the page on `Index`,** because `index.md` is the group page.

## The map from internal documents

A document of [cgp/reference/](../../cgp/reference/README.md) feeds the page with its file name. The
page's address starts with the document's directory, and can have another part after it, as
`traits/from_variant.md` feeds `traits/variant/from_variant`. A change to the document goes to each
of its pages.

This table has the documents that feed several pages, or a page of another name. It names each page
by its address below `reference/`. A search of `docs/reference/` for the address finds the file,
because the page's `slug` holds it:

| Document | Addresses below `reference/` |
| --- | --- |
| `derives/derive_cgp_data` | `derives/`: `derive_cgp_data`, `derive_cgp_record`, `derive_cgp_variant` |
| `components/can_raise_error` | `components/`: `can_raise_error`, `can_wrap_error`, `can_raise_error_with_context`, `can_wrap_error_with_context` |
| `components/can_log` | `components/`: `can_log`, `can_log_with_context`, `can_filter_log` |
| `components/has_runtime` | `components/`: `has_runtime`, `has_runtime_type` |
| `components/runner` | `components/`: `runner`, `send_runner` |
| `components/computer` | `components/handler/`: `computer`, `computer_ref`, `async_computer`, `async_computer_ref` |
| `components/try_computer` | `components/handler/`: `try_computer`, `try_computer_ref` |
| `components/handler` | `components/handler/`: `handler`, `handler_ref` |
| `providers/error_providers` | every page of `providers/error/`, with `raise_error_without_context` and `wrap_error_without_context` |
| `providers/log_providers` | every page of `providers/log/` |
| `traits/impl_kind` | `traits/`: `error_impl_kind`, `display_impl_kind` |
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
| `types/index` | `types/index_type` |

`types/phantom_data` has no document, and is written on the site. The rustdoc links the pages by
these addresses too, so a page [keeps its address](../site.md#addresses-and-redirects) when it
moves.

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
  per wired context. The files of `UseFieldRef` and `UseDelegatedType` show the form without an
  alias. The form for a table is in those of `with_field_ref` and `with_delegated_type`.
- **Compare the crate with the pages** after a change to its public names: each public type, trait,
  and function of `cgp` is the title of a page, or has a row in the index's tables.

## What is owed

- **The author's reading of the index,** which the [review
  policy](../../communication-strategy/ai-disclosure.md#authorship-and-review-claims) asks for. It
  was written again for v0.9.0.
