# CGP examples

Each worked example develops one realistic use case with CGP, from its simplest form to the wired
program. Use this page to choose one: an example shows constructs at work together, and the
[reference](../cgp/reference/README.md) explains each construct. The rules for writing an example
are in [writing-guide.md](writing-guide.md).

## The catalog

Each program lives in a sibling project, and its document here says what the program shows. The
second label of a shape says what the components target:

| Example | Use case | Shape | Program |
| --- | --- | --- | --- |
| [Area calculation](area-calculation.md) | the areas of several shapes, from one function to composed providers | value context; self-targeted | `area` in `cgp-examples` |
| [Configured notifier](configured-notifier.md) | a service whose configuration chooses email or Slack | environmental; self-targeted | `notifier` in `cgp-examples` |
| [Payment import](payment-import.md) | a nightly job whose errors and log name the batch, and a test that reads the log | environmental; self-targeted | `payment-import` in `cgp-examples` |
| [Extensible shapes](extensible-shapes.md) | operations on an enum of shapes, without a `match` | environmental, parameter-targeted for the area; value context, self-targeted for the perimeter | `shapes` in `cgp-examples` |
| [Profile picture lookup](profile-picture.md) | a database query and a download, over several engines and storage services | environmental; self-targeted | `cgp-example-profile-picture` |
| [Social media app](social-media-app.md) | a table of wiring that grows, and is then grouped | environmental; self-targeted | `web-app` in `cgp-examples` |
| [Money-transfer API](money-transfer-api.md) | a web service with shared concerns and a replaceable backend | environmental; mostly self-targeted | `transfer` in `cgp-examples` |
| [Application builder](application-builder.md) | an application assembled from independent parts | environmental; self-targeted | `builder` in `cgp-examples` |
| [Expression interpreter](expression-interpreter.md) | a language that stays open to new operators and operations | environmental; parameter-targeted | `expression` in `cgp-examples` |
| [Modular serialization](modular-serialization.md) | two encodings of the same data, and state for a deserializer | environmental; parameter-targeted | the examples of `cgp-serde` |
| [Shell-scripting DSL](shell-scripting-dsl.md) | scripts that are types, in a language that others can extend | environmental; parameter-targeted | the examples of Hypershell |

## Shapes

The code does not show which shape it wires. The wired type of a **value context** is the data that
the operation acts on, as in `Rectangle: CanCalculateArea`. An **environmental context** stands for
an application, and carries its choices. The
[modularity hierarchy](../cgp/concepts/modularity-hierarchy.md) defines both, with the two kinds of
target.

Almost all examples wire an environmental context, as most CGP code does. The website's tutorial
series on areas is built from [area calculation](area-calculation.md), which wires a value context.
Say so when a document draws on both kinds, because no signature marks the change.

## Which example shows a construct

The table leaves out what nearly every example has, such as `#[cgp_component]`, `#[cgp_impl]`, and
`delegate_components!`. [The project's map](../projects/cgp-examples/constructs.md) names the files
in `cgp-examples`:

| Construct | Examples |
| --- | --- |
| [`#[cgp_fn]`](../cgp/reference/macros/cgp_fn.md) | [area](area-calculation.md), [payment import](payment-import.md), [profile picture](profile-picture.md) |
| [`#[cgp_module]`](../cgp/reference/macros/cgp_module.md) and an [open import](../cgp/reference/attributes/use_type_open.md) of its type | [payment import](payment-import.md) |
| [`#[impl_generics]`](../cgp/reference/attributes/impl_generics.md) | [profile picture](profile-picture.md) |
| [`#[use_provider]`](../cgp/reference/attributes/use_provider.md) and [higher-order providers](../cgp/concepts/higher-order-providers.md) | [area](area-calculation.md), [social media](social-media-app.md), [money transfer](money-transfer-api.md); without the attribute, [payment import](payment-import.md) |
| [abstract types](../cgp/concepts/abstract-types.md) of the program itself | [money transfer](money-transfer-api.md), [interpreter](expression-interpreter.md), [payment import](payment-import.md) |
| [errors](../cgp/concepts/modular-error-handling.md) through [`CanRaiseError`](../cgp/reference/components/can_raise_error.md) | [builder](application-builder.md), [shell scripts](shell-scripting-dsl.md) |
| [`#[handle_error]`](../cgp/reference/attributes/handle_error.md) | [notifier](configured-notifier.md); with an error that takes details from the context, [payment import](payment-import.md) |
| [`#[handle_log]`](../cgp/reference/attributes/handle_log.md), [common log fields](../cgp/reference/components/has_common_log_fields.md), and a logger of its own | [payment import](payment-import.md) |
| an error component of its own | [money transfer](money-transfer-api.md) |
| [`#[async_trait]`](../cgp/reference/macros/async_trait.md) and [`Send` bounds](../cgp/concepts/send-bounds.md) | [money transfer](money-transfer-api.md), [profile picture](profile-picture.md) |
| [`CloneField`](../cgp/reference/traits/value_getter.md) in an implicit argument | [payment import](payment-import.md) |
| [`#[derive_dyn]`](../cgp/reference/attributes/derive_dyn.md) and [`UseDyn`](../cgp/reference/providers/use_dyn.md) | [notifier](configured-notifier.md) |
| [`#[check_providers]`](../cgp/reference/macros/check_components.md) | [notifier](configured-notifier.md) |
| [`#[cgp_auto_dispatch]`](../cgp/reference/macros/cgp_auto_dispatch.md) | [shapes](extensible-shapes.md) |
| [`#[derive_dispatch]`](../cgp/reference/attributes/derive_dispatch.md) and [`UseDispatch`](../cgp/reference/providers/use_dispatch.md) | [shapes](extensible-shapes.md) |
| [matchers](../cgp/reference/providers/dispatch_combinators.md) and an enum that contains itself | [interpreter](expression-interpreter.md) |
| [casts](../cgp/reference/traits/cast.md) between enums | [shapes](extensible-shapes.md), [interpreter](expression-interpreter.md) |
| [`BuildAndMergeOutputs`](../cgp/reference/providers/dispatch_combinators.md) | [builder](application-builder.md) |
| [`Handler`](../cgp/reference/components/handler.md) and [`Computer`](../cgp/reference/components/computer.md) | [builder](application-builder.md), [interpreter](expression-interpreter.md), [shell scripts](shell-scripting-dsl.md) |
| [`PipeHandlers`](../cgp/reference/providers/handler_combinators.md) | [shell scripts](shell-scripting-dsl.md) |
| the [`open` statement](../cgp/reference/macros/delegate_components.md) | [builder](application-builder.md), [shapes](extensible-shapes.md), [interpreter](expression-interpreter.md), [serialization](modular-serialization.md), [shell scripts](shell-scripting-dsl.md) |
| [aggregate providers](../cgp/concepts/aggregate-providers.md) | [social media](social-media-app.md), [shell scripts](shell-scripting-dsl.md) |
| [`#[prefix]`](../cgp/reference/attributes/prefix.md) and [namespaces](../cgp/concepts/namespaces.md) | [social media](social-media-app.md), [money transfer](money-transfer-api.md), [shell scripts](shell-scripting-dsl.md); `DefaultNamespace` alone, [notifier](configured-notifier.md) and [payment import](payment-import.md) |
| [`#[default_impl]`](../cgp/reference/attributes/default_impl.md) | [money transfer](money-transfer-api.md), [social media](social-media-app.md) |
| [`#[cgp_getter]`](../cgp/reference/macros/cgp_getter.md) with [`UseField`](../cgp/reference/providers/use_field.md) | [serialization](modular-serialization.md) |
