# Dropped suggestions

The emitter drops or edits what a rewritten diagnostic no longer needs: a `?` error that restates a
failure, a suggestion no edit of the source can apply, and an error code left in the footer.

## Dropping a question-mark cascade

Once a consumer call fails and its result meets `?`, the type of `expr?` cannot be resolved, so
rustc adds a `Try` or `FromResidual` error that restates the failure and dumps the unresolved
projection. The emitter records the primary span of every CGP failure it recognizes, before
de-duplication so a dropped re-report still anchors its cascade, and drops a `?` error whose span
overlaps one. A `?` error that arrives before its failure is held, and the flush drops it once every
span is recorded, so the drop does not depend on which of the two arrives first.

The scope is deliberately tight: a `?` misuse elsewhere stays, and the resolver declines every `?`
error, since it would otherwise re-anchor one onto the call it overlaps. Only the `?` cascade is
dropped, never a `[T]: Sized` one, which can land off the failing expression, where suppressing it
would risk hiding an unrelated error
([`cascade_after_use_site`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/cascade_after_use_site.rs)).

## Dropping a suggestion that names a generated identifier

A CGP macro spells the names it declares only in its expansion as reserved identifiers
(`__Context__`, the lifetime `'__a__`). rustc may suggest inserting one into the user's source,
where it does not resolve, so the suggestion is wrong as it stands. For a `Cow<str>` return of a
`#[cgp_auto_dispatch]` method, `E0106` suggests `Cow<'__a__, str>`, the lifetime of the walk's
method.

**A generated lifetime in an `E0106` suggestion becomes `'_`.** The walk lacks a lifetime that the
user's own signature elides. The tool therefore writes the suggestion's generated lifetime as the
elided `'_` and words the suggestion `` write the lifetime as `'_` ``. The help then gives the
`Cow<'_, str>` that compiles
([`auto_dispatch_hidden_return_lifetime`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/uncataloged/macro-defects/auto_dispatch_hidden_return_lifetime.rs)).
The tool does not check the fix, so the fix is `MaybeIncorrect`. These cases take another form:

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
([`reserved_lifetime_written`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/pass-through/reserved_lifetime_written.rs)).
rustc offers alternative bounds as one suggestion with several substitutions, so the wrong ones go
and the rest stay
([`generic_fn_consumer_not_in_scope`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/generic_fn_consumer_not_in_scope.rs)).
A suggestion left with none goes too, or JSON would still show its message
([`provider_trait_in_inner_bound`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/wrong-component-half/provider_trait_in_inner_bound.rs)).

Three limits follow from reading one file: a comment there that spells the name keeps the
suggestion, a reserved name the program declares in another file counts as generated, and a
suggestion left with one bound keeps rustc's plural message.

## Dropping a suggestion spliced after an attribute macro

An attribute macro's generated code carries the attribute's span, so rustc can suggest an insertion
right after its `]`, such as `#[cgp_auto_getter].as_deref()`, which no edit of the user's source can
apply
([`auto_getter_mut_option`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/uncataloged/macro-defects/auto_getter_mut_option.rs)).
`drop_attribute_splices` recognizes it by the span it edits, never its text: an insertion at a span
an attribute macro's expansion carries, exactly where that expansion's call site ends.

Three neighbors must keep their suggestions: a crate without CGP
([`attribute_splice_without_cgp`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/pass-through/attribute_splice_without_cgp.rs)), a token an attribute macro re-spanned, which is still the
user's code
([`respanned_token_suggestion`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/pass-through/respanned_token_suggestion.rs)), and the end of a function-like macro's call, a valid edit
([`function_macro_suggestion`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/pass-through/function_macro_suggestion.rs)).

## Rebuilding the `--explain` footer

**The `rustc --explain` footer is rebuilt for every flush, not only here.** rustc builds it from
every code it registered, a superset of what survives the emitter's drops and merges.
`rebuild_explain_footers` filters the footer's own codes rather than building a fresh set, since
rustc lists only codes with an extended explanation. If it parses no code from any footer line,
rustc reworded them, so it leaves the footer as written, a stale footer being a smaller fault than a
deleted one.

## Tests
- [`tests/driver/generated_names.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/tests/driver/generated_names.rs):
  an `E0106` suggestion's generated lifetime written as `'_`, alone, beside another alternative,
  and twice, and dropped outside an `E0106`.
- [`tests/ui/wiring/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/wiring) and
  [`tests/ui/lowering/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/lowering):
  each class above, cataloged by the [error classes](../../../cgp/errors/README.md).
- [`tests/ui/uncataloged/macro-defects/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/uncataloged/macro-defects) and
  [`tests/ui/pass-through/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/pass-through):
  the suggestions dropped and kept.

## Source

- [`emitter/generated_names.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/emitter/generated_names.rs),
  [`emitter/attribute_splice.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/emitter/attribute_splice.rs),
  [`emitter/stage/question_mark.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/emitter/stage/question_mark.rs),
  and [`emitter/flush/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-driver/src/emitter/flush):
  the edits and the drops.
