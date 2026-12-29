# Body mistakes

Four stages, one for each mistake, reword the mistakes in a body that `#[handle_error]` or
`#[handle_log]` rewrites, `[CGP-E080]` to `[CGP-E083]`. Such a body is lowered by its host,
`#[cgp_fn]`, `#[cgp_impl]`, or `#[cgp_module]`, into an impl over the generated `__Context__`.
rustc's error for a mistake there therefore names that parameter or the abstract `Error`, never the
magic method or macro that fixes it.
[The `?` errors that the flush can drop](../emitter/dropped-suggestions.md#question-mark-cascades)
have other messages than these, so a `?` on a foreign error is never dropped as one.

Each stage takes the errors of one code and message, and its decision confirms the mistake. The
error has to be in a host's impl, and what the table's third column gives has to hold. The decisions
[ask the compiler through facts](../architecture.md#the-compilers-context):

| Mistake | Signal | Confirmed by | Code |
| --- | --- | --- | --- |
| `?` on a foreign error | the `E0277` "`?` couldn't convert the error" | the function returns `HasErrorType::Error` on the impl's context, also as an `async` one, and the typer reads the `?`'s operand | `CGP-E080` |
| an untyped `.raise_error()` or `.raise_and_wrap_error()` | an `E0277` on `CanRaiseErrorWithContext<_>` or `CanRaiseError<_>` | the call at the caret names `cgp-error`'s raise trait with its source written as `_` | `CGP-E081` |
| `.wrap_error()` on a foreign error | an `E0308` at the call | the call names `cgp-error`'s wrap trait, and its receiver's error is not the abstract `Error` | `CGP-E082` |
| log fields that are no `LogValue`s | an `E0277` on `LogValue` | the expansion casts a field of the type in the message to `cgp-log-extra`'s `LogValue`, by `DefId`, and that type fails | `CGP-E083` |

A host's impl is one that [`is_cgp_definition_impl`](undeclared-traits.md) recognizes, a
`#[cgp_module]` impl included. A raw `#[cgp_provider]` or `#[cgp_new_provider]` impl therefore keeps
rustc's error (`tests/ui/pass-through/raw_provider_question_mark_on_foreign_error.rs`,
`tests/ui/pass-through/raw_provider_untyped_raise.rs`). A host is known by the macro's definition,
so a body under a renamed import gets the same reports
(`tests/ui/uncataloged/handle-error-bodies/handle_error_under_renamed_macro.rs`). A stage cannot
tell which companion attribute rewrote an impl, so the helps are worded to hold whether or not the
body carries the attribute. The `[CGP-E080]` help names `.raise_error()?` as a magic method of
`#[handle_error]`, and the `[CGP-E083]` help names `#[handle_log]`'s macros.

These points need care:

- **The source type comes from [the expression typer](../typed-resolution/expression-typer.md).**
  `[CGP-E080]` reads the `?`'s operand. For `[CGP-E081]` and `[CGP-E082]`, the magic method lowers
  to a `match` on its receiver whose `Err` arm binds the error that the call takes. So the reader
  follows that name to its pattern, and types the value of the pattern's `match`. A `match` of the
  program around the call does not count
  (`tests/ui/lowering/undeclared-dependency/untyped_raise_in_match.rs`). The typer reads a method's
  turbofish and a primitive's inherent methods, so `raw.parse::<u16>()` reads as `Result<u16,
  ParseIntError>`. `[CGP-E081]` writes `E` for a receiver the typer does not read, such as a
  closure's call (`tests/ui/lowering/undeclared-dependency/untyped_raise_unread_source.rs`).
- **A declared source changes the help.** When a clause of the impl raises the source, by the trait
  that the function's magic methods call, the helps of `[CGP-E080]` and `[CGP-E082]` leave the type
  out, and otherwise they write it, as `.raise_error::<ParseIntError>()?`, since an untyped call
  would fail next
  (`tests/ui/uncataloged/handle-error-bodies/handle_error_question_mark_undeclared_source.rs`). A
  function with a receiver calls `CanRaiseErrorWithContext`, and one without `CanRaiseError`
  (`tests/ui/uncataloged/handle-error-bodies/question_mark_declared_by_the_other_trait.rs`). Only a
  clause that the impl states itself counts, over the type as it is written there. A source that a
  supertrait declares, or that is written as an associated type, is named at the call
  (`tests/ui/uncataloged/handle-error-bodies/question_mark_declared_in_other_ways.rs`).
- **A returned type is resolved where it is no `Result`.** A function can name its `Result` through
  an associated type, which is then resolved under the function's own bounds. The error itself stays
  as the function writes it, so one that `#[use_type]` pins still counts as the context's
  (`tests/ui/uncataloged/handle-error-bodies/question_mark_behind_associated_type.rs`).
- **An error that borrows is declared by a bound.** rustc rejects a `'_` at the call and in the
  attribute, so the help writes the magic method without a type and [bounds the source over every
  lifetime](../../../cgp/reference/attributes/handle_error.md#known-issues), as `#[uses(for<'a>
  CanRaiseErrorWithContext<Misread<'a>>)]`
  (`tests/ui/uncataloged/handle-error-bodies/foreign_error_with_lifetime.rs`,
  `tests/ui/uncataloged/handle-error-bodies/foreign_errors_with_lifetimes_in_hosts.rs`). The typer
  erases every lifetime, so a `&'static str` gets such a bound too, which holds for it. The lifetime
  of a trait object, as in `Box<dyn Error>`, is left out, as a program leaves it out.
- **CGP's traits are known by their crate.** A program's own `HasErrorType` or `CanRaiseError` keeps
  rustc's errors (`tests/ui/pass-through/error_traits_of_the_programs_own.rs`).
- **A concrete error is plain Rust.** A function whose error type is concrete, such as
  `Result<u16, String>`, keeps rustc's `E0277` on a `?`
  (`tests/ui/pass-through/cgp_fn_question_mark_into_concrete_error.rs`), and an `E0308` at
  `.wrap_error()` on a `Result` that holds the abstract `Error` is another mismatch
  (`tests/ui/pass-through/handle_error_wrap_error_result_mismatch.rs`).
- **A closure in the body is read through its function.** A mistake inside a closure has the closure
  as its body owner. A closure has no name, and only typeck gives its signature. A `?` there or in
  an `async` block returns from there, so it keeps rustc's `E0277`
  (`tests/ui/pass-through/handle_error_question_mark_in_closure.rs`,
  `tests/ui/uncataloged/handle-error-bodies/question_mark_around_async_functions.rs`). The body of
  an `async` function is a coroutine as well, but counts as the function's own. The `Result` that it
  returns is the output of the function's future
  (`tests/ui/uncataloged/handle-error-bodies/handle_error_async_bodies.rs`). An untyped
  `.raise_error()` in a closure names the function that holds the closure, whose attribute lists the
  sources. It writes `E` when the closure's parameter has no written type, and a `.wrap_error()` on
  such a receiver keeps rustc's `E0308`
  (`tests/ui/uncataloged/handle-error-bodies/handle_error_magic_calls_in_closures.rs`). A log field
  that a closure takes as a parameter is read through the typer
  (`tests/ui/uncataloged/log-fields/log_field_in_closure.rs`).
- **A log field is read from the expansion.** `#[handle_log]` puts what it writes for a call at the
  macro's `!`. It binds each value, and calls `LogFields::new` with the `__CGP_LOG_KEYS` const and a
  list of the values as `&dyn LogValue`. The reader takes the keys and the values from that call, so
  a field has the key of its own call. A field with a shorthand, as `?user`, is left out, since its
  value need not be a `LogValue`.
- **The type of a log field is the one it has in the end.** A name that a parameter binds has its
  type from the function's signature, also inside a pattern of tuples, structs, and references. The
  type of any other value comes from the typer. An associated type is then resolved under the
  function's bounds, so an abstract type that `#[use_type]` pins reads as the type it is
  (`tests/ui/uncataloged/log-fields/log_field_pinned_types.rs`,
  `tests/ui/uncataloged/log-fields/log_field_projected_values.rs`). It stays as written where it
  stands for a hidden definition, or for an inner item of a `#[cgp_module]`, such as the struct
  `shop_types::Price<…>` for a type of the module `shop` that holds an abstract type
  (`tests/ui/uncataloged/log-fields/log_fields_in_other_hosts.rs`). An inner item is known by its
  module, which is hidden and has the name that the macro gives. A module that the program hides
  itself does not count, so a type in it is named.
- **The form of the type decides the help.** It is a type parameter, a projection on a type
  parameter, whose trait the `#[uses]` bound names, or a concrete type, whose `Debug` and `Display`
  the solver confirms. A projection on another type and a hidden type have no form, and keep rustc's
  error (`tests/ui/uncataloged/log-fields/log_field_types.rs`).
- **The help is left out where a part of it does not compile.** An `impl Trait` has no name to bound
  it by, and `#[uses]` reaches the types of the context alone, so neither the first nor the
  associated type of another parameter has a help
  (`tests/ui/uncataloged/log-fields/log_field_types.rs`). A shorthand such as `?user` records the
  variable or the constant `user`. A value of another name, or without one, therefore has none. A
  reference to the variable counts as the variable, and so does `*user` for a reference `user`. For
  another pointer, the shorthand would record the pointer
  (`tests/ui/uncataloged/log-fields/log_field_values.rs`).
- **One error stands for every field of its type.** rustc reports each type that fails once at the
  call's one caret. The decision compares the type in the message with the text of each field's
  type, lifetimes left out, and the report names all fields of the type
  (`tests/ui/uncataloged/log-fields/log_field_shapes.rs`,
  `tests/ui/uncataloged/log-fields/log_fields_of_several_types.rs`). An error on another type stays,
  such as one on a value that the tool does not read
  (`tests/ui/uncataloged/log-fields/log_field_unread_values.rs`). The types are not compared when all
  fields are read and one type alone fails, since the error can be about no other.
- **Only the context's own error counts.** The magic methods raise the error of the impl's context,
  so a `?` into `Other::Error` keeps rustc's `E0277`
  (`tests/ui/uncataloged/handle-error-bodies/question_mark_into_other_error_types.rs`). So does one
  in a nested function, which the attribute does not rewrite. Such a function is an item of no impl,
  also where its own parameter repeats the context's name
  (`tests/ui/uncataloged/handle-error-bodies/question_mark_in_nested_fn.rs`,
  `tests/ui/uncataloged/handle-error-bodies/question_mark_in_nested_fn_with_same_parameter.rs`).
- **One of several decides.** Of the `?`s that end at the caret, the first one in a function that
  returns a `Result` does. One in a constant has no such function and is passed over
  (`tests/ui/uncataloged/handle-error-bodies/question_mark_in_constant_and_method.rs`). Of the calls
  that overlap the caret, the shortest decides, since the calls of a chain lie inside one another.
  Of two equal ones, as a macro can write them, the first counts
  (`tests/ui/uncataloged/handle-error-bodies/handle_error_bodies_by_one_macro.rs`).
- **A raise inside a wrap is `.raise_and_wrap_error()`.** That method raises its source by the same
  call as `.raise_error()`, as the argument of the call that wraps it. The message and the help then
  name the method that the program calls. The caret is the `.` before that method, while for
  `.raise_error()` it is the method's name
  (`tests/ui/lowering/undeclared-dependency/untyped_raise_and_wrap.rs`).
- **The log calls of a macro are told apart by their place.** Two calls that a macro of the program
  writes have a `!` each, and two uses of the macro have a call site each
  (`tests/ui/uncataloged/log-fields/log_two_calls_by_one_macro.rs`,
  `tests/ui/uncataloged/log-fields/log_fields_by_one_macro.rs`). The calls that a repetition in the
  macro writes share both. Their fields are searched together, and the type of the error tells which
  one it is about (`tests/ui/uncataloged/log-fields/log_calls_by_repetition.rs`).
- **Only a `?` asks for a context that is a type parameter.** In a provider for a concrete context,
  an untyped `.raise_error()` and a `.wrap_error()` on a foreign error are reworded all the same
  (`tests/ui/uncataloged/handle-error-bodies/handle_error_for_concrete_context.rs`).
- **The type of a log field holds no lifetime of its function.** The type of a parameter has one
  inside it where the function leaves the lifetime out, as in `Option<&str>`, `&[&str]`, `Name<'_>`,
  and the trait object of a `&dyn Debug`, and where a method declares it. The signature binds that
  lifetime, and the solver [panics on a type that keeps
  it](../panic-hazards.md#feeding-escaping-bound-variables-to-inference-has_escaping_bound_vars), so
  the reader erases it with every other lifetime
  (`tests/ui/uncataloged/log-fields/log_field_borrowed_parameter.rs`,
  `tests/ui/uncataloged/log-fields/log_field_with_lifetime.rs`).
- **The places of a log call are compared without their items.** An incremental compilation, cargo's
  default in the `dev` profile, marks a span with the item that holds it, and the comparison leaves
  that mark out. CI runs the log fixtures a second time with `CARGO_INCREMENTAL=1`, since
  [the main run](../testing/harness.md#toolchain-and-determinism) turns it off.

## Tests

The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui). These tests cover this document:

- [`cargo-cgp-body-mistakes/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-body-mistakes/tests):
  each mistake's wording, when a log field's report has a `help`, and the rustc phrasings. The
  decisions run over programs given as lists, and the stages over a diagnostic of the test's own.
- [`cargo-cgp-rustc-body-mistakes/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-body-mistakes/tests):
  the `?`s, the calls, the log fields, and the types that the readers find, on the compiler.
- `tests/ui/uncataloged/handle-error-bodies/` and `tests/ui/uncataloged/log-fields/`: the mistakes,
  end to end.
- `tests/ui/lowering/undeclared-dependency/`: the untyped `.raise_error()` fixtures.

## Source

- [`cargo-cgp-rustc-body-mistakes`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-body-mistakes):
  the readers that answer the decisions' facts.
- [`cargo-cgp-rustc-bodies`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-bodies)
  and [`cargo-cgp-rustc-exprs`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-exprs):
  the search through a program's bodies, and the type of an expression.
- [`cargo-cgp-body-mistakes`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-body-mistakes):
  the classes with their wording and their codes, the rustc phrasings that the stages key on, the
  decisions, and the stages.
