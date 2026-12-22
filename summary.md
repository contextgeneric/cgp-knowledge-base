# Summary of every document

This file lists **every markdown file in the knowledge base**, deeply nested ones included, with a
one-line summary of what each holds. Read it first: it is the fastest way to learn the whole contents
at once and to pick the few documents a task actually needs, without opening a directory at a time.
The section `README.md` files carry the fuller framing and the reasoning behind each grouping; this
is an index, not a second set of introductions.

Every document added, removed, renamed, or repurposed is reflected here in the same change, per
[AGENTS.md](AGENTS.md). An entry that no longer matches its document is a bug in the change that made
it stale.

## Top level

- [README.md](README.md) — what the knowledge base is, why the ecosystem's documentation is
  consolidated here, a summary of every top-level directory, and what an outside agent that only
  reads the base needs to know.
- [AGENTS.md](AGENTS.md) — the authoring and maintenance rules for the whole base: the
  synchronization rule, verifying against the source, document-the-present, documenting official
  versions and never pre-releases, the rules that follow from this repository being public, how
  links are written, the separate owners of project facts (`projects/`) and CGP patterns (`cgp/`,
  `examples/`) and matching a project's documented branch, registering a document, the prose
  mechanics, the committing rule, keeping each section in step with its source, and the index of
  the section writing guides; it also governs `releases/`, which has no rules of its own.
- [summary.md](summary.md) — this file.
- [sibling-projects.md](sibling-projects.md) — the member projects, their repositories, the revision
  of each to read, and the rules for finding a sibling locally versus linking to it.

## `cgp/`

- [cgp/README.md](cgp/README.md) — what this member section documents, why prose beats reading the
  proc-macro source, and how its five parts divide.
- [writing-guide.md](cgp/writing-guide.md) — the rules for writing the reference, concept, and guide
  documents: keeping a document in step with its construct, the authoring conventions, the reference
  document shape and its Syntax Grammar notation, what a concept and a guide each owe, naming the
  context shape an example wires, and reviewing a document.

### `cgp/reference/`

- [cgp/reference/README.md](cgp/reference/README.md) — the construct index: a grouped summary of
  every documented construct, the directory layout, and where a new document goes.
- [cgp/reference/cargo-cgp.md](cgp/reference/cargo-cgp.md) — CGP's error toolchain from a user's
  side: what `cargo cgp check` rewrites, how to read its `[CGP-Exxx]` output, and the `expand`
  command.

#### `cgp/reference/macros/`

- [async_trait.md](cgp/reference/macros/async_trait.md) — rewrite a trait's `async fn` declarations
  into the lint-clean `-> impl Future` form CGP's async methods use.
- [blanket_trait.md](cgp/reference/macros/blanket_trait.md) — generate a blanket impl from a trait
  with default methods and supertrait dependencies.
- [cgp_auto_dispatch.md](cgp/reference/macros/cgp_auto_dispatch.md) — implement a plain per-type
  trait for every extensible enum, by walking its variants and calling the payload's own impl.
- [cgp_auto_getter.md](cgp/reference/macros/cgp_auto_getter.md) — define a getter as a blanket impl
  over `HasField`, keyed by the method name.
- [cgp_builder.md](cgp/reference/macros/cgp_builder.md) — chain builder steps into a composite
  builder, with initializer, finalizing, and branching composites and the attributes it accepts.
- [cgp_component.md](cgp/reference/macros/cgp_component.md) — the foundational macro: turn one trait
  into a component (consumer trait, provider trait, marker, blanket impls), and how trait and method
  attributes such as `#[track_caller]` carry onto the generated items.
- [cgp_computer.md](cgp/reference/macros/cgp_computer.md) — define a `Computer` provider from a
  function, with the promotion tables that answer the rest of the handler family.
- [cgp_fn.md](cgp/reference/macros/cgp_fn.md) — define a trait with a single blanket implementation
  straight from a function; also documents `#[impl_generics]`.
- [cgp_getter.md](cgp/reference/macros/cgp_getter.md) — define a getter as a full component, so its
  source field is chosen by wiring.
- [cgp_impl.md](cgp/reference/macros/cgp_impl.md) — write a provider in consumer-trait shape, the
  idiomatic form; includes the `#[cgp_impl(Self)]` direct-impl form.
- [cgp_module.md](cgp/reference/macros/cgp_module.md) — turn an inline module into one blanket trait,
  with hidden module types over the abstract types and their aliases over the context.
- [cgp_namespace.md](cgp/reference/macros/cgp_namespace.md) — define a reusable, inheritable wiring
  table; also documents the `#[prefix(...)]` registration attribute, and which of
  `delegate_components!`'s shared body forms mean something here.
- [cgp_new_provider.md](cgp/reference/macros/cgp_new_provider.md) — `#[cgp_provider]` that also
  declares the provider struct.
- [cgp_producer.md](cgp/reference/macros/cgp_producer.md) — define a `Producer` provider from an
  input-free function.
- [cgp_provider.md](cgp/reference/macros/cgp_provider.md) — write a provider by implementing the
  provider trait directly, with `IsProviderFor` derived from the same bounds.
- [cgp_type.md](cgp/reference/macros/cgp_type.md) — define an abstract-type component, layering a
  `UseType` impl over `#[cgp_component]`.
- [check_components.md](cgp/reference/macros/check_components.md) — assert at compile time that a
  context can use each listed component; covers `#[check_providers]` and `#[check_trait]`.
- [delegate_and_check_components.md](cgp/reference/macros/delegate_and_check_components.md) — wire
  and check in one macro, which of the shared syntax forms the check derivation reads, the
  `#[check_params]`/`#[skip_check]` per-entry attributes and how they merge on a list key, and why the
  macro is wrong for an aggregate provider.
- [delegate_components.md](cgp/reference/macros/delegate_components.md) — build a context's wiring
  table, exhaustively: the `new` aggregate form and generic lists, the three operators (`:`, `->`,
  `=>`), the three key forms with the `[…]`/`{…}` path groups, the two value forms, the three
  statements (`open`, `namespace`, `for`), `open` keys that dispatch on any of a component's type
  parameters, and how they all combine in one block.
- [enum.md](cgp/reference/macros/enum.md) — `Enum!`, an enum's `HasFields` shape written as the body
  of an enum declaration.
- [path.md](cgp/reference/macros/path.md) — the type-level path macro behind namespaces and
  redirected lookups.
- [product.md](cgp/reference/macros/product.md) — the type-level list type `Product!` and its
  value-level `product!`.
- [struct.md](cgp/reference/macros/struct.md) — `Struct!`, a struct's `HasFields` shape written as the
  body of a struct declaration, named or tuple.
- [sum.md](cgp/reference/macros/sum.md) — the type-level sum `Sum!`, the dual of `Product!`.
- [symbol.md](cgp/reference/macros/symbol.md) — the type-level string used as a field-name tag.

#### `cgp/reference/attributes/`

- [bounds.md](cgp/reference/attributes/bounds.md) — declare the bounds of a `#[cgp_module]` type's
  associated type, which every consumer may use.
- [builder.md](cgp/reference/attributes/builder.md) — make a `#[cgp_fn]` or `#[cgp_module]` function
  also a field, record, or initializer builder step over a partial record.
- [default_impl.md](cgp/reference/attributes/default_impl.md) — register a `#[cgp_impl]` provider as
  a namespace's default for a type or path key, from the provider's own definition.
- [derive_delegate.md](cgp/reference/attributes/derive_delegate.md) — generate the `UseDelegate`
  dispatcher impl for a component generic over a parameter (the legacy dispatch path).
- [derive_dispatch.md](cgp/reference/attributes/derive_dispatch.md) — dispatch the value each
  method marks with `#[dispatch]` on its enum variant: the shapes it accepts and rejects, the walk
  and the `UseDispatch` impl it generates, and its lifetime and `Send` limits.
- [derive_dyn.md](cgp/reference/attributes/derive_dyn.md) — let a context choose a component's
  provider at runtime: the dyn-compatible trait, its `AsDyn` impl, the `UseDyn` provider, and the
  items it rejects.
- [extend.md](cgp/reference/attributes/extend.md) — add supertrait bounds to a generated trait, the
  preferred way to import a supertrait that contributes methods.
- [extend_where.md](cgp/reference/attributes/extend_where.md) — add `where` predicates to a
  `#[cgp_fn]` trait's own definition rather than only its impl.
- [finalize.md](cgp/reference/attributes/finalize.md) — finish a `#[cgp_builder]` function's build
  into the context, running its body in a closure.
- [generics.md](cgp/reference/attributes/generics.md) — give a `#[cgp_module]`'s traits lifetime,
  type, and const parameters, which its functions and types may name.
- [handle_error.md](cgp/reference/attributes/handle_error.md) — raise and wrap the abstract error
  of a `#[cgp_fn]` function or a `#[cgp_impl]` provider through the magic methods `raise_error!`,
  `.raise_error()`, `.wrap_error()`, and `.raise_and_wrap_error()`, defining *magic method*.
- [handle_log.md](cgp/reference/attributes/handle_log.md) — log from a `#[cgp_fn]` function or a
  `#[cgp_impl]` provider through the magic macros `log_trace!` to `log_error!` and `log_any_level!`,
  each a `CanFilterLog` check and a `CanLog` call.
- [impl_generics.md](cgp/reference/attributes/impl_generics.md) — declare a generic parameter on a
  `#[cgp_fn]` impl alone, inferred from the field an implicit argument reads.
- [implicit.md](cgp/reference/attributes/implicit.md) — source a function argument from a
  context field, with `CopyField`/`CloneField` getters, owned copy-only reads, and
  `as_ref`/option/slice/`MRef`/mutable access rules.
- [prefix.md](cgp/reference/attributes/prefix.md) — register a component into a namespace under a
  type-level path prefix, from the component's own trait.
- [use_builder.md](cgp/reference/attributes/use_builder.md) — declare one chain of builder steps
  for a `#[cgp_builder]` function, binding the outputs it names.
- [use_provider.md](cgp/reference/attributes/use_provider.md) — complete an inner provider's bound in
  a higher-order provider by filling in the context argument.
- [uses.md](cgp/reference/attributes/uses.md) — import `Self` trait bounds, reading like a `use`
  statement.
- [use_type.md](cgp/reference/attributes/use_type.md) — import an abstract associated type as a bare
  alias, including the equality form that pins it to a concrete type and the open import of a
  `#[cgp_module]` type.

#### `cgp/reference/derives/`

- [derive_build_field.md](cgp/reference/derives/derive_build_field.md) — builder support for a record.
- [derive_cgp_data.md](cgp/reference/derives/derive_cgp_data.md) — the umbrella extensible-data
  derive, with the wiring its partial types forward to the type.
- [derive_cgp_record.md](cgp/reference/derives/derive_cgp_record.md) — the struct-specific extensible-
  data derive.
- [derive_cgp_variant.md](cgp/reference/derives/derive_cgp_variant.md) — the enum-specific extensible-
  data derive.
- [derive_extract_field.md](cgp/reference/derives/derive_extract_field.md) — extractor support for a
  variant.
- [derive_from_variant.md](cgp/reference/derives/derive_from_variant.md) — generic construction of an
  enum from a named variant.
- [derive_has_field.md](cgp/reference/derives/derive_has_field.md) — per-field accessors keyed by
  `Symbol!`/`Index`.
- [derive_has_fields.md](cgp/reference/derives/derive_has_fields.md) — the whole-struct or whole-enum
  field-list view.

#### `cgp/reference/components/`

- [can_log.md](cgp/reference/components/can_log.md) — `CanLog`, `CanLogWithContext`, and
  `CanFilterLog`, which record a log call per level, without and with a receiver, and answer first
  whether it is wanted.
- [can_raise_error.md](cgp/reference/components/can_raise_error.md) — raising and wrapping a source
  error into the context's abstract error type, without and with a context.
- [computer.md](cgp/reference/components/computer.md) — the synchronous, infallible transform and its
  by-reference and async variants.
- [handler.md](cgp/reference/components/handler.md) — the general async, fallible, error-aware
  computation component.
- [has_error_type.md](cgp/reference/components/has_error_type.md) — the abstract error type every
  fallible CGP trait names.
- [has_common_log_fields.md](cgp/reference/components/has_common_log_fields.md) — the fields a
  context adds to every log call made with a receiver.
- [has_runtime.md](cgp/reference/components/has_runtime.md) — the abstract runtime type and its
  accessor.
- [has_type.md](cgp/reference/components/has_type.md) — CGP's built-in abstract-type component.
- [producer.md](cgp/reference/components/producer.md) — the input-free production component.
- [runner.md](cgp/reference/components/runner.md) — the task-running components `CanRun`/`CanSendRun`.
- [try_computer.md](cgp/reference/components/try_computer.md) — the fallible computer.

#### `cgp/reference/providers/`

- [as_dyn.md](cgp/reference/providers/as_dyn.md) — the value form of a provider, which implements a
  `#[derive_dyn]` component's dyn-compatible trait and is `Send` and `Sync` for every provider.
- [chain_getters.md](cgp/reference/providers/chain_getters.md) — compose getters to reach a field on a
  nested context.
- [clone_field.md](cgp/reference/providers/clone_field.md) — clone a field through an inner getter,
  the opt-in getter for owned `#[implicit]` arguments.
- [copy_field.md](cgp/reference/providers/copy_field.md) — copy a field through an inner getter, the
  default getter for bare owned `#[implicit]` arguments.
- [dispatch_combinators.md](cgp/reference/providers/dispatch_combinators.md) — the variant-matching
  and record-assembling routing providers.
- [error_providers.md](cgp/reference/providers/error_providers.md) — `RaiseFrom`, `ReturnError`,
  `DebugError`, the other generic providers for the error components, and the providers without a
  context.
- [handler_combinators.md](cgp/reference/providers/handler_combinators.md) — `ComposeHandlers`,
  `PipeHandlers`, `ReturnInput`, the `Promote*` lifts, and dispatching on the input with `open`,
  with `UseInputDelegate` as the legacy form.
- [log_providers.md](cgp/reference/providers/log_providers.md) — `IgnoreLog`, `EnableLog`,
  `NoCommonLogFields`, and `LogWithoutContext`, the providers of the logging components that do not
  need a logging library.
- [monad_providers.md](cgp/reference/providers/monad_providers.md) — `PipeMonadic`, `AndThen`,
  `OrElse`, and the identity, `and_then`, and `or_else` monad markers.
- [redirect_lookup.md](cgp/reference/providers/redirect_lookup.md) — re-route a component lookup along
  a type-level path extended by every type parameter; the namespace mechanism.
- [use_context.md](cgp/reference/providers/use_context.md) — satisfy a provider trait through the
  context's own consumer impl, and its circular-dependency trap.
- [use_default.md](cgp/reference/providers/use_default.md) — select a component's default method
  bodies.
- [use_delegated_type.md](cgp/reference/providers/use_delegated_type.md) — resolve an abstract type
  through a lookup table.
- [use_delegate.md](cgp/reference/providers/use_delegate.md) — dispatch on a generic parameter through
  an inner table (the legacy form of `open`).
- [use_dispatch.md](cgp/reference/providers/use_dispatch.md) — implement a `#[derive_dispatch]`
  component by matching the marked value on its enum variant and calling the provider of its
  payload.
- [use_dyn.md](cgp/reference/providers/use_dyn.md) — implement a `#[derive_dyn]` component by calling
  the dyn value stored in a context field.
- [use_field.md](cgp/reference/providers/use_field.md) — implement a getter by reading a named context
  field.
- [use_field_ref.md](cgp/reference/providers/use_field_ref.md) — the `AsRef`/`AsMut` variant of
  `UseField`.
- [use_fields.md](cgp/reference/providers/use_fields.md) — the getter provider keyed by the method
  name.
- [use_type.md](cgp/reference/providers/use_type.md) — supply a concrete type for an abstract-type
  component.
- [with_provider.md](cgp/reference/providers/with_provider.md) — adapt a foundational provider into a
  named component, with the `WithType`/`WithField`/`WithContext` aliases.

#### `cgp/reference/traits/`

- [can_use_component.md](cgp/reference/traits/can_use_component.md) — the context-side check that a
  context both delegates a component and satisfies its provider's dependencies.
- [cast.md](cgp/reference/traits/cast.md) — the structural casts `CanUpcast`, `CanDowncast`, and
  `CanBuildFrom`.
- [default_namespace.md](cgp/reference/traits/default_namespace.md) — the namespace default-resolution
  traits; also documents `#[default_impl(...)]`.
- [delegate_component.md](cgp/reference/traits/delegate_component.md) — the per-context type-level
  table mapping a component key to a provider.
- [extract_field.md](cgp/reference/traits/extract_field.md) — the incremental-extractor trait family.
- [from_variant.md](cgp/reference/traits/from_variant.md) — generic construction of an enum from a
  named variant.
- [has_builder.md](cgp/reference/traits/has_builder.md) — the incremental-builder trait family.
- [has_field.md](cgp/reference/traits/has_field.md) — tag-keyed field access, with `HasFieldMut` and
  the provider-side `FieldGetter`.
- [value_getter.md](cgp/reference/traits/value_getter.md) — by-value field access through a getter
  provider, with `CopyField` and `CloneField`.
- [option_as_ref.md](cgp/reference/traits/option_as_ref.md) — borrows the value inside an `Option` as a `&T`, the bound an `Option<&str>` implicit argument generates.
- [has_fields.md](cgp/reference/traits/has_fields.md) — the whole-shape field representation and its
  conversions.
- [impl_kind.md](cgp/reference/traits/impl_kind.md) — the kind traits `ErrorImplKind` and
  `DisplayImplKind` and their `IsImplemented`/`IsUnimplemented` markers.
- [is_provider_for.md](cgp/reference/traits/is_provider_for.md) — the marker supertrait that surfaces
  a provider's missing dependency by name.
- [log_value.md](cgp/reference/traits/log_value.md) — `LogValue`, the trait of every log field
  value, with `LogPrimitive`, `LogAny`, and the `LogDisplay`, `LogDebug`, and `LogOption` wrappers.
- [map_type.md](cgp/reference/traits/map_type.md) — the present/absent/void type-mapping markers and
  transforms.
- [monad.md](cgp/reference/traits/monad.md) — the trait layer behind monadic handler composition.
- [optional_fields.md](cgp/reference/traits/optional_fields.md) — the builder/extractor traits for
  optional and defaulted fields.
- [product_ops.md](cgp/reference/traits/product_ops.md) — the type-level product operations
  `AppendProduct`, `ConcatProduct`, and `MapFields`.
- [static_format.md](cgp/reference/traits/static_format.md) — recovering type-level strings at run time, and joining type-level paths
  back into runtime data.

#### `cgp/reference/types/`

- [chars.md](cgp/reference/types/chars.md) — the type-level character list behind `Symbol`.
- [cons.md](cgp/reference/types/cons.md) — the `Cons`/`Nil` product (record) list.
- [either.md](cgp/reference/types/either.md) — the `Either`/`Void` sum (variant) list.
- [field.md](cgp/reference/types/field.md) — a value paired with its type-level name tag.
- [formatted_arguments.md](cgp/reference/types/formatted_arguments.md) — the formatted error message
  `FormattedArguments`.
- [index.md](cgp/reference/types/index.md) — a type-level natural number, tagging tuple-struct fields.
- [life.md](cgp/reference/types/life.md) — a lifetime lifted into a type.
- [log_event.md](cgp/reference/types/log_event.md) — `LogEvent`, the detail a log call passes, with
  its static `LogSite` and its `LogFields`.
- [log_levels.md](cgp/reference/types/log_levels.md) — the log level types `LevelTrace` to
  `LevelError`, and `AnyLogLevel` for a level chosen at runtime.
- [mref.md](cgp/reference/types/mref.md) — an owned-or-borrowed getter value.
- [path_cons.md](cgp/reference/types/path_cons.md) — the type-level path list behind `Path!`.

### `cgp/concepts/`

- [README.md](cgp/concepts/README.md) — the concept catalog, and how a concept differs from a
  reference document, an example, and a guide.
- [abstract-types.md](cgp/concepts/abstract-types.md) — associated types each context chooses for
  itself, and why a determined type propagates nowhere while a parameter propagates everywhere.
- [aggregate-providers.md](cgp/concepts/aggregate-providers.md) — bundling component wirings into a
  reusable provider, why such a bundle is a provider rather than a context, and how a context
  forwards a namespace path to one.
- [check-traits.md](cgp/concepts/check-traits.md) — why wiring is lazy and how a compile-time
  assertion makes its failures readable.
- [coherence.md](cgp/concepts/coherence.md) — what Rust's coherence rules forbid, the
  incoherent-impl-plus-local-wiring strategy CGP uses, and why the number of independent choices
  available depends on who owns the wired type.
- [consumer-and-provider-traits.md](cgp/concepts/consumer-and-provider-traits.md) — the trait duality
  at the heart of CGP, and why its worked example is a value context rather than the more common
  environmental one.
- [dispatching.md](cgp/concepts/dispatching.md) — routing extensible-data inputs to per-field and
  per-variant handlers.
- [extensible-records.md](cgp/concepts/extensible-records.md) — building and reading a struct by its
  named fields, and the extensible builder pattern, through merged handler outputs or builder
  functions.
- [extensible-variants.md](cgp/concepts/extensible-variants.md) — constructing and deconstructing an
  enum by its named variants, and the extensible visitor pattern.
- [handlers.md](cgp/concepts/handlers.md) — the computation family and its sync/async, fallible, and
  input-passing axes.
- [higher-order-providers.md](cgp/concepts/higher-order-providers.md) — providers parameterized by
  other providers.
- [impl-side-dependencies.md](cgp/concepts/impl-side-dependencies.md) — dependency injection through a
  blanket impl's `where` clause, in its three legs: traits, values, and types, the last being why
  an abstract type needs no generic parameter.
- [implicit-arguments.md](cgp/concepts/implicit-arguments.md) — writing providers as ordinary
  functions whose arguments come from context fields.
- [modular-error-handling.md](cgp/concepts/modular-error-handling.md) — the error type, its
  construction, and its detail as three independent wiring decisions, formatted messages, and
  details from the context.
- [modularity-hierarchy.md](cgp/concepts/modularity-hierarchy.md) — the hierarchy from one blanket impl
  to per-type-per-provider wiring, the value-versus-environmental context and self-versus-parameter
  target axes that decide a tier, why vanilla Rust idiomatically supports only one of the three shapes,
  and how to pick the lowest tier.
- [monadic-handlers.md](cgp/concepts/monadic-handlers.md) — chaining handlers that short-circuit
  through a monad.
- [namespaces.md](cgp/concepts/namespaces.md) — reusable, inheritable wiring tables as CGP's preset
  mechanism.
- [send-bounds.md](cgp/concepts/send-bounds.md) — restoring the `Send` guarantee an async trait method
  drops.
- [type-level-dsls.md](cgp/concepts/type-level-dsls.md) — encoding a small language as types and
  interpreting it at compile time.
- [type-level-tables.md](cgp/concepts/type-level-tables.md) — a trait with an associated type as a
  compile-time map in plain Rust, beside the value-level code it mirrors, and the CGP traits each piece
  corresponds to.

### `cgp/guides/`

- [README.md](cgp/guides/README.md) — the guide catalog plus a summary table condensing every
  recommendation into one cheat-sheet.
- [choosing-a-component-shape.md](cgp/guides/choosing-a-component-shape.md) — what goes in `Self` and
  whether the component targets `Self` or a parameter, with the promotion refactoring worked and the
  two traps: a parameter is not always a target, and per-application choice needs no parameter.
- [sizing-a-component.md](cgp/guides/sizing-a-component.md) — group the items one provider choice decides
  together, the two cases where several belong, the three costs of grouping unrelated decisions, and
  splitting a trait that has along the axis its contexts differ on.
- [method-supertraits.md](cgp/guides/method-supertraits.md) — prefer `#[extend]` over native
  `:` supertrait syntax.
- [debugging.md](cgp/guides/debugging.md) — reach for `cargo-cgp` first, then trace a wiring failure
  by hand: reading the error's shape, moving it to the wiring site, reducing it, and a decoder table.
- [declaring-dependencies.md](cgp/guides/declaring-dependencies.md) — prefer `#[uses]` and
  `#[use_provider]` over hand-written `where` bounds.
- [dispatching-per-type.md](cgp/guides/dispatching-per-type.md) — prefer the `open` statement or a
  namespace over a `UseDelegate` table, and a longer path key over a `UseInputDelegate` table when
  dispatching on a later parameter.
- [importing-abstract-types.md](cgp/guides/importing-abstract-types.md) — prefer `#[use_type]` aliases
  over a supertrait plus `Self::Type`, and import a `#[cgp_module]`'s types plain or open.
- [naming-a-type-dependency.md](cgp/guides/naming-a-type-dependency.md) — infer a needed type from a
  field with `#[impl_generics]`, climb to an abstract type when it must be named or two types must
  agree, never thread it as a generic parameter on the trait, and hold abstract types in a
  `#[cgp_module]`'s concrete types.
- [namespaces-and-prefixes.md](cgp/guides/namespaces-and-prefixes.md) — keep a growing wiring table
  short with prefixes, bundles behind them, namespaces, and per-type defaults, worked as a
  refactoring.
- [reading-context-fields.md](cgp/guides/reading-context-fields.md) — prefer an `#[implicit]` argument
  over a getter trait.
- [writing-providers.md](cgp/guides/writing-providers.md) — prefer `#[cgp_impl]` in consumer-trait
  shape over the inside-out provider forms.

### `cgp/errors/`

- [README.md](cgp/errors/README.md) — the catalog: why these errors are hard, the hidden-versus-
  surfaced axis it is built around, what belongs here, and the index of every class.
- [writing-guide.md](cgp/errors/writing-guide.md) — the rules for the error catalog: class documents
  verified against real compilations and backed by fixtures, code entries, the acceptable / problematic
  / rejection split, and gathering an error with a sub-agent.
- [hidden/unsatisfied-dependency.md](cgp/errors/hidden/unsatisfied-dependency.md) — an unmet
  impl-side dependency reached by a direct consumer-method call, where the compiler hides the cause
  behind `E0599`.
- [checks/check-trait-failure.md](cgp/errors/checks/check-trait-failure.md) — the same unmet
  dependency forced through a check, where `IsProviderFor` surfaces the concrete missing bound,
  including a `Copy` bound on a field read by value.
- [checks/higher-order-provider-layer.md](cgp/errors/checks/higher-order-provider-layer.md) — a
  checked higher-order provider, and how the diagnostic's shape names the failing layer.
- [checks/ordinary-trait-bound.md](cgp/errors/checks/ordinary-trait-bound.md) — an impl-side
  dependency that is an ordinary Rust trait, unmet by the concrete type a context supplies.
- [checks/unregistered-namespace-path.md](cgp/errors/checks/unregistered-namespace-path.md) — a
  component routed through a namespace to a path nothing binds.
- [checks/verbose-cascade.md](cgp/errors/checks/verbose-cascade.md) — one deep mistake reported at
  every dependent provider, and how to find the single root cause.
- [wiring/conflicting-wiring.md](cgp/errors/wiring/conflicting-wiring.md) — the same key or name wired
  twice, or a path key covering a longer one, producing `E0119` or `E0428`.
- [wiring/namespace-forwarding-conflict.md](cgp/errors/wiring/namespace-forwarding-conflict.md) — two
  blanket forwarding impls that each cover every key.
- [wiring/namespace-inheritance-cycle.md](cgp/errors/wiring/namespace-inheritance-cycle.md) — a
  namespace parent chain that loops, caught eagerly at the definitions.
- [wiring/namespace-override-conflict.md](cgp/errors/wiring/namespace-override-conflict.md) — an entry
  claiming a key its namespace already claims, by override or by bare-marker notation.
- [wiring/orphan-rule.md](cgp/errors/wiring/orphan-rule.md) — registering into a foreign namespace
  with no local type (`E0210`/`E0117`).
- [wiring/unconstrained-generic.md](cgp/errors/wiring/unconstrained-generic.md) — a per-entry generic
  that never reaches the key (`E0207`).
- [wiring/unresolved-wiring-name.md](cgp/errors/wiring/unresolved-wiring-name.md) — a wiring key or
  value that names nothing in scope, a consumer trait as a key, or a provider header's derived
  component not in scope (`E0425`, `E0782`, `E0107`).
- [wiring/wiring-cycle.md](cgp/errors/wiring/wiring-cycle.md) — a delegation that chases its own tail,
  overflowing the solver.
- [lowering/ill-formed-generated-type.md](cgp/errors/lowering/ill-formed-generated-type.md) — a
  shorthand lowered into a bound naming an unsized type.
- [lowering/unresolved-imported-type.md](cgp/errors/lowering/unresolved-imported-type.md) — a
  `#[use_type]` import naming an associated type its trait does not declare (`E0576`).
- [lowering/out-of-scope-generated-name.md](cgp/errors/lowering/out-of-scope-generated-name.md) — an
  `#[impl_generics]` parameter named in the trait's own signature, where only the generated impl
  declares it (`E0433`), plus the abstract type shadowing its own bound (`E0404`), the `Box` a
  `no_std` crate lacks for a variant with no fields (`E0433`), a `#[handle_error]` turbofish type
  declared in the function's body (`E0425`), and a `#[cgp_module]`'s attribute trait or an open
  import's alias not in scope (`E0405`, `E0425`, `E0422`).
- [lowering/provider-impl-without-macro.md](cgp/errors/lowering/provider-impl-without-macro.md) — a
  provider trait implemented by a plain `impl`, so the provider has no `IsProviderFor` impl
  (`E0277`).
- [lowering/undeclared-dependency.md](cgp/errors/lowering/undeclared-dependency.md) — a trait, an
  inner provider, or an abstract type a definition uses without `#[uses]`, `#[use_provider]`,
  `#[use_type]`, or a `#[handle_error]` list, a component requirement a provider omits, or a
  composite step its chains do not declare (`E0599`, `E0220`, `E0425`, `E0277`).
- [lowering/wrong-component-half.md](cgp/errors/lowering/wrong-component-half.md) — a consumer trait
  named where a provider trait belongs or the reverse, or `#[cgp_impl]` on a non-component (`E0107`).
- [lowering/dyn-incompatible-trait.md](cgp/errors/lowering/dyn-incompatible-trait.md) — the
  dyn-compatible trait of a `#[derive_dyn]` component whose `async fn` CGP's `#[async_trait]`
  desugars to `impl Future`, named as a dyn type (`E0038`).
- [lowering/module-type-parameters.md](cgp/errors/lowering/module-type-parameters.md) — a
  `#[cgp_module]` type's generated parameters that its body leaves unused (`E0392`, `E0091`), a
  borrowed abstract type without its outlives bound (`E0309`), a private type that names `Self`
  without `Self: Sized` (`E0277`), or an open import's wrong arguments (`E0107`).
- [data/extensible-data.md](cgp/errors/data/extensible-data.md) — a builder, extractor, cast, or
  builder step applied in a state its value does not allow, or to a type without its data derive,
  reported as a bound on a generated partial type (`E0277`, `E0271`, `E0599`, `E0308`).
- [error_codes/README.md](cgp/errors/error_codes/README.md) — the forward index from a `rustc` error
  code to its meaning and the CGP classes that emit it.
- [error_codes/cargo-cgp-codes.md](cgp/errors/error_codes/cargo-cgp-codes.md) — a pointer entry for
  `cargo-cgp`'s own `[CGP-Exxx]` codes and where they are defined.
- [error_codes/e0038.md](cgp/errors/error_codes/e0038.md) — a trait named as a dyn type that is not
  dyn compatible.
- [error_codes/e0091.md](cgp/errors/error_codes/e0091.md) — a type alias's type parameter that is
  never used.
- [error_codes/e0107.md](cgp/errors/error_codes/e0107.md) — an item named with the wrong number of
  generic arguments.
- [error_codes/e0117.md](cgp/errors/error_codes/e0117.md) — the orphan rule for a wholly foreign impl.
- [error_codes/e0119.md](cgp/errors/error_codes/e0119.md) — conflicting implementations (coherence).
- [error_codes/e0207.md](cgp/errors/error_codes/e0207.md) — an unconstrained type parameter on an impl.
- [error_codes/e0210.md](cgp/errors/error_codes/e0210.md) — the orphan rule for an uncovered type
  parameter.
- [error_codes/e0220.md](cgp/errors/error_codes/e0220.md) — an associated type no bound of a type
  parameter declares.
- [error_codes/e0275.md](cgp/errors/error_codes/e0275.md) — overflow evaluating a requirement.
- [error_codes/e0271.md](cgp/errors/error_codes/e0271.md) — a type mismatch resolving an
  associated-type projection.
- [error_codes/e0277.md](cgp/errors/error_codes/e0277.md) — a trait bound is not satisfied, including
  the `Sized` form.
- [error_codes/e0308.md](cgp/errors/error_codes/e0308.md) — mismatched types: an expression of
  another type than its position expects.
- [error_codes/e0309.md](cgp/errors/error_codes/e0309.md) — a type that may not live long enough for
  a lifetime it must outlive.
- [error_codes/e0392.md](cgp/errors/error_codes/e0392.md) — a struct's or enum's type or lifetime
  parameter that is never used.
- [error_codes/e0404.md](cgp/errors/error_codes/e0404.md) — a trait was expected in a bound position
  but the name resolved to something else.
- [error_codes/e0405.md](cgp/errors/error_codes/e0405.md) — a trait name not found in this scope.
- [error_codes/e0422.md](cgp/errors/error_codes/e0422.md) — a struct expression's or pattern's name
  not found in this scope.
- [error_codes/e0425.md](cgp/errors/error_codes/e0425.md) — an identifier is not found in this scope.
- [error_codes/e0433.md](cgp/errors/error_codes/e0433.md) — a path's leading segment names an
  undeclared type, crate, or module.
- [error_codes/e0428.md](cgp/errors/error_codes/e0428.md) — a name defined more than once in one scope.
- [error_codes/e0477.md](cgp/errors/error_codes/e0477.md) — a type that does not outlive a lifetime
  a bound requires of it.
- [error_codes/e0576.md](cgp/errors/error_codes/e0576.md) — an associated item the trait does not
  declare.
- [error_codes/e0599.md](cgp/errors/error_codes/e0599.md) — a method exists but its trait bounds were
  not satisfied.
- [error_codes/e0782.md](cgp/errors/error_codes/e0782.md) — a trait written bare where a type
  belongs.

### `cgp/implementation/`

- [README.md](cgp/implementation/README.md) — the implementation catalog plus the cross-cutting notes
  every reviewer needs: leading-generic insertion and lifetime ordering, keeping the generic kinds
  apart, spans for the compiler and the IDE, parsing with `parse_internal!`, lowering through
  another macro's IR, and hygiene.
- [writing-guide.md](cgp/implementation/writing-guide.md) — the rules for the implementation documents:
  keeping them in step with the code, placement and shape, the Tests and Snapshots sections and Known
  issues, how an expansion can fail to compile, and the split with the reference.
- [review.md](cgp/implementation/review.md) — the macro review procedure: orientation, hardening the
  implementation and tests, scrutinizing the codegen, keeping the views in sync, and asking when in
  doubt.

#### `cgp/implementation/entrypoints/`

- [async_trait.md](cgp/implementation/entrypoints/async_trait.md) — the `async fn` → `-> impl Future`
  rewrite.
- [blanket_trait.md](cgp/implementation/entrypoints/blanket_trait.md) — the blanket impl generated
  from a trait with default methods.
- [cgp_auto_dispatch.md](cgp/implementation/entrypoints/cgp_auto_dispatch.md) — the plain-trait
  dispatch macro's pipeline, its rejections, its blanket impl around the shared walk, and its tests.
- [cgp_auto_getter.md](cgp/implementation/entrypoints/cgp_auto_getter.md) — a getter as a blanket impl
  over `HasField`.
- [cgp_builder.md](cgp/implementation/entrypoints/cgp_builder.md) — a composite builder from a
  function, with its chain predicates, shared-type bounds, and finalize wrapper.
- [cgp_component.md](cgp/implementation/entrypoints/cgp_component.md) — the foundational
  component-definition macro and its `preprocess → eval → to_items` pipeline.
- [cgp_computer.md](cgp/implementation/entrypoints/cgp_computer.md) — a `Computer` provider from a
  function.
- [cgp_fn.md](cgp/implementation/entrypoints/cgp_fn.md) — a blanket-impl trait from a function, with
  `#[implicit]` argument lowering and its `#[builder]` step.
- [cgp_getter.md](cgp/implementation/entrypoints/cgp_getter.md) — a getter component, adding the
  `UseField`/`UseFields` provider impls.
- [cgp_impl.md](cgp/implementation/entrypoints/cgp_impl.md) — lowering consumer-style syntax into a
  provider impl.
- [cgp_module.md](cgp/implementation/entrypoints/cgp_module.md) — one blanket trait from an inline
  module, with the module types' inference, emission, and rewrite by position, and its functions'
  builder steps.
- [cgp_namespace.md](cgp/implementation/entrypoints/cgp_namespace.md) — reusable, inheritable wiring
  tables via `RedirectLookup`.
- [cgp_new_provider.md](cgp/implementation/entrypoints/cgp_new_provider.md) — `#[cgp_provider]` with
  the provider struct also declared.
- [cgp_producer.md](cgp/implementation/entrypoints/cgp_producer.md) — a `Producer` provider from a
  function.
- [cgp_provider.md](cgp/implementation/entrypoints/cgp_provider.md) — passing a provider-trait impl
  through and deriving its `IsProviderFor`.
- [cgp_type.md](cgp/implementation/entrypoints/cgp_type.md) — an abstract-type component, reusing the
  `cgp_component` pipeline and adding `UseType`.
- [check_components.md](cgp/implementation/entrypoints/check_components.md) — the compile-time wiring
  assertions.
- [delegate_and_check_components.md](cgp/implementation/entrypoints/delegate_and_check_components.md)
  — wiring and checking in one macro.
- [delegate_components.md](cgp/implementation/entrypoints/delegate_components.md) — the context wiring
  table and its mapping and statement grammar.
- [derive_build_field.md](cgp/implementation/entrypoints/derive_build_field.md) — the record-builder
  derive.
- [derive_cgp_data.md](cgp/implementation/entrypoints/derive_cgp_data.md) — the umbrella
  extensible-data derive, with the forwarding impls of its partial types.
- [derive_cgp_record.md](cgp/implementation/entrypoints/derive_cgp_record.md) — the struct-side
  extensible-data derive.
- [derive_cgp_variant.md](cgp/implementation/entrypoints/derive_cgp_variant.md) — the enum-side
  extensible-data derive.
- [derive_extract_field.md](cgp/implementation/entrypoints/derive_extract_field.md) — the
  variant-extractor derive.
- [derive_from_variant.md](cgp/implementation/entrypoints/derive_from_variant.md) — the
  variant-construction derive.
- [derive_has_field.md](cgp/implementation/entrypoints/derive_has_field.md) — the per-field accessor
  derive.
- [derive_has_fields.md](cgp/implementation/entrypoints/derive_has_fields.md) — the whole-shape
  field-list derive.
- [enum.md](cgp/implementation/entrypoints/enum.md) — the `Enum!` shape macro: its variant parsing
  and the derive encoder it reuses.
- [path.md](cgp/implementation/entrypoints/path.md) — the `Path!` type-level path macro.
- [product.md](cgp/implementation/entrypoints/product.md) — the `Product!`/`product!` list macros.
- [snapshot_macros.md](cgp/implementation/entrypoints/snapshot_macros.md) — the `snapshot_*!` family
  that pins macro expansions as `insta` snapshots, and its `only: [...]` view.
- [struct.md](cgp/implementation/entrypoints/struct.md) — the `Struct!` shape macro: its content-based
  form detection and the derive encoder it reuses.
- [sum.md](cgp/implementation/entrypoints/sum.md) — the `Sum!` type-level sum macro.
- [symbol.md](cgp/implementation/entrypoints/symbol.md) — the `Symbol!` type-level string macro.

#### `cgp/implementation/asts/`

- [attributes/README.md](cgp/implementation/asts/attributes/README.md) — what the attribute modifiers
  share: how a host collects them, and which host accepts which.
- [attributes/default_impl.md](cgp/implementation/asts/attributes/default_impl.md) — registering a
  provider as a namespace's per-path default.
- [attributes/derive_delegate.md](cgp/implementation/asts/attributes/derive_delegate.md) — generating
  a `UseDelegate` dispatcher impl for a component.
- [attributes/derive_dispatch.md](cgp/implementation/asts/attributes/derive_dispatch.md) — stripping
  and recording `#[derive_dispatch]`'s markers and wrapping the shared walk in the `UseDispatch`
  impl.
- [attributes/derive_dyn.md](cgp/implementation/asts/attributes/derive_dyn.md) — checking a
  component for `#[derive_dyn]` and building its dyn-compatible trait and `AsDyn` and `UseDyn` impls.
- [attributes/extend.md](cgp/implementation/asts/attributes/extend.md) — adding supertrait bounds to a
  generated trait.
- [attributes/extend_where.md](cgp/implementation/asts/attributes/extend_where.md) — adding `where`
  predicates to a generated trait definition.
- [attributes/handle_error.md](cgp/implementation/asts/attributes/handle_error.md) — rewriting a
  function's magic methods into error-component calls, with their bound order and spans.
- [attributes/handle_log.md](cgp/implementation/asts/attributes/handle_log.md) — parsing a
  function's magic log macros and rewriting each into a log filter check and a log call.
- [attributes/impl_generics.md](cgp/implementation/asts/attributes/impl_generics.md) — adding generic
  parameters to a `#[cgp_fn]` impl alone, and the failures the compiler catches for it.
- [attributes/prefix.md](cgp/implementation/asts/attributes/prefix.md) — registering a component into
  a namespace under a path prefix, and the `call_site` span its impl still carries.
- [attributes/use_provider.md](cgp/implementation/asts/attributes/use_provider.md) — completing an
  inner provider's bound for a higher-order provider.
- [attributes/uses.md](cgp/implementation/asts/attributes/uses.md) — importing `Self` trait bounds
  onto a provider's impl.
- [attributes/use_type.md](cgp/implementation/asts/attributes/use_type.md) — importing an abstract
  associated type and rewriting its bare alias.
- [blanket_trait.md](cgp/implementation/asts/blanket_trait.md) — the single-type stack behind
  `#[blanket_trait]`.
- [cgp_auto_dispatch.md](cgp/implementation/asts/cgp_auto_dispatch.md) — the stack behind
  `#[cgp_auto_dispatch]`: its checks, the plain trait's walk specification, and the blanket impl.
- [cgp_component.md](cgp/implementation/asts/cgp_component.md) — the item → preprocessed → evaluated
  sequence behind `#[cgp_component]`.
- [cgp_computer.md](cgp/implementation/asts/cgp_computer.md) — the stack behind `#[cgp_computer]`,
  its `Result<T, E>` detection, and the `EvaluatedHandlerFn` IR it shares with `#[cgp_producer]`.
- [cgp_data.md](cgp/implementation/asts/cgp_data.md) — the AST family every extensible-data derive
  parses into.
- [cgp_fn.md](cgp/implementation/asts/cgp_fn.md) — the stack behind `#[cgp_fn]`.
- [cgp_getter.md](cgp/implementation/asts/cgp_getter.md) — the shared stack behind `#[cgp_getter]` and
  `#[cgp_auto_getter]`.
- [cgp_impl.md](cgp/implementation/asts/cgp_impl.md) — the stack that lowers consumer-style syntax to
  a provider impl.
- [cgp_module.md](cgp/implementation/asts/cgp_module.md) — the stack behind `#[cgp_module]`, with its
  checks, parameter inference, and rewrites.
- [cgp_producer.md](cgp/implementation/asts/cgp_producer.md) — the stack behind `#[cgp_producer]`,
  evaluating into the shared handler-function IR.
- [cgp_provider.md](cgp/implementation/asts/cgp_provider.md) — the stack shared by `#[cgp_provider]`
  and `#[cgp_new_provider]`.
- [cgp_type.md](cgp/implementation/asts/cgp_type.md) — the thin wrapper that adds the abstract-type
  provider impls.
- [check_components.md](cgp/implementation/asts/check_components.md) — the check-table stacks behind
  both checking macros.
- [delegate_component.md](cgp/implementation/asts/delegate_component.md) — the wiring-table AST types
  and the impls they lower to.
- [dispatch.md](cgp/implementation/asts/dispatch.md) — the dispatch walk that `#[derive_dispatch]`
  and `#[cgp_auto_dispatch]` share: its records, validation, specification, callee, lifetime cases,
  generated items, and hidden names.
- [ident.md](cgp/implementation/asts/ident.md) — the restricted argument and parameter types that
  replace `syn`'s lenient generic lists.
- [namespace.md](cgp/implementation/asts/namespace.md) — the namespace table and its evaluated form.
- [path.md](cgp/implementation/asts/path.md) — the AST family that parses and emits type-level paths.
- [product.md](cgp/implementation/asts/product.md) — the type- and value-level product AST pair.
- [shape.md](cgp/implementation/asts/shape.md) — `StructType` and `EnumType` behind `Struct!`/`Enum!`,
  with the shared field parsing and validation helpers.
- [sum.md](cgp/implementation/asts/sum.md) — the single AST type behind `Sum!`.
- [symbol.md](cgp/implementation/asts/symbol.md) — the single AST type behind `Symbol!`.

#### `cgp/implementation/functions/` and `macros/`

- [functions/derive/delegated_impls.md](cgp/implementation/functions/derive/delegated_impls.md) — the
  forwarding-impl machinery shared by the component impls.
- [functions/derive/generics.md](cgp/implementation/functions/derive/generics.md) — `merge_generics`,
  combining two `Generics` into one without collision.
- [functions/derive/idents.md](cgp/implementation/functions/derive/idents.md) — the
  PascalCase/snake_case and reserved-name helpers.
- [functions/parse/is_provider_params.md](cgp/implementation/functions/parse/is_provider_params.md) —
  building the `IsProviderFor` params tuple from a trait's generics.
- [macros/define_keyword.md](cgp/implementation/macros/define_keyword.md) — declaring a custom-keyword
  marker type for the parsers.
- [macros/export_constructs.md](cgp/implementation/macros/export_constructs.md) — the hygienic markers
  that expand to fully-qualified CGP paths.
- [macros/parse_internal.md](cgp/implementation/macros/parse_internal.md) — building a `syn` node from
  quoted tokens with a descriptive parse error.

## `examples/`

- [README.md](examples/README.md) — the example catalog with the context shape each one wires, and how
  an example differs from a reference document.
- [writing-guide.md](examples/writing-guide.md) — the rules for a worked example: building on a sibling
  CGP project, re-deriving rather than citing an outside source, standing alone, the document shape, and
  naming the context shape it wires.
- [application-builder.md](examples/application-builder.md) — assembling an application context from
  independent per-subsystem builder providers via the extensible builder pattern, then from builder
  functions on its own partial records.
- [area-calculation.md](examples/area-calculation.md) — computing shape areas, from field-driven
  functions to a wireable component with composable higher-order providers.
- [configured-notifier.md](examples/configured-notifier.md) — a notifier chosen from configuration,
  from one context per provider to one context calling the provider a field holds through `UseDyn`.
- [expression-interpreter.md](examples/expression-interpreter.md) — a modular arithmetic interpreter
  that solves the expression problem with the extensible visitor pattern.
- [extensible-shapes.md](examples/extensible-shapes.md) — operations over shapes modeled as enum
  variants, from auto-dispatch to context-wired visitor combinators.
- [modular-serialization.md](examples/modular-serialization.md) — Serde's `Serialize`/`Deserialize`
  as CGP components, using the cgp-serde crates: two contexts encoding the same data differently, and
  deserializing into a context-supplied arena.
- [money-transfer-api.md](examples/money-transfer-api.md) — a balance-and-transfer web backend, from
  abstract domain types to a namespace-organized wiring served over HTTP.
- [profile-picture.md](examples/profile-picture.md) — a profile-picture lookup across a database query
  and an object-storage download.
- [shell-scripting-dsl.md](examples/shell-scripting-dsl.md) — a type-level DSL whose programs are
  types interpreted at compile time, built on the Hypershell crates: bundles dispatching on syntax and
  input, the assembling namespace, and an extension adding syntax and an error type.
- [social-media-app.md](examples/social-media-app.md) — a users-and-posts CRUD backend, from coarse
  manager traits to provider bundles and namespace-grouped wiring.

## `related-work/`

- [README.md](related-work/README.md) — the catalog, why honesty is the section's whole value, how
  related work differs from the inward-looking sections, and the pointer to the website's Comparisons
  section ported from these documents.
- [writing-guide.md](related-work/writing-guide.md) — the rules for a comparison: compiling the foreign
  snippets and recording the toolchain, what every comparison covers, the sourcing obligation, and the
  CGP side and document shape.
- [rust-language-proposals.md](related-work/rust-language-proposals.md) — specialization, the
  dictionary-passing account of traits, named and incoherent impls, and contexts and capabilities, and
  CGP as a stable-Rust desugaring of a fragment of each with two stated limits.
- [capabilities.md](related-work/capabilities.md) — the five senses of "capability" (object
  capabilities, OS and hardware capability security, Pony's reference capabilities and Linux privilege
  bits, effects as capabilities, and the Rust community's uses), the properties that separate them, and
  the concise framing of CGP as capability-like in the effects sense but not a capability system.
- [policy-based-design.md](related-work/policy-based-design.md) — C++ policies, CRTP, and concepts
  compared with CGP providers and wiring, separating generic-body checks from concrete dependency
  checks and preserving the limits of the analogy.
- [algebraic-effects.md](related-work/algebraic-effects.md) — the operations-and-handlers model of
  Koka, OCaml, Flix, and Eff, and the limits of comparing static providers with tail-resumptive handlers.
- [dependency-injection.md](related-work/dependency-injection.md) — the IoC-container model of Spring,
  Guice, and Dagger, and injection without a container or reflection.
- [dynamic-dispatch.md](related-work/dynamic-dispatch.md) — the families of dispatch (dictionary lookup,
  method tables, multiple dispatch) through one greeting, and CGP's providers, wiring, field reads, and
  checks as the compile-time answer, with an aggregate provider as a prototype, beside trait objects
  and a `UseDyn` entry that calls one.
- [implicit-parameters.md](related-work/implicit-parameters.md) — Scala's `given`/`using` and Haskell's
  `ImplicitParams`, and CGP context fields and provider selection within Rust coherence.
- [ml-modules.md](related-work/ml-modules.md) — signatures, structures, functors, and modular
  implicits compared with components and providers, with sealing, type identity, and selection
  mechanisms kept distinct.
- [reflection.md](related-work/reflection.md) — Bevy's runtime reflection, Zig's `comptime`, and Rust's
  reflection MVP against CGP's type-level shapes.
- [row-polymorphism.md](related-work/row-polymorphism.md) — PureScript rows, polymorphic variants, and
  row theory against CGP's derived type-level shapes in nominal Rust.
- [traits-without-coherence.md](related-work/traits-without-coherence.md) — Cairo, Scala, modular
  implicits, and Haskell compared on how each chooses among several impls of one trait, with CGP
  fixing the choice on the context.
- [type-classes.md](related-work/type-classes.md) — dictionary passing, coherence, and overlapping
  instances, and CGP as a type-class system without global coherence.

## `communication-strategy/`

- [README.md](communication-strategy/README.md) — the catalog and reading order, the marketing-naive
  expert this section writes for, the failures it prevents, what it deliberately leaves out, and the
  principles of the craft it rests on.
- [writing-guide.md](communication-strategy/writing-guide.md) — the rules for the strategy documents:
  honest framing, the author's voice and the marketing role, what every document does, structure and
  links, and one owner per decision.
- [messaging.md](communication-strategy/messaging.md) — the settled message every page reads: tone
  by surface, when a downside belongs, the confident claims, the tag line and its positioning, the
  frame, the overlap and application pitches at three lengths, the naming rule, the headline
  features, the rules for every piece, and the checks before publishing.
- [voice.md](communication-strategy/voice.md) — who CGP's author is, his stated preferences, the
  project and author voices, enthusiasm and its limits, the register, the reader simulation, the
  canonical examples, and the boundaries for revising published copy.
- [claims.md](communication-strategy/claims.md) — the problems CGP removes with their openings and
  scope, the strengths with their mechanisms, one answer per objection, the agent skill's placement,
  and the full decision guide for when not to reach for CGP.
- [readers.md](communication-strategy/readers.md) — audience hypotheses by Rust experience, prior model,
  and task, the pains and analogies for each reader, the comprehension barriers, and how to keep the
  model observed.
- [vocabulary.md](communication-strategy/vocabulary.md) — CGP definitions, context and target
  qualifiers, terms to defer, words and framings to avoid, and the source of the public glossary.
- [formats.md](communication-strategy/formats.md) — per-format guidance for launch posts, deep
  dives, release announcements, READMEs, talks, social posts, and comparisons, with titles, calls to
  action, the conversion ladder, and payoff-first model drafts.
- [evidence.md](communication-strategy/evidence.md) — the citable facts: what the Rust community
  worries about and rewards, which conversations draw attention, and the distilled patterns in how CGP's
  own posts and talk were received, and the measured search demand from Search Console and the signal watched at each funnel stage; the section's single
  home for external citations, audience facts and borrowed craft alike, each with the date it was last
  checked, and the rule that reaction to CGP is summarized rather than linked.
- [ai-disclosure.md](communication-strategy/ai-disclosure.md) — how the project discloses its own
  use of AI: the reach-and-verifiability principle behind the gradient, the four levels from
  agent-written documentation through revised drafts and non-imported code to the hand-written core
  library, the claims the project can make about the knowledge-base process behind the first level
  and their limits including the errors the checks miss, the light policy requiring AI-assisted
  contributions to use the knowledge base and to include the prompts behind them, reports of
  problems in the base as a contribution,
  the wording rules, the non-uniform-review claim that is easiest to get wrong, the site's
  disclosure page, and the rule that only new pages link to it.

## `cargo-cgp/`

- [README.md](cargo-cgp/README.md) — what this member section documents, why the tool's design needs
  prose, and how its categories divide.
- [writing-guide.md](cargo-cgp/writing-guide.md) — the rules for documenting the tool: keeping a
  document in step with the source, showing the example behind an error message, the implementation
  document shape, and registering a category.
- [error-code.md](cargo-cgp/error-code.md) — the catalog of the `[CGP-Exxx]` codes the tool stamps on
  a rewritten message: what each means, what triggers it, and how to fix it.

### `cargo-cgp/reference/`

- [README.md](cargo-cgp/reference/README.md) — the usage index: installing the tool, running it, and
  diagnosing a run that fails.
- [installation.md](cargo-cgp/reference/installation.md) — every install, update, and uninstall path,
  through cargo or Nix, the pinned nightly each needs, and the Linux-only testing and the `cgp` v0.8 line the driver reads.
- [troubleshooting.md](cargo-cgp/reference/troubleshooting.md) — diagnosing a tool that will not run,
  seam by seam, with the exact message each failure prints, and running the check on one thread.
- [usage.md](cargo-cgp/reference/usage.md) — running `check` and `expand`, reading the output and its
  codes, editor integration, and the environment variables that override behavior.

### `cargo-cgp/implementation/`

- [README.md](cargo-cgp/implementation/README.md) — the implementation catalog and what each document
  covers.
- [improving-errors.md](cargo-cgp/implementation/improving-errors.md) — the loop that turns a real
  failing CGP project into a UI fixture and a better rewrite.
- [architecture.md](cargo-cgp/implementation/architecture.md) — the map of the tool: the crates, the flow of a diagnostic, the
  driver's module layers, and `ResolveCtx`.
- [executable-structure.md](cargo-cgp/implementation/executable-structure.md) — the two-executable
  split, the cargo wrapping, and the environment contract between front-end and driver.
- [driver/README.md](cargo-cgp/implementation/driver/README.md) — the driver's documents and which to read
  for which question.
- [driver/program.md](cargo-cgp/implementation/driver/program.md) — the rustc wrapper as a program: argument preparation, compiler-API access, the
  injected flags, the transforms at the end of the analysis, the emitter's rendering, de-duplication
  and coalescing, and panic containment.
- [driver/diagnostic-reshapes.md](cargo-cgp/implementation/driver/diagnostic-reshapes.md) — what the emitter's stages do to each class of CGP mistake: the
  wiring-note rename, the conflict, structural, orphan, and macro-lowering reshapes, and the dropped
  suggestions.
- [error-processing.md](cargo-cgp/implementation/error-processing.md) — the rustc-free crate holding
  the post-processing transforms, the shared `Struct!`/`Enum!` shape spellings, the wiring rewrite,
  the diagnosis model, and the wording.
- [typed-resolution/README.md](cargo-cgp/implementation/typed-resolution/README.md) — the resolver's
  documents, in the order a failure passes through them.
- [typed-resolution/overview.md](cargo-cgp/implementation/typed-resolution/overview.md) — the
  pipeline overview for resolving a check failure's root cause by asking the trait solver.
- [typed-resolution/anchors.md](cargo-cgp/implementation/typed-resolution/anchors.md) — the
  span-matching anchors that recover the obligation the walk starts from.
- [typed-resolution/call-site.md](cargo-cgp/implementation/typed-resolution/call-site.md) — the
  HIR re-reads of the failing call expression, the fifth and the eighth to eleventh of the thirteen
  anchors: a call on a context, a call through a `#[cgp_auto_dispatch]` trait, a call to an
  extensible-data operation typed through its chain, a provider's own method called through its
  path, and a bound of a called generic function.
- [typed-resolution/walk.md](cargo-cgp/implementation/typed-resolution/walk.md) — the descent to every
  terminal unmet bound.
- [typed-resolution/leaves.md](cargo-cgp/implementation/typed-resolution/leaves.md) — what ends a
  branch, each leaf's decoding and classification, and how each hop is labeled.
- [typed-resolution/output.md](cargo-cgp/implementation/typed-resolution/output.md) — the coded
  headline classes, the single root-cause note, and applying the rustc-free plan.
- [cached-dependency-resolution.md](cargo-cgp/implementation/cached-dependency-resolution.md) — the
  per-node resolver cache, its soundness reasoning, and why cacheability is a statelessness proof.
- [dependency-graph-rendering.md](cargo-cgp/implementation/dependency-graph-rendering.md) — folding
  per-cause paths into one DAG and rendering it `cargo tree`-style with shared subtrees.
- [resugaring.md](cargo-cgp/implementation/resugaring.md) — reversing CGP's type-level expansions
  across three inputs (typed, text, syntax tree) that must agree.
- [expand-command.md](cargo-cgp/implementation/expand-command.md) — `cargo cgp expand`: the cargo
  launch, how a run fails, why the driver prints from `after_expansion`, and the limitation that every
  macro is expanded.
- [rustc-diagnostic-internals.md](cargo-cgp/implementation/rustc-diagnostic-internals.md) — where the
  compiler builds and *suppresses* diagnostic information, and the panic hazards of re-entering it.
- [testing.md](cargo-cgp/implementation/testing.md) — the unit tests (one target per crate) and the
  UI snapshot suite, its three passes, parallel runs, and bless workflow, and how it compares to
  Clippy's harness.
- [distribution/README.md](cargo-cgp/implementation/distribution/README.md) — how the tool reaches a
  machine and stays in step with its pinned nightly.
- [distribution/provisioning.md](cargo-cgp/implementation/distribution/provisioning.md) — packaging both binaries with a pinned
  nightly, the version preflight, and the `setup`/`update` flow.
- [distribution/nix-package.md](cargo-cgp/implementation/distribution/nix-package.md) — the flake that builds both binaries
  under the pinned nightly for a machine without rustup.
- [distribution/pinned-nightly-bump.md](cargo-cgp/implementation/distribution/pinned-nightly-bump.md) — every consumer of the
  pin, and what a nightly bump must do in the same change.
- [distribution/rust-analyzer-integration.md](cargo-cgp/implementation/distribution/rust-analyzer-integration.md) — running the
  check on save, where its quick fixes appear, and the `target/cgp` directory that keeps it off cargo's build lock.

### `cargo-cgp/issues/`

- [README.md](cargo-cgp/issues/README.md) — how pending issues are organized, and the rule that every
  issue is backed by a reproducing fixture.
- [hidden-root-cause.md](cargo-cgp/issues/hidden-root-cause.md) — the cases where no downstream
  consumer could recover the cause from the output: two open builder-step cases, the two kinds the
  driver's flags defeat, and what a new case would look like.
- [usability.md](cargo-cgp/issues/usability.md) — output that carries the cause but buries it, the
  readability gaps that remain.

## `website/`

- [website/README.md](website/README.md) — what this section records and why a public site needs an
  internal record, records against specifications, the document template, the status words, the
  rules for records, and the catalog.
- [website/information-architecture.md](website/information-architecture.md) — the site as intended:
  the four public properties, why most readers never see the homepage and what that requires of every
  page, what each surface is for, the target page inventory and the AI section's two directions, the
  sidebar order and its reasons, each reader profile's path, and where a new page goes.
- [website/patterns-book.md](website/patterns-book.md) — the CGP Patterns book, a legacy resource the site's pages leave out: its measured search
  performance and the single chapter carrying 77% of it, the split between seven current chapters and
  twelve stale ones, the one outbound link in nineteen chapters, the 28 unwritten entries the website
  has since written instead, why CI's single `cgp` pin rules out a gradual update, the chapter-to-page
  routing map and its knowledge-base mirror, and the changes left, starting with the status section
  that publishes with the release.
- [website/seo.md](website/seo.md) — the site's search and agent discoverability strategy, written
  against a twelve-month Google Search Console export: the 1.09% click-through rate that reframes
  the problem as presentation rather than rank, the derived descriptions behind it and the
  written ones every docs page carries, the dead pre-migration URLs the redirect stubs repair, the
  trailing-slash URLs and IndexNow submissions that keep the site's addresses canonical, the branded
  terms that already rank first and have no volume, the blanket-implementation family that is the
  project's one proven term, why the tag line orients rather than ranks, the map from the headline
  features to query families, the per-page title and description levers, why adding a page is almost
  never the answer and which three query clusters to consider, the agent surfaces (the knowledge
  base among them) including the evidence on `llms.txt`, what was checked and left alone, and what
  to watch in later exports.
- [website/visual-design.md](website/visual-design.md) — the site's theme: the palette built around
  the logo's `#8f1f1d` with warm neutrals and a lighter tint for text in the dark theme, the tokens
  and the literal Infima colours they replace, underlined prose links, two Prism themes and the
  seven added languages, the server-rendered light code as a known limitation, Inter and JetBrains
  Mono with their subsets and fallbacks, framed images in the dark theme, the logo, favicon,
  announcement bar, footer, and blog colours, Docusaurus's constraints on page layout (`data-theme`
  below `<html>`, and the ids the anchor check counts), and the contrast check with the screenshot
  practice.
- [website/site.md](website/site.md) — the facts every website task shares: the stock Docusaurus
  build and its departures (three for the skill, the trailing slash, the theme, and the newsletter's
  subscription), the IndexNow
  key file and script, deployment, broken-link checks, the branches that hold unpublished work, the
  `example-code/` crate, the sidebar order, and the announcement bar.

### `website/pages/`

- [README.md](website/pages/README.md) — the index of page records, and where blog, tutorial, and
  Projects pages are recorded instead.
- [front-page.md](website/pages/front-page.md) — the front page: hero, code band, five-section essay,
  its own `<title>`, and its compiled code.
- [introduction.md](website/pages/introduction.md) — the docs root: the short definition, the glossed
  terms, and the routes by question.
- [quickstart.md](website/pages/quickstart.md) — the install, one program, its output, and the
  boundary against Hello World.
- [overview.md](website/pages/overview.md) — the feature tour, the breadth list, and the problems
  table.
- [resources.md](website/pages/resources.md) — the Resources section's index, its Videos page, and
  its Community page, and how the live page differs.
- [contribute.md](website/pages/contribute.md) — the contribution paths, the acknowledgement, and the
  author's voice in the sponsorship section.
- [concepts.md](website/pages/concepts.md) — the explanation tier: its nineteen pages, what each must
  preserve, the page shape, and each page's context shape.
- [comparisons.md](website/pages/comparisons.md) — the twelve comparison pages, what each must
  preserve, and where their code differs from the internal documents.
- [reference.md](website/pages/reference.md) — the construct reference: its groups, the mapping from
  internal documents, and the port's conventions.
- [compile-errors.md](website/pages/compile-errors.md) — the reference's consolidated error page and
  the `[CGP-Exxx]` code tables.
- [glossary.md](website/pages/glossary.md) — the reference's term lookup and the rules for linking
  its terms.
- [tooling.md](website/pages/tooling.md) — the Tooling section's index, which introduces the tools
  beside the library and holds `cargo-cgp`'s pages.
- [cargo-cgp.md](website/pages/cargo-cgp.md) — the tool's nine pages and the facts behind their
  quoted output.
- [ai-overview.md](website/pages/ai-overview.md) — the AI section's landing page and its two
  directions.
- [ai-skills.md](website/pages/ai-skills.md) — the skill index and the skill served from the
  submodule.
- [skill-installation.md](website/pages/skill-installation.md) — how to install the `/cgp` skill in
  each agent.
- [knowledge-base.md](website/pages/knowledge-base.md) — the four pages that explain this base to a
  person.
- [ai-disclaimer.md](website/pages/ai-disclaimer.md) — how the project uses AI, part by part.
- [release-notes.md](website/pages/release-notes.md) — the Release notes category: one dated page per
  official release of `cgp`, `cargo-cgp`, `cgp-serde`, and Hypershell, how each is made, and the
  document behind each.

### `website/writing-guides/`

- [README.md](website/writing-guides/README.md) — what a writing guide is, the five decisions every
  guide assumes (voice, frame, name, style, and offloading), what to read before writing a page,
  layering the depth, the blog post conventions, the catalog, the reading map that names
  the communication-strategy and SEO sections each kind of page draws on, and where a guide's
  authority stops.
- [homepage.md](website/writing-guides/homepage.md) — the landing page: its two-tier structure, the
  settled before/after example with the copy that sells it and the six properties a replacement must
  keep, the five-section bounded essay and its layout, the offload rule and the four pages it
  offloads to, the images, and what must never appear on the page.
- [explanation.md](website/writing-guides/explanation.md) — the understanding-oriented `Concepts`
  tier, one page per idea: what every explanation page owes, what Diátaxis gives the tier and where CGP
  diverges, how a concept document is rewritten into one, the fixed page shape, specs for the three
  pages the homepage offloads to, and where the section sits in the docs tree.
- [tutorial.md](website/writing-guides/tutorial.md) — the tutorials: independent outcome-named pages,
  the first-principles and applied registers, the six obligations taken from Diátaxis and the two rules
  rejected, the problem-before-construct and explicit-before-sugar orderings, and the checking and
  tooling every tutorial owes.
- [release-announcement.md](website/writing-guides/release-announcement.md) — the blog's most repeated
  artifact and the only page type specified in the author's voice: the two readers it serves, the
  clear lead, the placement of short announcements before a long walkthrough, the announcement's
  parts, the breaking-changes obligation from the removal ledger, and the publication mechanics.
- [release-notes.md](website/writing-guides/release-notes.md) — the dated release-notes pages under
  `docs/release-notes/`, one per official release of `cgp`, `cargo-cgp`, `cgp-serde`, and
  Hypershell, in point-first style: the page as the upgrader's layer and the release document as the
  finer-detail one, the four sources with the diff deciding, the page's parts from Compatibility and
  Upgrading to Security, the entry form for breaking changes and deprecations, the newest-first
  ordering, and the checks against the diff.
- [project.md](website/writing-guides/project.md) — the Projects section ported from the internal
  project sections: the seven page kinds and the internal document behind each, the example page as a
  short applied-register tutorial (*New to CGP?*, the problem and its cost without CGP, a run, a
  walkthrough by idea, the named pattern, and a verified change to try), one reference page per
  project construct and what folds onto another's page, a limitations page with no bugs or missing
  features on any public page, the link map and the rule against placeholder pages, and project code
  verified against its own repository with diagnostics from the source-built `cargo-cgp`.
- [tooling.md](website/writing-guides/tooling.md) — the pages documenting a program the reader runs
  rather than a construct they write: why a tool's page fails differently, the nine-page section shape
  with its reading, editor, and lookup pages, quoting real output from the program shown, writing against the
  release the site ships with, the Linux-only rule, and the version-free concession.
- [orientation.md](website/writing-guides/orientation.md) — the routing pages: what separates
  orientation from persuading, teaching, arguing and specifying; the Introduction's three parts; the
  Overview's feature tour; the Quickstart's ten-minute target, its one-context program, and the
  boundary against Hello World; the Resources section, its Videos page, and its Community page; the
  Contribute page's routes and the two sections that stay in the author's hands; and what must never
  appear on any of them.
- [reference.md](website/writing-guides/reference.md) — the canonical per-construct reference ported
  from the internal one: why the site rather than docs.rs is canonical, the six-section layered descent
  serving beginner to advanced on one page, the obligation to cover every form the parser accepts and
  to enumerate against it, near-one-page-per-construct with four consolidations, the replacement for
  every internal link target, the external Rust documentation table, and the glossary page with its
  three sections, the definition-and-route entry, and the heading level every term needs to be linkable.
- [knowledge-base.md](website/writing-guides/knowledge-base.md) — the four pages explaining the
  public knowledge base: why they are the second, bounded exception to the one-way link rule, the
  shape that keeps the process page apart from the two how-to pages, what a how-to page owes its
  reader as the site's first of the kind, what must not appear on them, and why prompt templates
  wait until they have been tested.
- [related-work.md](website/writing-guides/related-work.md) — the comparison pages ported from the
  internal related-work documents: the four transformations of the port (retire the positioning section
  and apply it as structure, compress the refresher, re-point every link, keep Sources), the page shape
  from the *In your terms* table to the section where the other tool wins and its form for a page
  that compares several systems, the rules for writing about
  another community's tool, code verification in two languages, the index, and the placement after
  Concepts under the label *Comparisons*.

### `website/blog/`

- [README.md](website/blog/README.md) — how stale the posts are, the chronological catalog, the drafts
  on branches, the five breaking changes that account for the drift, and the publication conventions.
- [early-preview-announcement.md](website/blog/early-preview-announcement.md) — the launch post, CGP's
  origin in the Hermes relayer, and a 2025 plan since resolved by other means.
- [v0-3-0-release.md](website/blog/v0-3-0-release.md) — abstract types via the removed `cgp_type!`,
  the first getter macros, `CanWrapError`, and the error and runtime crates.
- [v0-4-0-release.md](website/blog/v0-4-0-release.md) — the release that made CGP debuggable:
  `IsProviderFor`, `check_components!`, plus `#[cgp_context]` and the preset system.
- [v0-4-1-release.md](website/blog/v0-4-1-release.md) — the `cgp-handler` crate introducing
  `Handler`, `Computer`, and `Producer`.
- [hypershell-release.md](website/blog/hypershell-release.md) — the site's longest post: building a
  type-level DSL, with a self-contained CGP primer and a candid disadvantages section.
- [extensible-datatypes-part-1.md](website/blog/extensible-datatypes-part-1.md) — extensible records,
  enum casts, and modular application construction from independent builder providers.
- [extensible-datatypes-part-2.md](website/blog/extensible-datatypes-part-2.md) — extensible variants
  applied to the expression problem, with the `serde::Visitor` motivation.
- [extensible-datatypes-part-3.md](website/blog/extensible-datatypes-part-3.md) — the record
  internals: constraint propagation, partial records, and the builder dispatchers.
- [extensible-datatypes-part-4.md](website/blog/extensible-datatypes-part-4.md) — the variant
  internals: `Void`, exhaustive extraction, the casts, and the monadic visitor dispatchers.
- [v0-5-0-release.md](website/blog/v0-5-0-release.md) — `#[derive(CgpData)]`, `#[cgp_auto_dispatch]`,
  monadic computation, and the removal of `Async` for the `Send`-recovery pattern.
- [v0-6-0-release.md](website/blog/v0-6-0-release.md) — `#[cgp_impl]`, direct delegation on the
  context, and the removal of `HasCgpProvider`.
- [cgp-serde-release.md](website/blog/cgp-serde-release.md) — Serde as CGP components, two apps
  encoding the same data differently, and arena-allocating deserialization.
- [v0-6-1-release.md](website/blog/v0-6-1-release.md) — implicit context types, `#[check_providers]`,
  and associated types in getter traits.
- [new-website.md](website/blog/new-website.md) — the Zola-to-Docusaurus migration, the stock-install
  policy, and the project's disclosed use of LLM assistance.
- [v0-7-0-release.md](website/blog/v0-7-0-release.md) — the attribute suite (`#[cgp_fn]`,
  `#[implicit]`, `#[uses]`, `#[use_provider]`, `#[use_type]`) and the removal of `#[cgp_context]`.
- [rustlab-2025-coherence.md](website/blog/rustlab-2025-coherence.md) — the conference talk
  transcript, and the clearest published account of why coherence exists and why specialization
  cannot replace it.
- [v0-8-0-release.md](website/blog/v0-8-0-release.md) — the release-branch draft: namespace wiring,
  defaults, verified cargo-cgp diagnostics, documentation and optional agent support, migration,
  code-verification coverage, and the remaining publication steps.
- [incoherent-rust-today.md](website/blog/incoherent-rust-today.md) — the published post reading CGP
  against the dictionary-passing and incoherent-traits discussion as a place to try those designs today,
  and what it needed before publication.

### `website/projects/`

- [README.md](website/projects/README.md) — the blueprint for the Projects section, partly
  published: the deep dives it replaces, the section index, the four gating conditions, the order of
  the remaining work, the inbound links, and the shape of a plan.
- [cgp-examples.md](website/projects/cgp-examples.md) — the plan and record of the cgp-examples
  section: the 14 pages written for the crate index, `expression`, and `web-app` and the revisions
  they were verified against, the `builder`, `transfer`, and `greet` pages still to write, the
  per-example records they need first, and the code changes the repository needs first.
- [hypershell.md](website/projects/hypershell.md) — the plan and record of the Hypershell section: the
  21 pages written and the revisions they were verified against, the provider-quoting pages and the
  reference of about 75 construct pages that wait on code changes, the comparison with shell scripts,
  and the release the install instructions need.
- [cgp-serde.md](website/projects/cgp-serde.md) — the plan and record of the cgp-serde section: the
  49 pages written and the revisions they were verified against, the two arena examples and three
  component pages that wait on the repository's code changes (attribute removals, arena-test
  cleanups, and a recommended namespace).
- [error-backends.md](website/projects/error-backends.md) — one walkthrough per crate, the shared design
  and guides, 15 construct pages, no limitations page, the verified wiring the eyre and std records
  still need, and publication gated on the `cgp` release.

### `website/tutorials/`

- [README.md](website/tutorials/README.md) — what a tutorial's teaching contract fixes, the catalog,
  and the document shape.
- [hello-world.md](website/tutorials/hello-world.md) — the single-page first contact: one CGP
  function, two contexts, and an optional desugaring appendix.
- [storage-backend.md](website/tutorials/storage-backend.md) — the applied-register tutorial: a
  profile-picture lookup on an application context, a test backend through a component and two
  providers, a checked wiring, and how its code and quoted output are verified.
- [area-calculation.md](website/tutorials/area-calculation.md) — the four-page series from plain
  functions to higher-order providers and on to catching a mis-wiring, its two load-bearing orderings,
  and the vocabulary extension its Checking and Debugging page makes.

## `releases/`

- [releases/README.md](releases/README.md) — why the base keeps one historical section, its two layers
  with the website's release-notes pages, the **removal ledger** dating every renamed or deleted
  construct, the catalog of releases, the three places the upstream changelog disagrees with the tags,
  and the steps for adding a release's document and its notes page.
- [v0-1-0.md](releases/v0-1-0.md) — 2024-09-02, the first crates.io publication, predating the public
  announcement; every idea present, almost every name since changed.
- [v0-2-0.md](releases/v0-2-0.md) — 2024-12-08, the pre-launch cleanup: `#[cgp_component]`, and the
  type-level vocabulary in essentially its final form.
- [v0-3-0.md](releases/v0-3-0.md) — 2025-01-08, abstract types, the getter macros, `CanWrapError`,
  and the error and runtime crates.
- [v0-3-1.md](releases/v0-3-1.md) — 2025-01-16, a patch release whose async error aliases were all
  removed two releases later.
- [v0-4-0.md](releases/v0-4-0.md) — 2025-05-09, the debuggability release: `IsProviderFor`,
  `check_components!`, presets, `#[cgp_context]`, and the first datatype-generic support.
- [v0-4-1.md](releases/v0-4-1.md) — 2025-06-14, the `cgp-handler` crate and the computation family
  everything later is built on.
- [v0-4-2.md](releases/v0-4-2.md) — 2025-07-07, extensible records and variants, the builder and
  visitor patterns, and safe enum casting.
- [v0-5-0.md](releases/v0-5-0.md) — 2025-10-12, the stabilization release: `#[derive(CgpData)]`,
  `#[cgp_auto_dispatch]`, monads, `StaticString`, and the removal of `Async`.
- [v0-6-0.md](releases/v0-6-0.md) — 2025-10-26, `#[cgp_impl]`, direct delegation on the context, and
  the removal of `HasCgpProvider`.
- [v0-6-1.md](releases/v0-6-1.md) — 2026-02-01, implicit context types, `#[check_providers]`, and
  associated types in getter traits; all three still current.
- [v0-7-0.md](releases/v0-7-0.md) — 2026-02-28, the most recent shipped release: the attribute suite
  and the removal of `#[cgp_context]`; its changelog entry is mislabelled v0.6.2.
- [v0-8-0.md](releases/v0-8-0.md) — released 18 November 2026: namespaces and
  paths, the `open` statement, the removal of presets, the `no_std` build and its `alloc` feature,
  the syntax and behavior changes since v0.7.0, and why it is not v0.7.1.
- [v0-9-0.md](releases/v0-9-0.md) — the release after v0.8.0: the `#[handle_error]` attribute, the
  error components with a context, the formatted error message, the kind traits, the logging
  components and `#[handle_log]`, CGP modules and open imports, dyn providers, and editor navigation
  through the span helpers.

## `projects/`

- [projects/README.md](projects/README.md) — what qualifies as an ecosystem project (a library, a
  demonstration repository such as cgp-examples, or separate crates shipped from a member repository
  such as the error backends), how a project section grows from one README into its
  shape, one subdirectory per subproject where a project has several, and how each connects to an
  example, a published post, a set of constructs, and its section of the website's Projects pages.
- [projects/hypershell/README.md](projects/hypershell/README.md) — the type-level shell-scripting
  DSL: what it is, which revision the documents describe (`main`, the 0.2.0 release built on
  namespaces), the crate split, the confirmed gaps, the section catalog, and the public material the
  documents feed.
- [projects/hypershell/architecture/README.md](projects/hypershell/architecture/README.md) — the whole
  design on one page: programs as types, interpretation by one provider per syntax, three wiring
  layers, input dispatch through path keys, abstract errors, and the backend crate split.
- [projects/hypershell/architecture/abstract-syntax.md](projects/hypershell/architecture/abstract-syntax.md)
  — empty marker structs as syntax, the handler, argument, argument-list, and control syntax, the
  internal core syntax, and the `hypershell!` surface layer.
- [projects/hypershell/architecture/interpretation.md](projects/hypershell/architecture/interpretation.md)
  — `Handler` as the interpreter, providers matching one syntax shape, the four extractors and two
  updaters, calling back into the context and `Call`, recursion over type-level lists, and the control
  syntax.
- [projects/hypershell/architecture/assembly.md](projects/hypershell/architecture/assembly.md) — the
  prefix scheme, backend bundles that `open` their components, `HypershellNamespace`'s routes, one-line
  contexts and context entries, and one lookup traced end to end.
- [projects/hypershell/architecture/streams-and-input-dispatch.md](projects/hypershell/architecture/streams-and-input-dispatch.md)
  — the three stream wrapper types, two-segment `Code.Input` keys that dispatch on the input, adapters
  built into a syntax's wiring, which stage accepts which input, and how streaming stages run.
- [projects/hypershell/architecture/error-handling.md](projects/hypershell/architecture/error-handling.md)
  — providers naming error sources and borrowed details, the anyhow wiring and raising aggregate, the
  doubly listed error types, and a streamed stage's failure arriving as an I/O error.
- [projects/hypershell/architecture/crate-layout.md](projects/hypershell/architecture/crate-layout.md)
  — the nine crates and their dependency graph, module layout and the prelude, and the build facts:
  nightly with the new trait solver, and `cgp` from crates.io.
- [projects/hypershell/reference/README.md](projects/hypershell/reference/README.md) — the catalog,
  the two template adaptations, and tables of every syntax type, component, provider, bundle, and
  context with its crate, interpreter, route, and import path.
- [projects/hypershell/reference/execution.md](projects/hypershell/reference/execution.md) —
  `SimpleExec`, `StreamingExec`, `CoreExec`, the `CommandUpdater` component with `WithArgs` and
  `FieldArgs`, and the execution error types.
- [projects/hypershell/reference/arguments.md](projects/hypershell/reference/arguments.md) — the
  string, command, and URL extractors and their abstract types, `StaticArg`, `FieldArg`, `JoinArgs`,
  `UrlEncodeArg`, and the layered providers.
- [projects/hypershell/reference/http.md](projects/hypershell/reference/http.md) — the simple,
  streaming, and core requests, the method markers and extractor, headers, `HasReqwestClient`, and
  `ErrorResponse`.
- [projects/hypershell/reference/streams-and-io.md](projects/hypershell/reference/streams-and-io.md)
  — the conversion syntax, `ReadFile` and `WriteFile`, the stream wrappers, the adapter providers, and
  the two input dispatchers.
- [projects/hypershell/reference/json.md](projects/hypershell/reference/json.md) — `EncodeJson` and
  `DecodeJson`.
- [projects/hypershell/reference/control.md](projects/hypershell/reference/control.md) — `Pipe`,
  `Call`, `Use`, `ConvertTo`, `Box`, and `ReturnInput`.
- [projects/hypershell/reference/extensions.md](projects/hypershell/reference/extensions.md) — the
  checksum crate's `Checksum` and `BytesToHex`, and the tungstenite crate's `WebSocket`.
- [projects/hypershell/reference/contexts-and-namespace.md](projects/hypershell/reference/contexts-and-namespace.md)
  — `HypershellNamespace`'s full route table, `HypershellErrorHandler`, the bundles, `HypershellCli`,
  `HypershellHttp`, and the prelude.
- [projects/hypershell/reference/macro.md](projects/hypershell/reference/macro.md) — the rewriting
  rules of `hypershell!` and its four confirmed edges.
- [projects/hypershell/examples/README.md](projects/hypershell/examples/README.md) — the catalog of the
  repository's runnable programs with what each needs and whether it works, the boundary with the
  top-level example, and the examples library's `Compare`, `If`, and extension namespaces.
- [projects/hypershell/examples/hello.md](projects/hypershell/examples/hello.md) — `echo hello world!`
  on `HypershellCli`.
- [projects/hypershell/examples/hello-name.md](projects/hypershell/examples/hello-name.md) — a runtime
  argument read with `FieldArg` from a custom context.
- [projects/hypershell/examples/http-checksum-cli.md](projects/hypershell/examples/http-checksum-cli.md)
  — `curl | sha256sum | cut` as three streaming stages.
- [projects/hypershell/examples/http-checksum-client.md](projects/hypershell/examples/http-checksum-client.md)
  — the same with a native streaming request.
- [projects/hypershell/examples/http-checksum-native.md](projects/hypershell/examples/http-checksum-native.md)
  — the same with the checksum extension, joined by changing the namespace.
- [projects/hypershell/examples/nix-manual.md](projects/hypershell/examples/nix-manual.md) — a native
  request feeding `tr` and `grep`.
- [projects/hypershell/examples/save-webpage.md](projects/hypershell/examples/save-webpage.md) — a
  streaming request written to a file.
- [projects/hypershell/examples/github-issues.md](projects/hypershell/examples/github-issues.md) — a
  joined, encoded URL, a header, and JSON decoded into a Rust type.
- [projects/hypershell/examples/rust-playground.md](projects/hypershell/examples/rust-playground.md)
  — JSON in both directions on `HypershellHttp`; not run, since it publishes a gist.
- [projects/hypershell/examples/bluesky.md](projects/hypershell/examples/bluesky.md) — an endless
  stream from `websocat` under `nix-shell`.
- [projects/hypershell/examples/bluesky-websocket.md](projects/hypershell/examples/bluesky-websocket.md)
  — the same with the WebSocket extension wired on the context.
- [projects/hypershell/examples/parallel-compare.md](projects/hypershell/examples/parallel-compare.md)
  — two sub-pipelines compared concurrently, one through a redirect.
- [projects/hypershell/examples/compare-and-branch.md](projects/hypershell/examples/compare-and-branch.md)
  — a comparison driving `If`; no confirmed run.
- [projects/hypershell/guides/README.md](projects/hypershell/guides/README.md) — the guide catalog.
- [projects/hypershell/guides/writing-a-program.md](projects/hypershell/guides/writing-a-program.md)
  — the prelude and a context, fields as runtime values, simple against streaming stages, adapters
  between stages, the input to pass, checking a program, and the toolchain.
- [projects/hypershell/guides/extending-the-language.md](projects/hypershell/guides/extending-the-language.md)
  — adding handler, argument, and control syntax, registering an error type, extension namespaces
  against context entries, and the three ways to replace an interpretation the namespace already
  binds.
- [projects/hypershell/guides/debugging.md](projects/hypershell/guides/debugging.md) — checking before
  reading errors, and a missing field, disagreeing stages, unrouted syntax and error types, an
  unresolvable provider, a conflicting rebinding, and macro failures, each with its `cargo cgp check`
  root cause.
- [projects/hypershell/testing.md](projects/hypershell/testing.md) — the four tests, the compile-only
  coverage the examples add, and the failure paths, checks, and syntax nothing exercises.
- [projects/hypershell/issues.md](projects/hypershell/issues.md) — the confirmed defects (a streamed
  body not following redirects, the unusable `StreamToLines`), missing features, and housekeeping.
- [projects/hypershell/releases.md](projects/hypershell/releases.md) — the companion of Hypershell's
  release-notes pages: per release, its dates and old notes and the diff findings the page omits.
- [writing-guide.md](projects/writing-guide.md) — the rules for a project section: verified against the
  project's source, probes rather than reading alone, leaving CGP itself to `cgp/`, the section shape,
  reference entries, public material, and registration.
- [projects/cgp-serde/README.md](projects/cgp-serde/README.md) — Serde rebuilt as CGP components: what
  it is, which revision the documents describe (`main`, the 0.3.0 release, and how 0.2.0 differs),
  the crate split, the confirmed gaps, the section catalog, and the public material the documents
  feed.
- [projects/cgp-serde/architecture/README.md](projects/cgp-serde/architecture/README.md) — the whole
  design on one page: replacing only Serde's data-type layer, the value moved into a parameter,
  re-entry, one struct for both directions, derive-free records, context-supplied services, and the
  crate split.
- [projects/cgp-serde/architecture/serde-bridge.md](projects/cgp-serde/architecture/serde-bridge.md) —
  the Serde layer cgp-serde replaces and the ones it keeps, `UseSerde` and the adapters as the two
  directions of the bridge, errors reported through the format and raised at the JSON boundary, and
  the map-not-struct and undeclared-length output changes.
- [projects/cgp-serde/architecture/component-design.md](projects/cgp-serde/architecture/component-design.md)
  — the value moved out of `Self` as the modularity hierarchy's tier 4 and its costs, the
  `Serialize…`/`Deserialize…` naming convention with the full serializer-deserializer pairing table,
  and `'de` as a component parameter.
- [projects/cgp-serde/architecture/derive-free-records.md](projects/cgp-serde/architecture/derive-free-records.md)
  — replacing the per-trait derive with CGP's field traits, the derives each direction needs, and what
  the approach gives up: attributes, per-field encodings, and tuple structs and enums.
- [projects/cgp-serde/architecture/context-services.md](projects/cgp-serde/architecture/context-services.md)
  — providers drawing services from the context, the deserializer/component/implementation layers of
  the arena support against the simplified form, and the lifetimes that let values outlive the context.
- [projects/cgp-serde/architecture/crate-layout.md](projects/cgp-serde/architecture/crate-layout.md) —
  the five crates and their dependency graph, why allocation is two crates, the shared module names,
  and the `no_std`, edition, and toolchain facts.
- [projects/cgp-serde/architecture/reentrant-providers.md](projects/cgp-serde/architecture/reentrant-providers.md)
  — how composite providers hand nested values back to the context by direct call or through the
  `SerializeWithContext`/`DeserializeWithContext` adapters, which providers re-enter for what, and why
  wiring cycles and recursive data types fail with `E0275`.
- [projects/cgp-serde/guides/README.md](projects/cgp-serde/guides/README.md) — the guide catalog.
- [projects/cgp-serde/guides/wiring-a-context.md](projects/cgp-serde/guides/wiring-a-context.md) —
  opening the components, finding every type the traversal reaches, key syntax for references,
  lifetimes, and arrays, the error components, checking with `Life<'de>`, and the missing namespace.
- [projects/cgp-serde/guides/writing-a-provider.md](projects/cgp-serde/guides/writing-a-provider.md) —
  one struct for both directions, direct and adapter re-entry, errors through `Error::custom`, and the
  pitfalls the library's own defects show.
- [projects/cgp-serde/guides/debugging-wiring.md](projects/cgp-serde/guides/debugging-wiring.md) —
  missing nested, reference, and intermediate entries, a check without `Life<'de>`, the JSON helper
  without error wiring, self-dependency and recursive types (`E0275`), and unparseable array keys,
  each with its code and `cargo cgp check` output.
- [projects/cgp-serde/guides/formats.md](projects/cgp-serde/guides/formats.md) — serializing with any
  format, the three `serde_json` deserialization entry points, which formats fit the output, and
  writing an entry point for another format.
- [projects/cgp-serde/examples/README.md](projects/cgp-serde/examples/README.md) — the catalog of the
  five examples in the `cgp-serde-examples` crate, with how to run each and its test, what it printed, the
  environmental, parameter-targeted shape they all wire, and the boundary with the top-level example.
- [projects/cgp-serde/examples/basic.md](projects/cgp-serde/examples/basic.md) — one struct
  round-tripped through JSON by the `TryComputer` JSON providers, with bytes as hex and anyhow errors.
- [projects/cgp-serde/examples/messages.md](projects/cgp-serde/examples/messages.md) — the
  two-application demo, the three entries that differ, the entries the traversal needs, and the
  missing-`i64` diagnostic.
- [projects/cgp-serde/examples/events.md](projects/cgp-serde/examples/events.md) — chat events,
  an enum of record payloads, serialized and deserialized by a server and an inspector, and each
  application's JSON read by the other: a fast failure one way, a silent base64 misread the other.
- [projects/cgp-serde/examples/arena-simplified.md](projects/cgp-serde/examples/arena-simplified.md)
  — borrowed values allocated into a context-supplied arena by a local getter and deserializer;
  a redundant check, and a getter an implicit argument could replace.
- [projects/cgp-serde/examples/arena.md](projects/cgp-serde/examples/arena.md) — the same through the
  layered allocation crates, the missing-allocator diagnostic, and the dead JSON handler wiring.
- [projects/cgp-serde/serde-comparison.md](projects/cgp-serde/serde-comparison.md) — what cgp-serde
  keeps from Serde and adds to it, how Serde's idioms map onto wiring, what it lacks, and when plain
  Serde is the better choice.
- [projects/cgp-serde/testing.md](projects/cgp-serde/testing.md) — the five examples' tests and their
  checks, the record and variant provider suites and their shared helpers, the `trybuild`
  compile-fail tests, the tests that pin a known issue, which providers are asserted or never
  exercised, and the untested failure paths.
- [projects/cgp-serde/issues.md](projects/cgp-serde/issues.md) — the confirmed defects (byte
  round-trip, owned bytes, borrowed strings, the `'static`-only variant serializer, undeclared
  lengths), missing features, and housekeeping.
- [projects/cgp-serde/releases.md](projects/cgp-serde/releases.md) — the companion of cgp-serde's
  release-notes pages: per release, its dates and old notes and the diff findings the page omits.
- [projects/cgp-serde/reference/README.md](projects/cgp-serde/reference/README.md) — the catalog,
  and tables of every public item and provider with its crate, direction, bounds, context
  dependencies, and import path.
- [projects/cgp-serde/reference/components.md](projects/cgp-serde/reference/components.md) —
  `CanSerializeValue` and `CanDeserializeValue`: the two components, the unsized `Value` no provider
  accepts, the `'de` lifetime and `Life<'de>` in checks, and the legacy `UseDelegate` attribute.
- [projects/cgp-serde/reference/context-adapters.md](projects/cgp-serde/reference/context-adapters.md)
  — `SerializeWithContext` and `DeserializeWithContext`: the public adapters that start a
  serialization through a context, and how to drive the seed with a format's deserializer.
- [projects/cgp-serde/reference/use-serde.md](projects/cgp-serde/reference/use-serde.md) —
  `UseSerde`: reusing a type's own Serde impls, and why the context's wiring stops at a value handed
  to it.
- [projects/cgp-serde/reference/strings-and-bytes.md](projects/cgp-serde/reference/strings-and-bytes.md)
  — `SerializeString`, `SerializeBytes`, and `TryDeserializeBytes`: the leaf text and byte
  providers, and why bytes do not round-trip through JSON.
- [projects/cgp-serde/reference/conversions.md](projects/cgp-serde/reference/conversions.md) —
  `SerializeWithDisplay`, `DeserializeWithFromStr`, `SerializeFrom`, `TrySerializeFrom`, and
  `SerializeDeref`: encoding through a converted value, and the borrowed-string limit of
  `DeserializeWithFromStr`.
- [projects/cgp-serde/reference/collections.md](projects/cgp-serde/reference/collections.md) —
  `SerializeIterator` and `DeserializeExtend`: sequences whose items follow the context, the
  reference entry iteration needs, and maps as sequences of pairs.
- [projects/cgp-serde/reference/default-values.md](projects/cgp-serde/reference/default-values.md) —
  `DeserializeDefault`: the one higher-order serialization provider, which defaults a null value but
  not a missing field.
- [projects/cgp-serde/reference/encodings.md](projects/cgp-serde/reference/encodings.md) —
  `SerializeHex`, `SerializeBase64`, `SerializeRfc3339Date`, and `SerializeTimestamp`: the
  per-application encodings in `cgp-serde-extra`, with their exact formats and errors.
- [projects/cgp-serde/reference/json.md](projects/cgp-serde/reference/json.md) — The
  `cgp-serde-json` codes, providers, and `deserialize_json_string` method: JSON as wireable
  `TryComputer` operations, readers, borrowing, and the error wiring they need.
- [projects/cgp-serde/reference/allocation.md](projects/cgp-serde/reference/allocation.md) —
  `CanAlloc`, `DeserializeAndAllocate`, `HasArena`, and `AllocateWithArena`: deserializing borrowed
  values into a context-supplied arena, layered so the allocator is a wiring choice.
- [projects/cgp-serde/reference/records.md](projects/cgp-serde/reference/records.md) —
  `SerializeRecordFields` and `DeserializeRecordFields`: the minimum derives per direction, the map
  format, missing, duplicate, and unknown fields, and the format limits of a map without a declared
  length.
- [projects/cgp-serde/reference/variants.md](projects/cgp-serde/reference/variants.md) —
  `SerializeVariantFields`, `DeserializeVariantFields`, and `SerializeUnit`: enums in Serde's
  externally tagged form, one payload or none per variant, `Nil` for a variant with no fields, the
  rejection messages, and the serializer's `'static` limit.
- [projects/cgp-examples/README.md](projects/cgp-examples/README.md) — the repository of five
  independent example crates: what each demonstrates, its context shape, worked example, citing post,
  whether it runs, the revision the documents describe and the unmerged
  `profile-picture` branch, the build setup, workspace gaps, and the subproject catalog.
- [projects/cgp-examples/constructs.md](projects/cgp-examples/constructs.md) — each CGP construct the
  five crates use, mapped to the subproject documents that show it in running code.
- [projects/cgp-examples/transfer/README.md](projects/cgp-examples/transfer/README.md) — the
  money-transfer HTTP service: its endpoints and seeded data, how to run it and what it returned, its
  idioms, its confirmed gaps, the section catalog, and the worked example and techniques it applies.
- [projects/cgp-examples/transfer/architecture/README.md](projects/cgp-examples/transfer/architecture/README.md)
  — the design on one page: abstract types only, one endpoint component dispatched per marker, wrappers
  nested per endpoint, status-typed errors, a one-struct backend, three wiring tables and one override,
  and HTTP outside the components.
- [projects/cgp-examples/transfer/architecture/module-layout.md](projects/cgp-examples/transfer/architecture/module-layout.md)
  — the five modules, what each holds and depends on, and the three dependencies that cross the split.
- [projects/cgp-examples/transfer/architecture/error-design.md](projects/cgp-examples/transfer/architecture/error-design.md)
  — one `AppError` raised with status markers, the per-detail dispatch wired only for `String`, the
  unwired anyhow provider, and the failures Axum answers itself.
- [projects/cgp-examples/transfer/architecture/namespace-organization.md](projects/cgp-examples/transfer/architecture/namespace-organization.md)
  — the prefix tree, what `MockNamespace` binds and why it cannot be partly overridden,
  `DefaultApiHandlers` as a looped table, and the one transfer path `MockApp` wires itself.
- [projects/cgp-examples/transfer/architecture/request-lifecycle.md](projects/cgp-examples/transfer/architecture/request-lifecycle.md)
  — a balance query and a transfer traced through all nine steps, and the status and body recorded for
  every path against the running server.
- [projects/cgp-examples/transfer/reference/README.md](projects/cgp-examples/transfer/reference/README.md)
  — tables of every component, provider, and other public item, with paths, bindings, requirements, and
  modules.
- [projects/cgp-examples/transfer/reference/domain-types.md](projects/cgp-examples/transfer/reference/domain-types.md)
  — the five `#[cgp_type]` abstract types, their bounds, and their bindings.
- [projects/cgp-examples/transfer/reference/components.md](projects/cgp-examples/transfer/reference/components.md)
  — `CanHandleApi`, `CanRaiseHttpError`, the two auth and two finance components, and the endpoint and
  status markers.
- [projects/cgp-examples/transfer/reference/api-handlers.md](projects/cgp-examples/transfer/reference/api-handlers.md)
  — `HandleQueryBalance`, `HandleTransfer`, `QueryBalanceResponse`, and the five request getters.
- [projects/cgp-examples/transfer/reference/wrappers.md](projects/cgp-examples/transfer/reference/wrappers.md)
  — `HandleFromRequest`, `HandleFromResponse`, `ResponseToJson`, `UseBasicAuth`, and
  `NoTransferToSelf`.
- [projects/cgp-examples/transfer/reference/error-providers.md](projects/cgp-examples/transfer/reference/error-providers.md)
  — `IsStatusCode`, `DisplayHttpError`, `HandleHttpErrorWithAnyhow`, and `AppError`.
- [projects/cgp-examples/transfer/reference/mock-backend.md](projects/cgp-examples/transfer/reference/mock-backend.md)
  — `UseMockedApp`'s four impls, their `#[default_impl]` registrations, and how its transfer treats a
  self-transfer.
- [projects/cgp-examples/transfer/reference/wiring.md](projects/cgp-examples/transfer/reference/wiring.md)
  — `MockNamespace`, `DefaultApiHandlers`, and `MockApp` with its seed data, wiring, and check.
- [projects/cgp-examples/transfer/reference/http-layer.md](projects/cgp-examples/transfer/reference/http-layer.md)
  — `CanHandleApiSend`, `CanAddRoute`, `CanAddMainApiRoutes`, `handle_api_error`, `CanAddApiRoutes`,
  the request types, `DemoCurrency`, and the binary's startup.
- [projects/cgp-examples/transfer/guides/README.md](projects/cgp-examples/transfer/guides/README.md)
  — the two probe-verified guides.
- [projects/cgp-examples/transfer/guides/adding-an-endpoint.md](projects/cgp-examples/transfer/guides/adding-an-endpoint.md)
  — the six pieces a new endpoint needs and where each goes, and adding one from a downstream crate
  through its own context.
- [projects/cgp-examples/transfer/guides/swapping-the-backend.md](projects/cgp-examples/transfer/guides/swapping-the-backend.md)
  — a new backend provider, the namespace it needs, the `[CGP-E011]` error from overriding
  `MockNamespace`, and the context that joins it.
- [projects/cgp-examples/transfer/testing.md](projects/cgp-examples/transfer/testing.md) — the
  compile-time checks the crate relies on, the manual script, and what no test exercises.
- [projects/cgp-examples/transfer/issues.md](projects/cgp-examples/transfer/issues.md) — the
  missing features, housekeeping, and where the crate's README disagrees with the code.
- [projects/cgp-examples/expression/README.md](projects/cgp-examples/expression/README.md) — the
  modular arithmetic interpreter: its language and two operations, the four contexts, its idioms, its
  gaps, where the part 2 post's code now lives, and the section catalog.
- [projects/cgp-examples/expression/architecture/README.md](projects/cgp-examples/expression/architecture/README.md)
  — the design on one page: operators generic over the expression, one provider per operator and
  operation, the two computation components, abstract output types, input dispatch with a wrapper,
  and independent contexts.
- [projects/cgp-examples/expression/architecture/dispatch-layers.md](projects/cgp-examples/expression/architecture/dispatch-layers.md)
  — the two ways the contexts key input and operation dispatch with `open`, and the `E0275` overflow
  the dispatch wrappers prevent.
- [projects/cgp-examples/expression/reference/README.md](projects/cgp-examples/expression/reference/README.md)
  — tables of every provider, with its input, component, wiring, and requirements, and of the other
  items.
- [projects/cgp-examples/expression/reference/types.md](projects/cgp-examples/expression/reference/types.md)
  — the operator structs, `List` and `Ident`, the language enums, and the closed `classic` interpreter.
- [projects/cgp-examples/expression/reference/abstract-types-and-getters.md](projects/cgp-examples/expression/reference/abstract-types-and-getters.md)
  — `HasMathExprType`, `HasLispExprType`, and the `BinarySubExpression` getter.
- [projects/cgp-examples/expression/reference/eval-providers.md](projects/cgp-examples/expression/reference/eval-providers.md)
  — `EvalAdd`, `EvalMultiply`, `EvalLiteral`, `EvalSubtract`, `EvalNegate`, and the unwired
  `EvalSubtractWithNegate`.
- [projects/cgp-examples/expression/reference/to-lisp-providers.md](projects/cgp-examples/expression/reference/to-lisp-providers.md)
  — `PlusToLisp`, `TimesToLisp`, `LiteralToLisp`, and `BinaryOpToLisp`, with the local sub-enums they
  upcast from.
- [projects/cgp-examples/expression/reference/dispatchers.md](projects/cgp-examples/expression/reference/dispatchers.md)
  — the per-context `DispatchEval` and `DispatchToLisp` wrappers and the keys that reach them.
- [projects/cgp-examples/expression/examples/README.md](projects/cgp-examples/expression/examples/README.md)
  — the four contexts in teaching order, with their tests and probe results.
- [projects/cgp-examples/expression/examples/add-mult.md](projects/cgp-examples/expression/examples/add-mult.md)
  — evaluation by value and conversion by reference, each keyed by input, and its two tests.
- [projects/cgp-examples/expression/examples/add-mult-binary-op.md](projects/cgp-examples/expression/examples/add-mult-binary-op.md)
  — the same with one generic `BinaryOpToLisp`, untested and probed.
- [projects/cgp-examples/expression/examples/add-mult-code.md](projects/cgp-examples/expression/examples/add-mult-code.md)
  — both operations in `ComputerRef`, keyed by operation code and input together.
- [projects/cgp-examples/expression/examples/add-mult-neg.md](projects/cgp-examples/expression/examples/add-mult-neg.md)
  — the extended language with subtraction and negation, evaluation only, and its test.
- [projects/cgp-examples/expression/testing.md](projects/cgp-examples/expression/testing.md) — what the
  three tests and four check blocks pin, why the per-operator check entries matter, and what nothing
  tests.
- [projects/cgp-examples/expression/issues.md](projects/cgp-examples/expression/issues.md) — missing
  features and housekeeping.
- [projects/cgp-examples/builder/README.md](projects/cgp-examples/builder/README.md) — the application
  builder: application contexts assembled from per-subsystem builder providers, the five builder
  contexts, its idioms, its gaps, where the part 1 post's code now lives, and the section catalog.
- [projects/cgp-examples/builder/architecture/README.md](projects/cgp-examples/builder/architecture/README.md)
  — the design on one page: builders as handlers, default and configurable builders, name-driven
  merging, builder contexts as configuration plus wiring, target selection by code, and plain
  application structs.
- [projects/cgp-examples/builder/reference/README.md](projects/cgp-examples/builder/reference/README.md)
  — tables of every provider, with its output, users, and requirements, and of the other items.
- [projects/cgp-examples/builder/reference/subsystem-providers.md](projects/cgp-examples/builder/reference/subsystem-providers.md)
  — the nine builder providers, their output structs, and how they read configuration.
- [projects/cgp-examples/builder/reference/application-contexts.md](projects/cgp-examples/builder/reference/application-contexts.md)
  — the four application structs and the SQLite `App`'s two hand-written constructors.
- [projects/cgp-examples/builder/reference/builder-contexts.md](projects/cgp-examples/builder/reference/builder-contexts.md)
  — the five builder contexts, the three target markers, and the two `main` functions.
- [projects/cgp-examples/builder/testing.md](projects/cgp-examples/builder/testing.md) — what the five
  check blocks catch, with probes of a missing field and a missing provider, what a probe ran against
  every builder, and what nothing tests.
- [projects/cgp-examples/builder/issues.md](projects/cgp-examples/builder/issues.md) — missing features
  and housekeeping.
- [projects/cgp-examples/web-app/README.md](projects/cgp-examples/web-app/README.md) — the social-media
  wiring study: one backend wired four ways, the four stages at a glance, its idioms, its gaps, where
  the v0.8.0 post's code now lives, and the section catalog.
- [projects/cgp-examples/web-app/coarse-grained.md](projects/cgp-examples/web-app/coarse-grained.md) —
  the first stage: one manager trait per domain, and the filter dependency the whole manager carries.
- [projects/cgp-examples/web-app/fine-grained.md](projects/cgp-examples/web-app/fine-grained.md) — one
  component per operation, the two filter wrappers, and the three bundles wired by array keys.
- [projects/cgp-examples/web-app/namespaces.md](projects/cgp-examples/web-app/namespaces.md) — the
  prefix tree, the path-keyed bundles that must join the namespace, and `ProductionApp` and `TestApp`.
- [projects/cgp-examples/web-app/default-impls.md](projects/cgp-examples/web-app/default-impls.md) —
  the custom `DefaultAppComponents` namespace, its seven defaults, the one path the context wires, and
  the `[CGP-E011]` an override meets.
- [projects/cgp-examples/web-app/testing.md](projects/cgp-examples/web-app/testing.md) — the five
  checked contexts, a probe of a missing extras entry, what probes ran, and what nothing tests.
- [projects/cgp-examples/web-app/issues.md](projects/cgp-examples/web-app/issues.md) — missing
  features and housekeeping.
- [projects/cgp-examples/greet/README.md](projects/cgp-examples/greet/README.md) — the greeting
  program: its three binaries (a `#[cgp_fn]` function, a component with two providers, and a provider
  over an abstract name type), the value context they wire, and the section catalog.
- [projects/cgp-examples/greet/expansion.md](projects/cgp-examples/greet/expansion.md) — the
  hand-written `greet_expanded.rs` against the macro's output, and the self-providing context that
  compiles only under the macro.
- [projects/cgp-examples/greet/testing.md](projects/cgp-examples/greet/testing.md) — what running the
  three binaries shows, the expansion probe, and what nothing tests.
- [projects/cgp-examples/greet/issues.md](projects/cgp-examples/greet/issues.md) — the missing check
  blocks and housekeeping.
- [projects/error/README.md](projects/error/README.md) — the error backends `cgp-error-anyhow`,
  `cgp-error-eyre`, and `cgp-error-std`: why they are a project rather than part of `cgp/`, the table
  of their providers, the revision documented, building and testing, the confirmed gaps, and the
  catalog.
- [projects/error/architecture.md](projects/error/architecture.md) — the four roles every backend
  fills, the aggregate provider, how the providers are written, the raise role's kind dispatch, what
  a backend adds over the generic providers, the `Send + Sync + 'static` bounds, the
  `@cgp.core.error` paths, and the feature and `no_std` facts.
- [projects/error/guides/README.md](projects/error/guides/README.md) — the guide catalog.
- [projects/error/guides/choosing-a-backend.md](projects/error/guides/choosing-a-backend.md) — which
  backend, when none is needed, routing each source and detail type including formatted messages and
  the context's own error, the wiring forms, and testing a downstream project through
  `[patch.crates-io]`.
- [projects/error/guides/debugging.md](projects/error/guides/debugging.md) — a plain message routed to
  the raise provider, a raiser without its error type, two backends on one context, a `String` routed back
  to itself (`E0275`), a borrowed detail (`E0477`), and an eyre handler installed too late, each with
  its `cargo cgp check` output.
- [projects/error/cgp-error-anyhow/README.md](projects/error/cgp-error-anyhow/README.md) —
  `anyhow::Error` as the context's error: the providers, a verified wiring, and the projects that use
  it.
- [projects/error/cgp-error-anyhow/reference.md](projects/error/cgp-error-anyhow/reference.md) —
  `UseAnyhowError`, `RaiseAnyhowError`, `DebugAnyhowError`, and `DisplayAnyhowError`, with what each
  prints and whether the source survives, and the per-kind traits `IntoAnyhowError` and
  `IntoAnyhowContext`.
- [projects/error/cgp-error-anyhow/testing.md](projects/error/cgp-error-anyhow/testing.md) — the
  test files that cover it, the downstream builds, and what nothing tests.
- [projects/error/cgp-error-anyhow/issues.md](projects/error/cgp-error-anyhow/issues.md) — no open
  items of its own.
- [projects/error/cgp-error-eyre/README.md](projects/error/cgp-error-eyre/README.md) — `eyre::Report`
  as the context's error: the providers, the report handler that `auto-install` supplies, and its lack
  of users.
- [projects/error/cgp-error-eyre/reference.md](projects/error/cgp-error-eyre/reference.md) —
  `UseEyreError`, `RaiseEyreError`, `DebugEyreError`, and `DisplayEyreError`, with the default
  handler's output, and the per-kind traits `IntoEyreReport` and `IntoEyreContext`.
- [projects/error/cgp-error-eyre/testing.md](projects/error/cgp-error-eyre/testing.md) — the test
  files, the handler and caller-location checks they perform, and what nothing tests.
- [projects/error/cgp-error-eyre/issues.md](projects/error/cgp-error-eyre/issues.md) — no open
  items of its own.
- [projects/error/cgp-error-std/README.md](projects/error/cgp-error-std/README.md) — a boxed standard
  error as the context's error: the providers and types, and how its errors print a chain.
- [projects/error/cgp-error-std/reference.md](projects/error/cgp-error-std/reference.md) —
  `UseBoxedStdError`, `RaiseBoxedStdError`, `DebugBoxedStdError`, `DisplayBoxedStdError`, the
  per-kind traits `IntoBoxedError` and `IntoBoxedContext`, and the `Error`, `StringError`, and
  `WrapError` types.
- [projects/error/cgp-error-std/testing.md](projects/error/cgp-error-std/testing.md) — the test
  files, including the chain walk, and what nothing tests.
- [projects/error/cgp-error-std/issues.md](projects/error/cgp-error-std/issues.md) — no open items of
  its own.
- [projects/log/README.md](projects/log/README.md) — the logging backends `cgp-log-tracing`,
  `cgp-log-log`, and `cgp-log-slog` in the `cgp-crates` repository: the table of their providers,
  filters, and handles, the revision documented, building and testing, the confirmed gaps, and the
  catalog.
- [projects/log/architecture.md](projects/log/architecture.md) — the filter and logger roles, the
  aggregate providers, the trusted logger and `RECHECK`, the level traits, the common fields, how
  each library's handle is reached, how each value kind is recorded, and the features.
- [projects/log/guides/README.md](projects/log/guides/README.md) — the guide catalog.
- [projects/log/guides/choosing-a-backend.md](projects/log/guides/choosing-a-backend.md) — which
  backend, the wiring forms, removing a level at compile time, when `RECHECK` is needed, and building
  against a local `cgp`.
- [projects/log/cgp-log-tracing/README.md](projects/log/cgp-log-tracing/README.md) — `tracing` with a
  registered callsite per log site: what the crate provides and its wiring.
- [projects/log/cgp-log-tracing/reference.md](projects/log/cgp-log-tracing/reference.md) —
  `LogToTracing`, `LogToTracingComponents`, `AsTracingLevel`, `enabled_metadata` and `record`, the
  callsite map and types, `CommonKeys`, and `CachedInterest` with `wants_call`.
- [projects/log/cgp-log-tracing/testing.md](projects/log/cgp-log-tracing/testing.md) — the unit,
  integration, interest-cache, and end-to-end tests, and what nothing tests.
- [projects/log/cgp-log-tracing/issues.md](projects/log/cgp-log-tracing/issues.md) — the `message`
  field name, leaked callsites, the map's cost, and the undocumented `value_set_all`.
- [projects/log/cgp-log-log/README.md](projects/log/cgp-log-log/README.md) — `log`'s global logger,
  with records whose key-values carry the fields: what the crate provides and its wiring.
- [projects/log/cgp-log-log/reference.md](projects/log/cgp-log-log/reference.md) — `LogToLog`,
  `LogToLogComponents`, `AsLogLevel`, `enabled`, and `record`.
- [projects/log/cgp-log-log/testing.md](projects/log/cgp-log-log/testing.md) — the capturing-logger,
  maximum-level, and `env_logger` tests, and what nothing tests.
- [projects/log/cgp-log-log/issues.md](projects/log/cgp-log-log/issues.md) — no open items of its own.
- [projects/log/cgp-log-slog/README.md](projects/log/cgp-log-slog/README.md) — a `slog::Logger` the
  context holds: what the crate provides, the compile-time filter, and its wiring.
- [projects/log/cgp-log-slog/reference.md](projects/log/cgp-log-slog/reference.md) — `LogToSlog`,
  `LogToSlogComponents`, `AsSlogLevel`, `HasSlogLogger`, `HasGlobalSlogLogger`, `enabled`, and
  `record`.
- [projects/log/cgp-log-slog/testing.md](projects/log/cgp-log-slog/testing.md) — the capturing-drain
  tests in a debug and a release build, the `slog-term` tests, and what nothing tests.
- [projects/log/cgp-log-slog/issues.md](projects/log/cgp-log-slog/issues.md) — fields that run for a
  call a drain drops.
