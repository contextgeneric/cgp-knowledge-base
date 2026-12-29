# Typed resolution: the call-site anchor

Five anchors recover a failure's obligation from the failing call's own HIR, reading each
expression's type through [the expression typer](expression-typer.md). The call-site anchor reads a
call through a consumer or blanket trait on a context. Four siblings read
[a method that the compiler does not find](#methods-that-the-compiler-does-not-find),
[a call to an extensible-data operation](#calls-to-extensible-data-operations),
[a provider's own method](#calls-to-a-providers-own-method), and
[a bound of a called generic function](#bounds-of-a-called-generic-function) or tuple struct.

The call-site anchor is tried fifth, after the check, impl, and wrapper anchors, which recover a
more exact obligation from the spans. It runs before the
[use-site anchors](anchors.md#the-use-site-anchors), which take the context from the spans and
guess the obligation. Its siblings are tried eighth to eleventh, after the use-site anchors.

## The failure shape

The call-site anchor exists for a wiring that answers a whole family of component parameters with
one generic entry, so the method is found and only the provider's deeper dependencies fail. The
[handler family](../../../cgp/concepts/handlers.md) is the usual case, but any consumer wired this
way gives the same shape. A pipeline runs through two core providers
([handler combinators](../../../cgp/reference/providers/handler_combinators.md)), and the tree names
them: `PipeHandlers<Product![A, B]>` folds to `ComposeHandlers<A, B>`, which feeds `A`'s output to
`B` as its input.

The `tests/ui/hidden/unsatisfied-dependency/cascade_after_use_site.rs` fixture wires every
`Prog<Steps>` to a pipeline of its steps, and the first step reads a `name` field `App` lacks:

```rust
pub struct Prog<Steps>(pub PhantomData<Steps>);

cgp_namespace! {
    new MyNamespace: DefaultNamespace {
        @cgp.core.error.ErrorTypeProviderComponent:
            UseType<String>,

        // One generic entry serves every program, so the wiring matches unconditionally.
        @cgp.extra.handler.HandlerComponent.<Steps> Prog<Steps>:
            PipeHandlers<Steps>,
    }
}

async fn run_app(app: &App) -> Result<(), String> {
    app.handle(PhantomData::<Prog<Product![HandleName, HandleShout]>>, Vec::new())
        .await?;
    Ok(())
}
```

Because the entry matches any program, rustc's method probe succeeds, and only `HandleName`'s
`Self: HasName` bound fails. So the failure is an `E0277` on the call, which no span-matching anchor
can read. No check entry matches the caret, the call sits in no impl, the `E0277` puts no span on
`App`'s definition, and `CanHandle` is foreign and generic. The anchor turns it into one block led
by the cause:

```text
error[E0277]: [CGP-E001] missing field `name` on `App`
  --> src/main.rs:97:16
   |
97 |     app.handle(PhantomData::<Prog<Product![HandleName, HandleShout]>>, Vec::new())
   |                ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
   |
   = note: root cause: [CGP-E110] missing field `name` on `App`
           this is required through the dependency chain:
             [CGP-E101] consumer trait impl `CanHandle<Prog<Product![HandleName, HandleShout]>, _>` for context `App`
             └─ [CGP-E103] redirect lookup to `@cgp.extra.handler.HandlerComponent` in `App`
               └─ [CGP-E102] provider trait impl `Handler<Prog<Product![HandleName, HandleShout]>, _>` with context `App` for provider `PipeHandlers<Product![HandleName, HandleShout]>`
                 └─ [CGP-E102] provider trait impl `Handler<Prog<Product![HandleName, HandleShout]>, _>` with context `App` for provider `ComposeHandlers<HandleName, HandleShout>`
                   └─ [CGP-E102] provider trait impl `Handler<Prog<Product![HandleName, HandleShout]>, _>` with context `App` for provider `HandleName`
                     └─ [CGP-E104] trait impl `HasName` for `App`
                       └─ [CGP-E110] missing field `name` on `App`
```

The re-report at `.await` resolves to the same cause and de-duplicates, and the emitter's gate drops
the `?` cascade, which the resolver never takes. A resolution from these anchors plans as a
[use-site failure](output.md#emitting-the-transformed-diagnostic) whatever its rustc code, apart
from an `E0271`. Its class is then the trait the call needs, never the plumbing rustc's headline
stopped on.

## The receiver and the candidate traits

**The receiver names the context,** since a consumer is implemented on it. The anchor takes the
typer's type with its references peeled, and only when it is an ADT that the typer reads whole.
These receivers decline here:

- **One only typeck could type,** such as a field access or a closure's call. The
  [use-site anchor](anchors.md#the-use-site-anchors) may still reach it, as its
  boundary in the [overview](overview.md#boundaries) states.
- **A context type still holding a type parameter,** such as `App<T>` inside `fn run<T>`, whose walk
  the empty parameter environment cannot judge. One instantiation, `App<u32>`, reads as usual.
- **A type that is no context.** A foreign type counts when it carries its own wiring
  (`tests/ui/hidden/unsatisfied-dependency/foreign_context_error_route.rs`).

**The candidate traits come from the method's name.** They are the CGP consumers that declare a
`self` method of that name, so that a consumer keeps `[CGP-E001]`, and then the [blanket
traits](recognizers.md#blanket-traits), headed `[CGP-E003]`
(`tests/ui/hidden/unsatisfied-dependency/cgp_fn_use_site.rs`). CGP's extensible-data traits are left
to the data-call anchor.

**`traits_meant` chooses among several candidates.** A common name, such as `handle` or `run`, can
belong to components that have nothing to do with the call, and one that the context does not wire
always fails with a cause. The function therefore takes these steps, for this anchor, the
dispatch-call anchor, and [the use-site anchors](anchors.md#the-use-site-anchors):

1. **Scope is a filter.** A trait that is not in scope at the call is left out, as the compiler
   leaves it out
   (`tests/ui/hidden/unsatisfied-dependency/method_call_beside_trait_not_in_scope.rs`). The compiler
   records the traits in scope for each call, also for one that a macro writes.
2. **The number of arguments is a preference.** The traits stay whose method takes as many as the
   call gives, or all when none does, since the number can be the mistake.
3. **The wiring is a preference.** Of these, the traits stay whose component the context wires, in
   its own table or through a namespace, or again all. A blanket trait has no component, and stays.

The anchor tries what is left, in the order above. When none of these gives a cause, it declines,
and a trait that was left out is not tried
(`tests/ui/hidden/unsatisfied-dependency/method_of_two_traits_in_scope.rs`). Where a context wires
both or neither of two traits alike, nothing at the call tells them apart, and the first in the
compiler's order is taken.

**A receiver typed by a type parameter fails for the bound its item lacks.** In
`fn run<Context>(context: &Context) { context.greet(); }`, the method exists only under
`Context: CanGreet`. The anchor then reports `[CGP-E129]` without a walk, with a `help` that names
the bound. It does so only when exactly one consumer in scope declares the method, that consumer
takes no parameters besides `Self`, and the item does not already bound the parameter by it
(`tests/ui/hidden/unsatisfied-dependency/generic_fn_missing_bound.rs`). The `help` is left out where
the signature cannot write the bound: for an `impl Trait` argument, which has no name
(`tests/ui/hidden/unsatisfied-dependency/generic_fn_impl_trait_argument.rs`), and where the trait's
own name is not in scope at the item
(`tests/ui/hidden/unsatisfied-dependency/generic_fn_renamed_consumer.rs`). A parameter of an impl,
as in a provider, keeps rustc's error, since an impl has no name for the `help`
(`tests/ui/lowering/undeclared-dependency/undeclared_consumer_on_other_parameter.rs`). The
parameter's type is built from the item's generics, since asking `type_of` for it reports a compiler
bug into the diagnostic context the emitter holds.

## Checks on a wrong guess

**Every seed is checked against the solver.** A candidate that holds is skipped, and one whose walk
reaches no reportable leaf without [a placeholder](expression-typer.md#unknown-parameters) declines.
That check does not make a guess right. A trait that the call does not mean can truly fail on the
context, and its cause would then stand in place of the real one. [The choice of the
trait](#the-receiver-and-the-candidate-traits) keeps those out.

The anchor also considers only the calls a diagnostic is about. A failing call's primary span sits
on the method name, on one whole argument, or on the whole call. A call therefore counts when a
primary span overlaps it without lying strictly inside its receiver or an argument. An error beside
the call or nested in an argument keeps its own diagnostic, rather than being re-anchored and
de-duplicated away (`tests/ui/hidden/unsatisfied-dependency/unrelated_error_before_call.rs`,
`tests/ui/hidden/unsatisfied-dependency/unrelated_error_in_call_argument.rs`).

## Methods that the compiler does not find

The dispatch-call anchor, tried eighth, reads the probe's "no method named `…`" `E0599`. It runs the
call-site anchor's recovery, on a context through two kinds of trait alone:

- **A [`#[cgp_auto_dispatch]`](../../../cgp/reference/macros/cgp_auto_dispatch.md) trait:** the
  macro's blanket impl bounds the enum directly, by `HasFields` and an extractor trait, so an enum
  without its data derive fails the probe before rustc lists a bound. The anchor
  [recognizes such a trait](recognizers.md#dispatch-walks) by its blanket impl, and the walk names
  the missing derive (`tests/ui/data/extensible-data/auto_dispatch_missing_derive.rs`).
- **A consumer or blanket trait in scope at the call:** the probe finds no method where the module
  imports the consumer trait and not the provider trait
  (`tests/ui/hidden/unsatisfied-dependency/consumer_call_provider_trait_not_in_scope.rs`), and where
  a `#[cgp_fn]` method is called on a tuple struct without the field
  (`tests/ui/checks/check-trait-failure/fields/tuple_struct_named_field.rs`). A method that two
  traits have stands for the one that is imported
  (`tests/ui/hidden/unsatisfied-dependency/method_call_with_one_of_two_traits_in_scope.rs`).

A receiver typed by a type parameter is read
[as the call-site anchor reads it](#the-receiver-and-the-candidate-traits), through a consumer trait
in scope.

**The probe writes this message in two forms.** Where rustc lists several traits that declare the
method, it puts a plain string over its translatable message, also over that of the method-bounds
shape. A component gives two such traits, its consumer trait and its provider trait, unless the
provider trait is imported and the call matches its function. `is_no_matching_item` therefore takes
the plain form too, beside the message's arguments, which a
[resolution-class `E0599`](../panic-hazards.md#re-entering-the-diagnostic-context-lock-was-already-held)
lacks.

The anchor declines in these cases:

- **A trait that is not in scope:** the call cannot mean it, and rustc's own error is right
  (`tests/ui/pass-through/consumer_not_in_scope.rs`). For a `#[cgp_auto_dispatch]` trait, the enum
  implements the trait, so the seed holds
  (`tests/ui/pass-through/auto_dispatch_trait_not_in_scope.rs`).
- **A receiver that the typer cannot read,** such as a field access. The use-site anchors, which
  take the context from the spans, do not read this message
  ([a limit](../../issues/hidden-root-cause.md#open-cases)).
- **A receiver that wires nothing and dereferences to a context:** the call means the context's
  trait, so blaming the receiver
  [would name a wrong cause](../../issues/hidden-root-cause.md#open-cases).

## Calls to extensible-data operations

The data-call anchor, tried ninth, reads a failing call to a builder, extractor, or cast operation.
Such a call is usually made on a **partial value** that another operation produced.
[The typer](expression-typer.md#calls-through-a-name) reads that value through the calls that built
it. A step whose output does not reduce to a concrete type leaves the value untyped, and the anchor
declines.

```rust
let _ = Person::builder()
    .build_field(PhantomData::<Symbol!("first_name")>, "Alice".to_owned())
    .build_field(PhantomData::<Symbol!("first_name")>, "Bob".to_owned());
```

The second call seeds `__PartialPerson<IsPresent, IsNothing>: BuildField<Symbol!("first_name")>`,
and the [leaf](../causes/data.md) reads the builder's markers:

```text
error[E0271]: [CGP-E050] field `first_name` of `Person` is already set
  --> src/main.rs:25:22
   |
25 |         .build_field(PhantomData::<Symbol!("first_name")>, "Bob".to_owned());
   |                      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
   |
   = note: root cause: [CGP-E118] field `first_name` of `Person` is already set
           this is required through the dependency chain:
             [CGP-E104] trait impl `BuildField<Symbol!("first_name")>` for the builder of `Person` with `first_name` set
             └─ [CGP-E118] field `first_name` of `Person` is already set
```

These rules keep it from claiming a call that is not a data operation:

- **Only an operation counts:** the traits of `cgp-field` and `cgp-field-extra`, except the
  field-access traits, which read one field. A method call considers only operations taking `self`,
  so `config.builder()` keeps rustc's "associated function" error
  (`tests/ui/pass-through/data_function_called_as_method.rs`).
- **Only a trait in scope at the call counts,** as in the compiler's own lookup, so another
  library's `Config::builder()` keeps rustc's diagnostic
  (`tests/ui/pass-through/data_operation_name_not_in_scope.rs`).
- **An error on the whole call is about its result,** which has another type than its place expects,
  or lacks a trait. rustc puts the operation's own failure on an argument, the method's name, or the
  type of a path, so the anchor leaves an error on the whole call as rustc wrote it
  (`tests/ui/data/extensible-data/build_field_misspelled_last_field_result_mismatch.rs`,
  `tests/ui/data/extensible-data/data_call_result_unmet_bound.rs`). The provider-call anchor takes
  such an error, since a component call's own failure can stand there
  ([a limit](../../issues/usability.md#calls)). The bound-call anchor
  [leaves it too](#bounds-of-a-called-generic-function).
- **A computed tag declines.** `Symbol!` expands to const generic arguments, read through
  `lit_to_const`, which reports nothing. A braced literal is read through its braces, and a computed
  `{ 0 + 1 }` leaves the tag unknown. Its stand-in is a unit constant, since an error constant would
  register a delayed bug (`tests/ui/data/extensible-data/build_field_twice_computed_tag.rs`).

The anchor also takes two shapes no other anchor sees, because an operation can fail before its
bounds are checked. A builder with a field unset has no `finalize_build`, so the probe reports "no
method named" (`tests/ui/data/extensible-data/finalize_build_premature.rs`), and an extractor with
one variant left rejects the tag as an `E0308`
(`tests/ui/data/extensible-data/extract_field_twice.rs`). Both are reported while the body is
type-checked, so the solver may run. An `E0308` is taken only when every cause is a field or variant
that is missing or in another state, since it is otherwise a plain type error
(`tests/ui/data/extensible-data/build_field_misspelled_last_field.rs`). The "no method named" shape
is told apart from the method-bounds `E0599`, which the same probe builds, as
[the dispatch-call anchor](#methods-that-the-compiler-does-not-find) needs too. The result is headed
`[CGP-E050]`, and the value is named plainly unless it carries wiring.

## Calls to a provider's own method

The provider-call anchor, tried tenth, reads a call through a provider's own path, which asserts the
provider trait as a `#[check_providers]` entry does. So it seeds the provider obligation and gives
the provider class `[CGP-E002]`. Candidates are the CGP provider traits in scope that declare a
function of the name. Every argument is an input, and a binding is typed through it, so a matcher's
`shape` argument takes its type from the enclosing signature
(`tests/ui/data/extensible-data/matcher_missing_arm.rs`). The walk is rooted at the provider trait's
context argument, so a call that leaves it unknown declines.

```rust
let _ = PipeHandlers::<Product![Increment, Increment]>::compute(&(), PhantomData::<()>, 1u8);
```

```text
error[E0599]: [CGP-E002] `Increment` implements `Computer` only with `Input = u8`, not `Input = Result<u8, &str>`
  --> src/main.rs:23:61
   |
23 |     let _ = PipeHandlers::<Product![Increment, Increment]>::compute(&(), PhantomData::<()>, 1u8);
   |                                                             ^^^^^^^
   |
   = note: root cause: [CGP-E127] `Increment` implements `Computer` only with `Input = u8`, not `Input = Result<u8, &str>`
           this is required through the dependency chain:
             [CGP-E102] provider trait impl `Computer<(), u8>` with context `()` for provider `PipeHandlers<Product![Increment, Increment]>`
             └─ [CGP-E102] provider trait impl `Computer<(), u8>` with context `()` for provider `ComposeHandlers<Increment, Increment>`
               └─ [CGP-E102] provider trait impl `Computer<(), Result<u8, &str>>` with context `()` for provider `Increment`
                 └─ [CGP-E127] `Increment` implements `Computer` only with `Input = u8`, not `Input = Result<u8, &str>`
```

## Bounds of a called generic function

The bound-call anchor, tried eleventh and gated to `E0277` and `E0271`, reads a call to a free
generic function by path, whose own `where` bound the context fails. The constructor of a tuple
struct is such a function too, with the bounds of its struct. Nothing in such a call invokes
the trait, so no receiver carries the context and no span names the trait:

```rust
fn fail<Context: CanRaiseError<String>>() -> Context::Error {
    Context::raise_error(String::new())
}

let _ = fail::<App>(); // `App` wires no error raiser
```

The function's parameters start as fresh variables. The turbofish fills its explicit parameters, and
each argument unifies with its declared input, a binding keeping its references (`greet_all(app)`
for `app: &App` fills `&Context`). Each failing bound on a CGP consumer or blanket trait whose
`Self` is a context is then walked, and a bound on any other trait stays as rustc wrote it. This
case reads ``[CGP-E001] missing wiring for `ErrorRaiserComponent` on `App` ``. Building
`Holder(app)` for a `Holder<T: GetName>` names the field that `App` lacks
(`tests/ui/hidden/unsatisfied-dependency/cgp_fn_struct_bound.rs`). A struct literal and the
constructor of a variant are left out.

**An error stands for the one bound that its note points at.** A call that fails two bounds gets an
error for each at the same argument. Taking the first CGP bound for both would drop the other error
as a repeat, such as the one on `Clone` in `fn keep<T: GetName + Clone>`
(`tests/ui/hidden/unsatisfied-dependency/call_with_two_failing_bounds.rs`). A diagnostic without a
place on a bound of the declaration still tries them all, unless it marks the whole call.

**An error that marks the whole call is about the value that the call gives,** such as a `Clone`
that `Holder<App>` lacks in `keep(Holder(app))`. rustc puts the failure of the call's own bound on
its function or on an argument. The anchor therefore leaves the error on the value as rustc wrote
it, beside the one on the bound
(`tests/ui/hidden/unsatisfied-dependency/built_value_unmet_bound.rs`).

It comes before the by-blanket-trait anchor because rustc's notes name a trait deeper in the chain,
and the tree should start at the bound the call requires
(`tests/ui/hidden/unsatisfied-dependency/consumer_bound_call.rs`). It reads no method's own bound,
which is a [boundary](overview.md#boundaries).

The bound can also fail on an associated type that its impl constrains. rustc then reports an
`E0271`. A `#[cgp_auto_dispatch]` payload whose associated type differs from the first variant's
fails this way. The call `units(&[Shape::Circle(Circle)])`, with `units<T: HasUnit>`, then leads
with
``[CGP-E005] associated type `Unit` of `HasUnit` on `Square` is `u32`, but `&str` is required``. Its
tree is the method-call form's, through the dispatch of `unit` to `Square`
(`tests/ui/hidden/unsatisfied-dependency/auto_dispatch_associated_type_mismatch_generic_bound.rs`).

## Further reading

- [Typed root-cause resolution](overview.md): the pipeline overview, and the boundaries.
- [Anchoring the starting obligation](anchors.md): the order of the anchors, and the span-matching
  ones.
- [Walking to the root cause](walk.md): how a seed, placeholders included, is descended.
- [Panic hazards](../panic-hazards.md): why `tcx.typeck` is off limits.

## Tests

The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui). These tests cover this document:

- `tests/ui/hidden/unsatisfied-dependency/`: `cascade_*` and `call_site_*` for the seed,
  `generic_fn_*` for an unbounded receiver and its declines, `provider_called_directly*` for the
  provider call, `*_provider_trait_not_in_scope` for a method that is not found, and
  `raise_error_unwired_call`, `consumer_bound_call`, `cgp_fn_where_bound`, `cgp_fn_struct_*`, and
  `generic_consumer_bound_reference_binding` for the bound call.
- `tests/ui/data/extensible-data/`: the data-call anchor over chains, pattern bindings, and tags.
- [`cargo-cgp-rustc-call-anchors/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-call-anchors/tests):
  the requirement that each kind of call stands for, over a program that does not type-check, and
  what the data-call anchor accepts.
- [`cargo-cgp-rustc-method-calls/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-method-calls/tests)
  and
  [`cargo-cgp-rustc-call-seeds/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-call-seeds/tests):
  the calls that a caret is about, the context of a call, and what its arguments fix.

## Source

- [`cargo-cgp-rustc-call-anchors`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-call-anchors):
  `find_call.rs` and `unbounded.rs` for the call-site and the dispatch-call anchors, `data_call.rs`
  for the data-call anchor, and `provider_call.rs` and `bound_call.rs`.
- [`cargo-cgp-rustc-method-calls`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-method-calls)
  and
  [`cargo-cgp-rustc-call-seeds`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-call-seeds):
  the search for the call that a caret is about, its receiver's type, and its seed.
- [`cargo-cgp-rustc-bodies`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-bodies),
  [`cargo-cgp-rustc-exprs`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-exprs),
  and
  [`cargo-cgp-rustc-method-traits`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-method-traits):
  the search for a call, the typer, and the search for the traits of a method.
