# Dropped suggestions

The emitter drops or edits text that does not belong in its output: a `?` error that restates a
failure, a suggestion that no edit of the source can apply, and the footer's code of an error that
is not shown.

## Question-mark cascades

Once a consumer call fails and its result meets `?`, the type of `expr?` cannot be resolved, so
rustc adds a `Try` or `FromResidual` error that restates the failure and dumps the unresolved
projection. The flush drops a `?` error when its caret contains that of a CGP failure.

The place decides, because rustc puts the two kinds of `?` error at two places:

- **An error that follows from a failure** stands on the whole `expr?`, for `Try` and for
  `FromResidual` alike, so it contains the failed call
  (`tests/ui/hidden/unsatisfied-dependency/cascade_after_use_site.rs`).
- **A `?` that the function cannot use** stands on the `?` alone. It stays beside a failure, and
  also inside a failing argument, whose caret then contains it
  (`tests/ui/hidden/unsatisfied-dependency/question_mark_beside_use_site.rs`,
  `tests/ui/hidden/unsatisfied-dependency/question_mark_inside_failing_argument.rs`).

One mistake of its own shares the place of the first kind: a `?` on a value that is no `Result` or
`Option`, where a failed call is an argument, as `count(app.greet())?` with a `count` that returns
`usize`. It is dropped too, and shows once the call is fixed. The place cannot tell it apart, and
rustc's label could, since it names the type there. The
[usability issues](../../issues/usability.md#faults-on-local-mistakes) record it.

The emitter records the primary span of every CGP failure it recognizes, before de-duplication, so
a dropped re-report still covers its cascade. Every `?` error is held until the flush, when each
span is recorded, so the drop does not depend on which of the two arrives first. The resolver
declines every `?` error, since it would otherwise attribute one to the call it overlaps. Only the
`?` cascade is dropped, never a `[T]: Sized` one. That one can fall outside the failing expression,
where suppressing it would risk hiding an unrelated error
(`tests/ui/hidden/unsatisfied-dependency/cascade_after_use_site.rs`).

## Generated identifiers

A CGP macro spells the names it declares only in its expansion as reserved identifiers
(`__Context__`, the lifetime `'__a__`). rustc may suggest inserting one into the user's source,
where it does not resolve, so the suggestion is wrong as it stands. For a `Cow<str>` return of a
`#[cgp_auto_dispatch]` method, `E0106` suggests `Cow<'__a__, str>`, the lifetime of the walk's
method.

**A generated lifetime in an `E0106` suggestion becomes `'_`.** The walk lacks a lifetime that the
user's own signature elides. The tool therefore writes the suggestion's generated lifetime as the
elided `'_` and words the suggestion `` write the lifetime as `'_` ``. The help then gives the
`Cow<'_, str>` that compiles
(`tests/ui/uncataloged/macro-defects/auto_dispatch_hidden_return_lifetime.rs`). The tool does not
check the fix, so the fix is `MaybeIncorrect`. These cases take another form:

- **Other alternatives:** a suggestion that also offers a lifetime the program declares keeps
  rustc's wording, which names no single lifetime.
- **Equal alternatives:** alternatives that the elision makes equal are kept once.
- **Other generated names:** a substitution that also names a generated identifier other than a
  lifetime is dropped, as for any other error.
- **An owned receiver:** its walk has no generated lifetime, so its `E0106` keeps rustc's
  `'static` suggestion.

**The edit and the drop run in two places, only in a crate that uses CGP.** The emitter applies
them as each diagnostic arrives. Lifetime errors arrive during name resolution, before an emitted
diagnostic can ask whether the crate uses CGP, so the `after_expansion` hook runs them again over
what was buffered.

**It reads the suggestion's text, because the span sits in the user's own code,** where nothing
marks it as the macro's. It removes each substitution holding a reserved name the edited file does
not contain, since a name the file spells is one the user wrote
(`tests/ui/pass-through/reserved_lifetime_written.rs`). rustc offers alternative bounds as one
suggestion with several substitutions, so the wrong ones are dropped and the rest stay
(`tests/ui/hidden/unsatisfied-dependency/generic_fn_consumer_not_in_scope.rs`). A suggestion left
without any is dropped too, or JSON would still show its message
(`tests/ui/lowering/wrong-component-half/provider_trait_in_inner_bound.rs`).

Three limits follow from reading one file: a comment there that spells the name keeps the
suggestion, a reserved name the program declares in another file counts as generated, and a
suggestion left with one bound keeps rustc's plural message.

## Attribute splices

An attribute macro's generated code carries the attribute's span, so rustc can suggest an insertion
right after its `]`, such as `#[cgp_auto_getter].as_deref()`, which no edit of the user's source can
apply (`tests/ui/uncataloged/macro-defects/auto_getter_mut_option.rs`). For a lifetime that a
generated path leaves out, it suggests one between the `#` and the `[`, as `#'_, [cgp_impl(…)]`,
which is no Rust
(`tests/ui/wiring/unresolved-wiring-name/provider_header_trait_lifetime_left_out.rs`).
`drop_attribute_splices` recognizes both by the span they edit, never by their text: an insertion at
a span an attribute macro's expansion carries, exactly where that expansion's call site ends or
right after its first character. The second comes during name resolution, so this drop runs in the
same two places as the one of generated identifiers.

Three neighbors must keep their suggestions: a crate without CGP
(`tests/ui/pass-through/attribute_splice_without_cgp.rs`), a token an attribute macro re-spanned,
which is still the user's code (`tests/ui/pass-through/respanned_token_suggestion.rs`), and the end
of a function-like macro's call, a valid edit
(`tests/ui/pass-through/function_macro_suggestion.rs`).

## Calls without the context

For a component's method on a value that does not implement it, rustc's method probe finds the
function of the provider trait, which has no receiver. It then suggests to call that function
through the type, as `String::greet()`. The function takes the context as an argument, which this
call leaves out, so it cannot compile. An error that names CGP's wiring loses all of the probe's
advice ([the text rewrite](../reshapes/text-rewrite.md)). Any other `E0599` that the resolver
declines loses this suggestion alone, since the probe's notes are what names the types there
(`tests/ui/lowering/undeclared-dependency/undeclared_calls_on_unread_receivers.rs`).

**The number of arguments tells a wrong suggestion from a right one.** `CanFindLeftOutContext`
finds the function by the trait and the place that rustc's note gives, and asks whether the call
gives fewer arguments than it takes. Two neighbors keep the suggestion:

- **A call on a provider's own value:** `AddOne.add_to(app, 1)` gives the context, and
  `AddOne::add_to(app, 1)` compiles
  (`tests/ui/lowering/undeclared-dependency/method_call_with_provider_trait_alone.rs`).
- **A function without a receiver in the consumer trait:** its provider trait's function takes no
  context either, so nothing is left out.

## The explain footer

**The `rustc --explain` footer is rebuilt for every flush.** rustc builds it from every code it
registered, a superset of what survives the emitter's drops and merges. `rebuild_footer`, in
`cargo-cgp-explain-footer`, decides what each line becomes from the lines and the codes still shown,
and the flush writes the result. It filters the footer's own codes rather than building a fresh set,
since rustc lists only codes with an extended explanation. If it parses no code from any footer
line, rustc reworded them, so the footer stays as written. A stale footer is a smaller fault than a
deleted one.

## Tests

The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui). These tests cover this document:

- [`cargo-cgp-emitter/tests/emitter/generated_names.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/emitter/cargo-cgp-emitter/tests/emitter/generated_names.rs):
  an `E0106` suggestion's generated lifetime written as `'_`, alone, beside another alternative, and
  twice, and dropped outside an `E0106`.
- [`cargo-cgp-rustc-diag/tests/rustc_diag/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-diag/tests/rustc_diag):
  in `attribute_splices.rs`, the places of an attribute where an insertion is dropped, and in
  `suggestions.rs`, the suggestion of a call dropped by its candidate.
- [`cargo-cgp-rustc-method-calls/tests/rustc_method_calls/left_out_context.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/rustc/cargo-cgp-rustc-method-calls/tests/rustc_method_calls/left_out_context.rs):
  which calls leave out the context, for the function of a provider trait and of other traits.
- [`cargo-cgp-flush/tests/flush/footers.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/emitter/cargo-cgp-flush/tests/flush/footers.rs):
  the footer rebuilt in a list of diagnostics, whose errors stay.
- [`cargo-cgp-emitter/tests/emitter/emitter_core.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/emitter/cargo-cgp-emitter/tests/emitter/emitter_core.rs):
  the spans recorded for the `?` cascade, by a reshaped error and by a repeated one.
- [`cargo-cgp-emitter/tests/emitter/transform.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/emitter/cargo-cgp-emitter/tests/emitter/transform.rs):
  the `?` cascade of an error that a stage reshaped, dropped by the whole transform.
- [`cargo-cgp-macro-names/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-macro-names/tests):
  which names count as generated, and the text with a generated lifetime elided.
- [`cargo-cgp-explain-footer/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-explain-footer/tests):
  the footer lines read and written, which lines and codes the rebuilt footer keeps, and a reworded
  footer, which gives no code.
- `tests/ui/hidden/unsatisfied-dependency/`: the `?` cascade.
- `tests/ui/uncataloged/macro-defects/` and `tests/ui/pass-through/`: the suggestions dropped and
  kept.

## Source

- [`cargo-cgp-emitter/src/generated_names.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/emitter/cargo-cgp-emitter/src/generated_names.rs),
  [`cargo-cgp-rustc-diag/src/attribute_splice.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/rustc/cargo-cgp-rustc-diag/src/attribute_splice.rs),
  [`cargo-cgp-rustc-method-calls/src/left_out_context.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/rustc/cargo-cgp-rustc-method-calls/src/left_out_context.rs),
  [`cargo-cgp-buffer`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/emitter/cargo-cgp-buffer),
  and [`cargo-cgp-flush`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/emitter/cargo-cgp-flush):
  the edits and the drops.
- [`cargo-cgp-macro-names`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-macro-names)
  and
  [`cargo-cgp-explain-footer`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-explain-footer):
  the rustc-free rules on generated names and on the footer's text.
