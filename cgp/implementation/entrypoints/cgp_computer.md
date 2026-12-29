# `#[cgp_computer]` and `#[cgp_producer]`: implementation

Both macros turn a function into a handler provider: an impl of one member that calls the
function, and a table that gives the other members to a promotion bundle. The references of
[`#[cgp_computer]`](../../reference/macros/cgp_computer.md) and
[`#[cgp_producer]`](../../reference/macros/cgp_producer.md) have the syntax, the refused
signatures with their messages, and the expansion. The code is in `cgp-macro-extra-core`.

**The macros write no call of another macro.** They build the nodes of
[`#[cgp_provider]`](cgp_provider.md) and [`delegate_components!`](delegate_components.md) in one
`EvaluatedHandlerFn`, and `lower_handler_fn` lowers both.
[The framework](../framework.md#building-on-another-macro) has the reasons.

## The choice of base and bundle

The macros read two facts from the signature: whether the function is `async`, and whether it
returns a `Result<T, E>`. These select the member that the impl is for, and the bundle:

| Function | Base | Bundle | Members in the table |
| --- | --- | --- | --- |
| `#[cgp_computer]` | `Computer` | `PromoteComputer` | the other seven with an input |
| the same, with a `Result` | `Computer` | `PromoteTryComputer` | the same |
| `#[cgp_computer]` on an `async fn` | `AsyncComputer` | `PromoteAsyncComputer` | the other three async ones |
| the same, with a `Result` | `AsyncComputer` | `PromoteHandler` | the same |
| `#[cgp_producer]` | `Producer` | `PromoteProducer` | all eight with an input |
| the same, with a `Result` | `Producer` | `PromoteTryProducer` | the same |

**A `Result` changes the bundle alone.** The impl has the return type as its `Output` in each
case.

**A new member of the handler family needs an entry in each list.** The macros write out five of
them, four for the computer and one for the producer, and the
[bundles](../../reference/providers/handler_combinators.md#promotion-bundles) have the same
members again. Nothing reports one that is missing until a context wires it.

## Reading a `Result`

`MaybeResultType` parses the return type once more from its tokens. When the first token is the
name `Result`, it wants `<T, E>` behind it, and any other form is an error at that name. Every
other type is a plain value, whatever it is an alias of. A `$t:ty` fragment of a `macro_rules!`
macro is read like the type written out. The macro sees a name and not its meaning, which has two
effects:

- **An error can hide.** A `Result` behind a path or in parentheses
  [is returned as a success](../../reference/macros/cgp_computer.md#known-limitations).
- **A type of the author's that is called `Result` can be taken for a failure.** An alias
  `Result<T, E>` for a tuple compiles, and its fallible members then fail with an `E0271`.

## A parameter that only the output names

The parameters of the function move onto the impl, whose trait has only the types of the inputs as
arguments. A parameter that no input determines would fail there with an `E0207`, in code that the
author did not write. `reject_output_only_params` therefore refuses it with a message of its own.

**The check refuses only what is certain.** It leaves these cases to the compiler:

- **A bound of another parameter names it,** or a `where` predicate on another type does. The
  bound may determine it, as `I: IntoIterator<Item = T>` does, or not, as `I: Into<T>`.
- **An input names it in a projection alone,** as `Vec<T::Item>`, which does not determine `T`.
- **A macro in the type of an input has its name.** `syn` sees only tokens there, as in
  `Product![T, T]`.
- **A lifetime,** which the check does not look at.

Where the compiler then finds nothing that determines the parameter, it reports the `E0207` on the
declaration of the parameter. The fixture `computer_output_only_type_parameter` of `cargo-cgp` has
the refusal.

A producer refuses every parameter of its function, since it has no input that could determine
one.

## The input

**The types of the inputs stand in parentheses, without a comma behind the last.** So two inputs
make a tuple, one input is its own type and no tuple, and none is `()`. A comma there would turn
`u64` into `(u64,)` and change what a context passes.

Each input gets a name by its place, `arg_0` and so on, since the function takes its own patterns
apart.

## Spans

- **The impl** has its first and last token on the name of the function, through
  `override_item_span`. The name of the provider stands there too, unless the attribute gives one.
  A second impl for the same provider (`E0119`) is therefore reported at the function.
- **The table** stands at the attribute, and so do an unsized input (`E0277`) and a private type
  in the output (`E0446`).
- **Each `arg_i`** has the span of the whole parameter.

## What no snapshot shows

The expansion of a function with a raw name is run by `raw_function_names.rs`, and no snapshot has
it. The same holds for a producer without a return type.

## Known issues

- **An editor leads from the type of a parameter to two places.** Severity: low. Confidence:
  confirmed. In `fn double(point: Point)`, go-to-definition on `Point` offers the type and the
  start of the parameter, because `arg_0` stands on both words. No compiler shows it. A fix would
  give `arg_i` a place without a name of the author's, as
  [the rules on spans](../spans.md#which-tokens-may-move) ask.
