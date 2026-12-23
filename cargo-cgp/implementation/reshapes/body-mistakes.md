# Body mistakes

The `magic_body` stage rewords four mistakes in a body that `#[handle_error]` or `#[handle_log]`
rewrites, `[CGP-E080]` to `[CGP-E083]`. Such a body is lowered by its host, `#[cgp_fn]`,
`#[cgp_impl]`, or `#[cgp_module]`, into an impl over the generated `__Context__`. rustc's error for
a mistake there therefore names that parameter or the abstract `Error`, never the magic method or
macro that fixes it. The stage runs before the `?` cascade stage, so a `?` in such a body is
reworded rather than dropped.

Each signal is routed by its code and message, and its detector confirms it structurally. The
rustc-free `body_mistake` then chooses the code from the signal, whether the caret sits in a host's
impl, and whether the signal's confirmation holds:

| Mistake | Signal | Confirmed by | Code |
| --- | --- | --- | --- |
| `?` on a foreign error | the `E0277` "`?` couldn't convert the error" | the function returns `HasErrorType::Error` on the impl's context, and the typer reads the `?`'s operand | `CGP-E080` |
| an untyped `.raise_error()` | an `E0277` on `CanRaiseErrorWithContext<_>` or `CanRaiseError<_>` | the call at the caret names `cgp-error`'s raise trait with its source written as `_` | `CGP-E081` |
| `.wrap_error()` on a foreign error | an `E0308` at the call | the call names `cgp-error`'s wrap trait, and its receiver's error is not the abstract `Error` | `CGP-E082` |
| a log field that is not a `LogValue` | an `E0277` on `LogValue` | the expansion casts exactly one field that fails to `cgp-log-extra`'s `LogValue`, by `DefId` | `CGP-E083` |

A host's impl is one that [`is_cgp_definition_impl`](undeclared-traits.md)
recognizes, a `#[cgp_module]` impl included. A raw `#[cgp_provider]` or `#[cgp_new_provider]` impl
therefore keeps rustc's error
([`raw_provider_question_mark_on_foreign_error`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/pass-through/raw_provider_question_mark_on_foreign_error.rs),
[`raw_provider_untyped_raise`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/pass-through/raw_provider_untyped_raise.rs)).
The stage cannot tell which companion attribute rewrote an impl, so the helps are worded to hold
whether or not the body carries the attribute. The `[CGP-E080]` help names `.raise_error()?` as a
magic method of `#[handle_error]`, and the `[CGP-E083]` help names `#[handle_log]`'s macros.

These points need care:

- **The source type comes from the typer.** `[CGP-E080]` reads the `?`'s operand, and `[CGP-E081]`
  and `[CGP-E082]` the scrutinee of the `match` that the magic method lowers to. The macro spans
  that `match` on the method's `.`, so the detector takes the `match` in the same body that overlaps
  the call. The typer reads a method's turbofish and a primitive's inherent methods, so
  `raw.parse::<u16>()` reads as `Result<u16, ParseIntError>`. `[CGP-E081]` writes `E` for a receiver
  the typer does not read, such as a closure's call
  ([`untyped_raise_unread_source`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/untyped_raise_unread_source.rs)).
- **A declared source changes the `[CGP-E080]` help.** When a clause of the impl bounds the context
  by one of `cgp-error`'s raise traits over the source, the help writes `.raise_error()?`, and
  otherwise `.raise_error::<ParseIntError>()?`, since an untyped call would fail next
  ([`handle_error_question_mark_undeclared_source`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/uncataloged/handle-error-bodies/handle_error_question_mark_undeclared_source.rs)).
- **A concrete error is plain Rust.** A function whose error type is concrete, such as
  `Result<u16, String>`, keeps rustc's `E0277` on a `?`
  ([`cgp_fn_question_mark_into_concrete_error`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/pass-through/cgp_fn_question_mark_into_concrete_error.rs)),
  and an `E0308` at `.wrap_error()` on a `Result` that holds the abstract `Error` is another
  mismatch
  ([`handle_error_wrap_error_result_mismatch`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/pass-through/handle_error_wrap_error_result_mismatch.rs)).
- **A closure in the body is read through its function.** A mistake inside a closure has the
  closure as its body owner. A closure has no name, and only typeck gives its signature. A `?` there
  returns from the closure, so it keeps rustc's `E0277`
  ([`handle_error_question_mark_in_closure`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/pass-through/handle_error_question_mark_in_closure.rs)).
  An untyped `.raise_error()` there names the function that holds the closure, whose attribute lists
  the sources. It writes `E` when the closure's parameter has no written type, and a `.wrap_error()`
  on such a receiver keeps rustc's `E0308`
  ([`handle_error_magic_calls_in_closures`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/uncataloged/handle-error-bodies/handle_error_magic_calls_in_closures.rs)).
  A log field that a closure takes as a parameter is read through the typer
  ([`log_field_in_closure`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/uncataloged/log-fields/log_field_in_closure.rs)).
- **A log field is read from the expansion.** `#[handle_log]` binds each field's value as
  `__cgp_log_value_N`, casts it to `&dyn LogValue`, and lists the keys in a `__CGP_LOG_KEYS` const,
  all spanned on the macro's `!`. A parameter's type comes from the method's signature, which keeps
  an abstract type that `#[use_type]` writes, and any other value's from the typer. The form decides
  the help: a type parameter, a projection on the context, whose trait the `#[uses]` bound names, or
  a concrete type, whose `Debug` and `Display` the solver confirms. rustc reports one error for two
  failing fields at one caret, so such a call keeps rustc's output
  ([`log_field_shapes`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/uncataloged/log-fields/log_field_shapes.rs)).

## Tests
- [`tests/error_processing/body_mistake.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/tests/error_processing/body_mistake.rs):
  the code of a body mistake over every combination of its facts, and each mistake's wording.
- [`tests/ui/uncataloged/handle-error-bodies/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/uncataloged/handle-error-bodies) and
  [`tests/ui/uncataloged/log-fields/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/uncataloged/log-fields):
  the mistakes, end to end.

## Source

- [`detect/body_mistake.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/detect/body_mistake.rs):
  the detector.
