# CGP construct reference

This directory has one document for each CGP construct: its purpose, syntax, expansion, behavior,
and limits. Find the construct by its job in [the list below](#constructs), and open its document
before you write, change, or debug code that uses it. The groups start with what almost every
program needs. The rules for writing these documents are in
[the writing guide](../writing-guide.md#reference-documents).

[Crates and features](crates-and-features.md) says which Rust version CGP needs, which module
exports a name, and what works without `std`.

## Components and traits

A built-in trait has its document in [components/](components/) when it is a CGP component. Such a
trait is defined with `#[cgp_component]`, `#[cgp_type]`, or `#[cgp_getter]`, so it has a provider
trait and a `…Component` key that a context wires. Every other trait is in [traits/](traits/). The
remaining directories hold one kind of construct each, as their names say.

## Constructs

Each construct stands in one group, with the reason to open its document.

### Defining components and providers

- [`#[cgp_component]`](macros/cgp_component.md): turn a trait into a component, with a consumer
  trait, a provider trait, and a key for wiring.
- [`#[cgp_impl]`](macros/cgp_impl.md): write a provider in the shape of the consumer trait. This is
  the form to write.
- [`#[cgp_provider]` and `#[cgp_new_provider]`](macros/cgp_provider.md): implement the provider
  trait directly, mostly read in older code and expansions. The second one also declares the
  provider struct.
- [`#[async_trait]`](macros/async_trait.md): declare an `async fn` in a trait without the warning of
  the lint `async_fn_in_trait`.

### Traits with one implementation

- [`#[cgp_fn]`](macros/cgp_fn.md): write a function that becomes a trait with one blanket
  implementation, without wiring.
- [`#[cgp_module]`](macros/cgp_module.md): turn an inline module into one such trait, with its types
  as associated types.
- [`#[generics]`](attributes/generics.md): give a module's traits lifetime, type, and const
  parameters.
- [`#[bounds]`](attributes/bounds.md): declare the bounds of a module type's associated type.
- [`#[blanket_trait]`](macros/blanket_trait.md): generate the blanket implementation of a trait with
  default methods.

### Declaring dependencies

- [`#[uses]`](attributes/uses.md): require a trait of the context, as an import.
- [`#[use_provider]`](attributes/use_provider.md): require a provider trait of an inner provider,
  without its context argument.
- [`#[extend]`](attributes/extend.md): add a supertrait to a generated trait, as a public import.
- [`#[extend_where]`](attributes/extend_where.md): add a `where` clause to the trait of a
  `#[cgp_fn]`, and not only to its impl.
- [`#[impl_generics]`](attributes/impl_generics.md): declare a generic parameter on the impl of a
  `#[cgp_fn]` alone, for a type that a field decides.

### Reading fields

- [`#[implicit]`](attributes/implicit.md): take an argument from a field of the context, or of an
  earlier argument. This is the default way to read a field.
- [`HasField` and `#[derive(HasField)]`](traits/has_field.md): give a struct the field access that
  every read rests on, read a field by its tag, or write a getter of your own (`HasFieldMut`,
  `FieldGetter`, `MutFieldGetter`, `FieldMapper`).
- [`ValueGetter`, `CopyField`, `CloneField`](traits/value_getter.md): read a field by value, with a
  copy or a clone.
- [`OptionAsRef`](attributes/implicit.md#access-forms): borrow the text inside an `Option`, the
  bound of an `Option<&str>` argument.
- [`#[cgp_auto_getter]`](macros/cgp_auto_getter.md): define a getter trait by its method's name, for
  a read that `#[implicit]` cannot express.
- [`#[cgp_getter]`](macros/cgp_getter.md): define a getter whose field each context chooses by its
  wiring.
- [`UseField`](providers/use_field.md): wire a getter to the field with a given name.
- [`UseFieldRef`](providers/use_field_ref.md): the same through `AsRef` or `AsMut`.
- [`UseFields`](providers/use_fields.md): wire a getter to the field with its method's name.
- [`ChainGetters`](providers/chain_getters.md): reach a field of a nested context.
- [`MRef`](types/mref.md): return a value from a getter that may lend it or own it.

### Abstract types

- [`#[cgp_type]`](macros/cgp_type.md): define a type that each context chooses.
- [`#[use_type]`](attributes/use_type.md): import an abstract type under its bare name, or fix it to
  a concrete type.
- [Open imports](attributes/use_type_open.md): build and read a type of a `#[cgp_module]` outside
  it.
- [The `type` statement](macros/delegate_components.md#binding-an-abstract-type-with-type): bind
  an abstract type to a concrete one in a wiring table.
- [`UseType`](providers/use_type.md): the provider behind it.
- [`IsTypeComponent`](traits/is_type_component.md): the marker of an abstract type's key, which
  the statement asks for.
- [`UseDelegatedType`](providers/use_delegated_type.md): look an abstract type up in a table.
- [`WithProvider`](providers/with_provider.md): let a general type or field provider serve a named
  component, with the aliases `WithType`, `WithField`, `WithContext`, and `WithDelegatedType`.
- [`HasType` / `TypeProvider`](components/has_type.md): the general component of an abstract type,
  found by a tag.

### Wiring

- [`delegate_components!`](macros/delegate_components.md): choose a context's providers. Its
  document has the whole grammar of a table, which the other wiring macros share.
- [`DelegateComponent`](traits/delegate_component.md): the trait behind a table, from a key to a
  provider.
- [`UseContext`](providers/use_context.md): use what the context does for the trait already, mostly
  as the default of an inner provider.
- [`UseDefault`](providers/use_default.md): use the default method bodies of a component.
- [`UseDelegate`](providers/use_delegate.md): dispatch on a generic parameter by an inner table, a
  legacy form that the `open` statement of `delegate_components!` replaces.
- [`#[derive_delegate]`](attributes/derive_delegate.md): the legacy attribute that generates it.

### Choosing a provider by a value

- [`#[derive_dyn]`](attributes/derive_dyn.md): let a context choose a component's provider at
  runtime.
- [`UseDyn`](providers/use_dyn.md): wire such a component to the value in a field.
- [`AsDyn`](providers/as_dyn.md): turn a provider into a value for that field.
- [`#[derive_dispatch]`](attributes/derive_dispatch.md): let a component dispatch on the variant of
  an enum, by the value that `#[dispatch]` marks.
- [`UseDispatch`](providers/use_dispatch.md): wire the enum to the providers of its payloads.
- [`#[cgp_auto_dispatch]`](macros/cgp_auto_dispatch.md): implement a plain trait for each enum whose
  payloads implement it.

### Checking

- [`check_components!`](macros/check_components.md): assert that a context can use its components,
  or that a single provider can serve one.
- [`delegate_and_check_components!`](macros/delegate_and_check_components.md): wire and check a
  context in one step.
- [`CanUseComponent`](traits/can_use_component.md): the bound that a check asserts of a context.
- [`IsProviderFor`](traits/is_provider_for.md): the supertrait that makes the compiler name a
  missing dependency.

### Namespaces

- [`cgp_namespace!`](macros/cgp_namespace.md): define a table that contexts join and other
  namespaces inherit.
- [`#[prefix]`](attributes/prefix.md): register a component under a path of a namespace.
- [`#[default_impl]`](attributes/default_impl.md): register a provider as a namespace's default for
  a type.
- [`DefaultNamespace`](traits/default_namespace.md): the built-in namespace, with the `DefaultImpls`
  traits for defaults by type.
- [`RedirectLookup`](providers/redirect_lookup.md): the provider that sends a lookup along a path,
  as a namespace and `open` do.
- [`Path!`](macros/path.md): write such a path as a type.
- [`PathCons`](types/path_cons.md): the list behind a path, as errors print it, and `ConcatPath`,
  which joins two paths.

### Errors

- [`#[handle_error]`](attributes/handle_error.md): raise and wrap errors in a function or a
  provider, by magic methods such as `raise_error!` and `.wrap_error()`.
- [`HasErrorType`](components/has_error_type.md): the abstract error type of a context.
- [`CanRaiseError` / `CanWrapError`](components/can_raise_error.md): the components that make an
  error and add detail to it, without and with the context.
- [Error providers](providers/error_providers.md): the raisers and wrappers for any error type, such
  as `RaiseFrom` and `DebugError`. The [error backends](../../projects/error/README.md) serve one
  error library each.
- [`FormattedArguments`](types/formatted_arguments.md): the formatted message that a context raises.
- [`ErrorImplKind`](traits/impl_kind.md): let one provider serve standard errors and messages, with
  its sibling `DisplayImplKind`.

### Logging

- [`#[handle_log]`](attributes/handle_log.md): log from a function or a provider, by magic macros
  such as `log_info!`.
- [`CanLog` / `CanLogWithContext` / `CanFilterLog`](components/can_log.md): the components that
  record a call and that say whether it is wanted, with their import paths.
- [`HasCommonLogFields`](components/has_common_log_fields.md): add a context's own fields to every
  call with a receiver.
- [Log providers](providers/log_providers.md): the providers that need no logging library, such as
  `IgnoreLog`. The [log backends](../../projects/log/README.md) serve one library each.
- [Log levels](types/log_levels.md): the types `LevelTrace` to `LevelError`, and `AnyLogLevel` for a
  level chosen at runtime.
- [`LogEvent`](types/log_event.md): what a log call passes on, with its `LogSite` and `LogFields`.
- [`LogValue`](traits/log_value.md): the trait of a field's value, with the wrappers for `Display`
  and `Debug`.

### Handlers

- [`#[cgp_computer]`](macros/cgp_computer.md): turn a function into a handler provider, with a
  table of the members that it answers.
- [`#[cgp_producer]`](macros/cgp_producer.md): the same for a function without an input, whose
  provider answers every member.
- [`Computer` / `CanCompute`](components/computer.md): a computation that is synchronous and cannot
  fail, with its borrowed and async forms.
- [`TryComputer` / `CanTryCompute`](components/try_computer.md): a computation that can fail.
- [`Handler` / `CanHandle`](components/handler.md): a computation that is async and can fail, such
  as I/O.
- [`Producer` / `CanProduce`](components/producer.md): a computation without an input.
- [`CanRun` / `CanSendRun`](components/runner.md): run a task.
- [`HasRuntime` / `HasRuntimeType`](components/has_runtime.md): the abstract runtime of a context.
- [Handler combinators](providers/handler_combinators.md): chain handlers and lift one into another
  form, with `PipeHandlers`, `ComposeHandlers`, `ReturnInput`, and the `Promote*` providers.
- [Dispatch combinators](providers/dispatch_combinators.md): match variants and assemble records by
  handlers, where `UseDispatch` and `#[cgp_builder]` do not serve.
- [Monad providers](providers/monad_providers.md): chain handlers that branch on each step's output,
  with `PipeMonadic`, and define a monad of your own.

### Extensible data

- [`#[derive(CgpData)]`](derives/derive_cgp_data.md): derive the shape, the
  builder, and the extractor or construction that fit a struct or an enum.
- [`#[derive(CgpRecord)]`](derives/derive_cgp_record.md): the same for a struct alone.
- [`#[derive(CgpVariant)]`](derives/derive_cgp_variant.md): the same for an enum alone.
- [`#[builder]`](attributes/builder.md): make a function a step that adds a field to a partial
  record. Its document also has [the markers](attributes/builder.md#expansion) of a step, such as
  `IsFieldBuilderStep`.
- [`#[cgp_builder]`](macros/cgp_builder.md): chain steps into one builder.
- [`#[use_builder]`](attributes/use_builder.md): name the steps of such a chain.
- [`#[finalize]`](attributes/finalize.md): finish the build inside the function.
- [`HasFields`](traits/has_fields.md): describe a whole type as one shape, with
  `#[derive(HasFields)]` and the conversions `ToFields`, `FromFields`, and `ToFieldsRef`.
- [`Struct!`](macros/struct.md): write the shape of a struct as its body.
- [`Enum!`](macros/enum.md): write the shape of an enum as its body.
- [`#[derive(BuildField)]`](derives/derive_build_field.md): derive the builder of a struct.
- [`HasBuilder`](traits/has_builder.md): the traits that fill a partial record and finish it.
- [Optional fields](traits/optional_fields.md): build a record with optional and defaulted fields.
- [`#[derive(ExtractField)]`](derives/derive_extract_field.md): derive the extractor of an enum.
- [`ExtractField`](traits/extract_field.md): the traits that take one variant after another out.
- [`#[derive(FromVariant)]`](derives/derive_from_variant.md): derive the construction from a
  variant.
- [`FromVariant`](traits/from_variant.md): the trait behind it.
- [`CanUpcast` / `CanDowncast` / `CanBuildFrom`](traits/cast.md): convert between enums or records
  that share variants or fields.
- [`MapType`](traits/map_type.md): the markers of a field's state, such as `IsPresent` and
  `IsNothing`, and `TransformMapFields`, which changes them for a whole record.
- [`MapFields`](traits/map_fields.md): rewrite every entry of a list of types.

### Type-level names and lists

These appear mostly in expansions and errors, behind the macros that write them:

- [`Symbol!`](macros/symbol.md): a string as a type, such as a field's name, with `Symbol` and
  `Chars` behind it, and `StaticString`, `StaticFormat`, and `Display` for its text.
- [`Index`](types/index.md): a number as a type, such as the position of a tuple field.
- [`Field`](types/field.md): a value with its name as a type.
- [`Product!`](macros/product.md): a list of types, with `product!` for its value, and the types
  `Cons` and `Nil` behind both.
- [`Sum!`](macros/sum.md): a choice between types, with the types `Either` and `Void` behind it.
- [`Life`](types/life.md): a lifetime as a type.
