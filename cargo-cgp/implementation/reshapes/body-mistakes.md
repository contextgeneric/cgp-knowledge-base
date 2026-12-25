# Body mistakes

Four stages, one for each mistake, reword the mistakes in a body that `#[handle_error]` or
`#[handle_log]` rewrites, `[CGP-E080]` to `[CGP-E083]`. Such a body is lowered by its host,
`#[cgp_fn]`, `#[cgp_impl]`, or `#[cgp_module]`, into an impl over the generated `__Context__`.
rustc's error for a mistake there therefore names that parameter or the abstract `Error`, never the
magic method or macro that fixes it. The stages run before
[the `?` cascade stage](../emitter/dropped-suggestions.md#question-mark-cascades), so a `?` in such
a body is reworded rather than dropped.

Each stage takes the errors of one code and message, and its decision confirms the mistake. The
error has to be in a host's impl, and what the table's third column gives has to hold. The decisions
[ask the compiler through facts](../architecture.md#the-compilers-context):

| Mistake | Signal | Confirmed by | Code |
| --- | --- | --- | --- |
| `?` on a foreign error | the `E0277` "`?` couldn't convert the error" | the function returns `HasErrorType::Error` on the impl's context, and the typer reads the `?`'s operand | `CGP-E080` |
| an untyped `.raise_error()` | an `E0277` on `CanRaiseErrorWithContext<_>` or `CanRaiseError<_>` | the call at the caret names `cgp-error`'s raise trait with its source written as `_` | `CGP-E081` |
| `.wrap_error()` on a foreign error | an `E0308` at the call | the call names `cgp-error`'s wrap trait, and its receiver's error is not the abstract `Error` | `CGP-E082` |
| a log field that is not a `LogValue` | an `E0277` on `LogValue` | the expansion casts exactly one field that fails to `cgp-log-extra`'s `LogValue`, by `DefId` | `CGP-E083` |

A host's impl is one that [`is_cgp_definition_impl`](undeclared-traits.md) recognizes, a
`#[cgp_module]` impl included. A raw `#[cgp_provider]` or `#[cgp_new_provider]` impl therefore keeps
rustc's error (`tests/ui/pass-through/raw_provider_question_mark_on_foreign_error.rs`,
`tests/ui/pass-through/raw_provider_untyped_raise.rs`). A host is known by the macro's name in the
source, so a body under a renamed import keeps it too
(`tests/ui/uncataloged/handle-error-bodies/handle_error_under_renamed_macro.rs`). A stage cannot
tell which companion attribute rewrote an impl, so the helps are worded to hold whether or not the
body carries the attribute. The `[CGP-E080]` help names `.raise_error()?` as a magic method of
`#[handle_error]`, and the `[CGP-E083]` help names `#[handle_log]`'s macros.

These points need care:

- **The source type comes from [the expression typer](../typed-resolution/expression-typer.md).**
  `[CGP-E080]` reads the `?`'s operand, and `[CGP-E081]` and `[CGP-E082]` the scrutinee of the
  `match` that the magic method lowers to. The macro spans that `match` on the method's `.`, so the
  reader takes the first `match` in the same body that overlaps the call. The typer reads a method's
  turbofish and a primitive's inherent methods, so `raw.parse::<u16>()` reads as
  `Result<u16, ParseIntError>`. `[CGP-E081]` writes `E` for a receiver the typer does not read, such
  as a closure's call (`tests/ui/lowering/undeclared-dependency/untyped_raise_unread_source.rs`).
- **A declared source changes the `[CGP-E080]` help.** When a clause of the impl bounds the context
  by one of `cgp-error`'s raise traits over the source, the help writes `.raise_error()?`, and
  otherwise `.raise_error::<ParseIntError>()?`, since an untyped call would fail next
  (`tests/ui/uncataloged/handle-error-bodies/handle_error_question_mark_undeclared_source.rs`). Only
  a clause that the impl states itself counts, over the type as it is written there. A source that a
  supertrait declares, or that is written as an associated type, is named at the call
  (`tests/ui/uncataloged/handle-error-bodies/question_mark_declared_in_other_ways.rs`). So is one in
  a bound over every lifetime, such as `for<'a> CanRaiseErrorWithContext<Misread<'a>>`.
- **A type behind an associated type is not resolved.** A function that names its `Result` that way
  keeps rustc's `E0277`
  (`tests/ui/uncataloged/handle-error-bodies/question_mark_behind_associated_type.rs`), and so does
  a log field whose type is an associated type of a concrete one
  (`tests/ui/uncataloged/log-fields/log_field_projected_values.rs`).
- **The help for an error that borrows from an argument does not compile as it stands.** It writes
  the type as `Misread<'_>`, and the `'_` is rejected at the call and in the attribute. The reader
  has to name a lifetime there, or [bound the source over every
  lifetime](../../../cgp/reference/attributes/handle_error.md#known-issues)
  (`tests/ui/uncataloged/handle-error-bodies/foreign_error_with_lifetime.rs`).
- **CGP's traits are known by their crate.** A program's own `HasErrorType` or `CanRaiseError` keeps
  rustc's errors (`tests/ui/pass-through/error_traits_of_the_programs_own.rs`).
- **A concrete error is plain Rust.** A function whose error type is concrete, such as
  `Result<u16, String>`, keeps rustc's `E0277` on a `?`
  (`tests/ui/pass-through/cgp_fn_question_mark_into_concrete_error.rs`), and an `E0308` at
  `.wrap_error()` on a `Result` that holds the abstract `Error` is another mismatch
  (`tests/ui/pass-through/handle_error_wrap_error_result_mismatch.rs`).
- **A closure in the body is read through its function.** A mistake inside a closure has the closure
  as its body owner. A closure has no name, and only typeck gives its signature. A `?` there returns
  from the closure, so it keeps rustc's `E0277`
  (`tests/ui/pass-through/handle_error_question_mark_in_closure.rs`). The body of an `async`
  function is a coroutine, so its `?` keeps the `E0277` too
  (`tests/ui/uncataloged/handle-error-bodies/handle_error_async_bodies.rs`). An untyped
  `.raise_error()` in a closure names the function that holds the closure, whose attribute lists the
  sources. It writes `E` when the closure's parameter has no written type, and a `.wrap_error()` on
  such a receiver keeps rustc's `E0308`
  (`tests/ui/uncataloged/handle-error-bodies/handle_error_magic_calls_in_closures.rs`). A log field
  that a closure takes as a parameter is read through the typer
  (`tests/ui/uncataloged/log-fields/log_field_in_closure.rs`).
- **A log field is read from the expansion.** `#[handle_log]` binds each field's value as
  `__cgp_log_value_N`, casts it to `&dyn LogValue`, and lists the keys in a `__CGP_LOG_KEYS` const,
  all spanned on the macro's `!`. A parameter's type comes from the method's signature, which keeps
  an abstract type that `#[use_type]` writes, and any other value's from the typer. The form decides
  the help: a type parameter, a projection on the context, whose trait the `#[uses]` bound names, or
  a concrete type, whose `Debug` and `Display` the solver confirms. rustc reports one error for two
  failing fields at one caret, so such a call keeps rustc's output
  (`tests/ui/uncataloged/log-fields/log_field_shapes.rs`).
- **Any type parameter counts as the context.** A `?` in a function that returns `Other::Error`, or
  in a nested function over a parameter of its own, gets a `[CGP-E080]` whose help does not fit
  (`tests/ui/uncataloged/handle-error-bodies/question_mark_into_other_error_types.rs`,
  `tests/ui/uncataloged/handle-error-bodies/question_mark_in_nested_fn.rs`).
- **One of several decides.** Of the `?`s that end at the caret, the first one does, and of the
  calls that overlap it, the shortest, since the calls of a chain lie inside one another. Of two
  equal ones, as a macro can write them, the first counts
  (`tests/ui/uncataloged/handle-error-bodies/handle_error_bodies_by_one_macro.rs`).
- **The first `match` that overlaps the call gives the source.** An untyped `.raise_error()` in an
  arm of the program's own `match` reads that one's scrutinee
  (`tests/ui/lowering/undeclared-dependency/untyped_raise_in_match.rs`).
- **The first key at the field's position names the field.** The keys are looked up by the place of
  the log call, as the fields are. When one macro of the program writes several log calls, they
  share that place, so the key can be another call's
  (`tests/ui/uncataloged/log-fields/log_two_calls_by_one_macro.rs`).
- **Only a `?` asks for a context that is a type parameter.** In a provider for a concrete context,
  an untyped `.raise_error()` and a `.wrap_error()` on a foreign error are reworded all the same
  (`tests/ui/uncataloged/handle-error-bodies/handle_error_for_concrete_context.rs`).
- **A log field whose type holds a lifetime of the function makes the tool panic.** The type of a
  parameter holds one inside it where the function leaves the lifetime out, as in `Option<&str>`,
  `&[&str]`, `Name<'_>`, and the trait object of a `&dyn Debug`, and where a method declares it. The
  tool builds the bound on that type, whose lifetime is still bound. The panic is contained, and
  rustc's error stays with a note on an internal error. The tool checks each field of the call, so
  one that can be logged, such as an `Arguments<'_>`, makes it panic beside one that cannot. Any
  other lifetime is erased. A local value that borrows, a `Box<dyn Debug>`, and a
  `&(dyn Debug + 'static)` are therefore reported
  (`tests/ui/uncataloged/log-fields/log_field_with_lifetime.rs`).
- **Incremental compilation hides `[CGP-E083]`.** The compiler then marks each span of a body with
  the item that holds it. The readers compare whole spans, and the expansion's keys are in a const
  item of their own, so they find no key, and rustc's error stays. Cargo compiles incrementally by
  default in the `dev` profile. A call in the program's own macro is found, since both spans lead to
  that macro's call. The UI suite sets `CARGO_INCREMENTAL=0`, so its snapshots do not show this.

## Tests

The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui). These tests cover this document:

- [`cargo-cgp-body-mistakes/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-body-mistakes/tests):
  each mistake's wording, when a log field's report has a `help`, and the rustc phrasings. The
  decisions run over programs given as lists, and the stages over a diagnostic of the test's own.
- [`cargo-cgp-driver/tests/driver/body_mistakes.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/tests/driver/body_mistakes.rs):
  the `?`s, the calls, the log fields, and the types that the readers find, on the compiler.
- `tests/ui/uncataloged/handle-error-bodies/` and `tests/ui/uncataloged/log-fields/`: the mistakes,
  end to end.
- `tests/ui/lowering/undeclared-dependency/`: the untyped `.raise_error()` fixtures.

## Source

- [`detect/body_mistake.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/detect/body_mistake.rs):
  the readers that answer the decisions' facts.
- [`cargo-cgp-rustc-bodies`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-bodies)
  and [`cargo-cgp-rustc-exprs`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-exprs):
  the search through a program's bodies, and the type of an expression.
- [`cargo-cgp-body-mistakes`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-body-mistakes):
  the classes with their wording and their codes, the rustc phrasings that the stages key on, the
  decisions, and the stages.
