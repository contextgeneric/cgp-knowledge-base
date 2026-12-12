# `#[handle_log]`: the AST stack

`#[handle_log]` rewrites the magic macros of a `#[cgp_fn]` function or a `#[cgp_impl]` provider,
`log_trace!` to `log_error!` and `log_any_level!`, into a `CanFilterLog` check and a `CanLog` call,
adding the bounds they need. It is a modifier attribute that the `#[cgp_fn]` and `#[cgp_impl]`
collectors gather and the component collector rejects, and the [attribute-modifier
overview](README.md) describes the shared collection mechanism. This page covers the attribute's AST
type, the parser of the magic macros' arguments, the visitor that rewrites the body, and what each
host injects. For the user-facing syntax, expansion, and known issues, read the reference document
[reference/attributes/handle_log.md](../../../reference/attributes/handle_log.md).

## `HandleLogAttribute`

The attribute parses into `HandleLogAttribute`, a unit struct, since `#[handle_log]` takes no
arguments: each magic macro names its own level. A host that takes the attribute lowers it through
these functions:

- **`HandleLogAttribute::parse_into`:** parses the attribute into the collector's `Option`, and
  rejects arguments, as in `#[handle_log(info)]`, and a second `#[handle_log]` on the same item with
  `handle_log attribute can only be defined once`.
- **`HandleLogAttribute::desugar_impl_items`:** desugars each method of a `#[cgp_impl]` block
  through `desugar_log_handlers`, under its own receiver, and returns the bounds of every method, in
  the methods' order, each once; it combines the rejections of every method rather than stopping at
  the first.

`CgpComponentAttributes`, the collector of the trait macros, rejects the attribute with a message
naming the hosts that take it, as it rejects `#[handle_error]`.

## `LogMacroArgs`

`LogMacroArgs::parse` reads one magic macro's tokens, given the `LogMacroLevel` that the macro's name
selects, into the target, the level expression of `log_any_level!`, the fields, and the message:

```rust
log_info!(target: "app", user_id = id, %peer, ?request; "Hello, {}!", name)
log_any_level!(level, status = 404u16; "at runtime")
log_warn!("no fields: {}", name)
```

- **The split:** the parser splits the tokens once, at the first `;` outside any group, so a `;`
  inside a block, a closure, or a string literal stays in its field or argument. Without a `;`, the
  call has no fields.
- **The head:** an optional `target: "…",` comes first; the target must be a string literal. For
  `log_any_level!`, the level expression and a `,` follow it.
- **The fields:** each `LogField` holds its key, its `LogFieldKind`, and its value: `key = expr`
  records the value through its own `LogValue` impl, `key = %expr` and `%key` through `Display`, and
  `key = ?expr` and `?key` through `Debug`. A shorthand's value is the key as a path expression, and
  a raw identifier's key is recorded without its `r#`.
- **The message:** the format string and its arguments, whose first argument must be a string
  literal.

The parser rejects each malformed call with a message on the offending token, or on the macro's
delimiters or the `;` when it has none: a field without `=`, including a bare `key`, a field that
repeats an earlier field's key, compared without `r#` and reported on the repeated key, an empty
field list before a `;`, including one after a target or a level, a missing message, one that does
not start with a string literal, a target that is not a string literal, and a call of
`log_any_level!` without a level or without a message after it.

## The visitor

`desugar_log_handlers` rewrites the magic macros of one function body and returns the bounds they
need. It takes the body, the function's receiver, whose presence alone decides the logger, and
the `QualifiedSelf` of [`#[handle_error]`'s visitor](handle_error.md#the-visitor), the type the
expansion names as the context. A magic macro becomes a block:

```rust
// log_info!(user_id = id; "Hello, {}!", name), in a function with a receiver:
{
    static __CGP_LOG_SITE: LogSite =
        LogSite::new(module_path!(), module_path!(), file!(), line!());
    const __CGP_LOG_KEYS: &[&str; 1] = &["user_id"];
    if <Self as CanFilterLog<LevelInfo>>::log_enabled(&LevelInfo, &__CGP_LOG_SITE, __CGP_LOG_KEYS) {
        let __cgp_log_value_0 = &(id);
        <Self as CanLogWithContext<LevelInfo, LogEvent<'_>>>::log_with_context(
            Borrow::<Self>::borrow(&self),
            LevelInfo,
            LogEvent {
                site: &__CGP_LOG_SITE,
                message: format_args!("Hello, {}!", name),
                fields: LogFields::new(__CGP_LOG_KEYS, &[__cgp_log_value_0 as &dyn LogValue]),
            },
        );
    }
}
```

The expansion follows these rules:

- **The site:** the `static LogSite` holds the call's target, its module path, its file, and its
  line, and the target defaults to the module path. The site uses none of the function's generic
  parameters, so Rust accepts it inside a generic function, and every context that calls the function
  shares it.
- **The filter first:** the field values, the format arguments, and the logger call are inside the
  `if`, so a call whose filter returns `false` evaluates none of them.
- **The fields:** each value is bound as `&(expr)`, so a field such as `name = self.name` borrows
  rather than moves, and a `%` or `?` field is recorded as `&LogDisplay(value)` or `&LogDebug(value)`.
- **The logger:** a function with a receiver calls `CanLogWithContext::log_with_context` on
  `Borrow::<Self>::borrow(&self)`, for every receiver form, and one without calls `CanLog::log`; both
  pass the same `LogEvent`.
- **The level:** a static-level macro passes its level type's unit value to both calls;
  `log_any_level!` binds its level once, as `let __cgp_log_level: AnyLogLevel = level;`, before the
  filter, so a level of another type fails to compile there.
- **The bounds:** each call adds `CanFilterLog<L>` and then
  `for<'__log> CanLogWithContext<L, LogEvent<'__log>>` with a receiver or
  `for<'__log> CanLog<L, LogEvent<'__log>>` without one, so a level used several times adds its
  bounds once. The binder `'__log` follows the convention for generated
  names, as `#[handle_error]`'s `'__message` does.

The visitor, `LogHandlingVisitor`, makes these choices:

- **Order:** it rewrites the magic macros inside a call's level, fields, and message before the call,
  so their bounds come first.
- **Bounds:** it collects them in a `Vec` without duplicates, in the order of the calls that need
  them, so the `where` clause is the same on every run.
- **Bare names only:** a macro named by a path, such as `log::info!` or `crate::log_info!`, stays as
  written, so the `log` and `tracing` macros keep their meaning in a `#[handle_log]` function.
- **Nested items:** its `visit_item_mut` does nothing, so a nested item, which has its own `Self`,
  keeps its magic macros. Closures and `async` blocks share the function's `Self` and `self`, so the
  visitor rewrites the magic macros inside them.
- **Statement macros:** a magic macro in statement position parses as a statement macro, and
  `visit_stmt_mut` turns it into an expression first.
- **Macro bodies:** `visit_macro_mut` looks for a bare magic name before a `!` at any depth of
  another macro's tokens. A body without one stays as written. A body with one is parsed as
  comma-separated expressions, rewritten, and re-emitted, and a body that does not parse, such as
  `vec![log_info!("m"); 2]`, is rejected on the magic name.
- **Errors:** it combines every rejection with `syn::Error::combine` and keeps walking, so the
  compiler reports each malformed call at once.

## Spans

`override_synthesized_span_deep` moves every synthesized token of the block, at every depth, onto the
magic macro's `!`, and each bound's synthesized tokens onto the `!` of the first call that needs it,
so the compiler's note "unsatisfied trait bound introduced here" points at that call. The user's own
tokens, the fields, the level expression, and the message, keep their spans. The `!` is a token no
name resolves to, as the helper's precondition requires.

## What the host injects

Each host runs the `#[handle_log]` pass before the `#[handle_error]` pass, whichever order the
attributes are written in. A magic method inside a log call's field or message is then part of an
ordinary expression of the rewritten block, where `#[handle_error]` rewrites it; the other order
would leave it in the unparsed body of a magic macro, which `#[handle_error]` rejects.

`#[cgp_fn]` lowers the attribute in `ItemCgpFn::preprocess`, after the implicit arguments' bindings
are prepended to the body:

- **The body:** `desugar_log_handlers` desugars the function's body with `QualifiedSelf::SelfType`
  and its receiver, and `PreprocessedItemCgpFn` keeps the bounds in `log_bounds`.
- **The impl:** `to_item_impl` joins those bounds into one `Self:` predicate, when there are any,
  placed after the `#[handle_error]` predicate and before the implicit-argument bounds.

`#[cgp_impl]` lowers the attribute in `ItemCgpImpl::lower`, after the implicit-argument and `#[uses]`
bounds and before the `#[use_type]` transform and the provider rewrite:

- **The bodies:** `desugar_impl_items` desugars each method with its own receiver, under the
  `QualifiedSelf` that `ItemCgpImpl::qualified_self` reads from the header.
- **The impl:** the bounds of all methods, each once, form one `Self:` predicate, when there are any,
  placed after the `#[handle_error]` predicate; `ReplaceSelfTypeVisitor` rewrites it to the context
  with the rest of the `where` clause, and `#[cgp_provider]` copies it to the `IsProviderFor` impl.

## Tests

The unit tests drive `LogMacroArgs::parse`, `desugar_log_handlers`, and the hosts directly, and
compare their output with values written from the grammar and the expansion table as token text:

- [log_handling_desugar/parsing.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/log_handling_desugar/parsing.rs)
  checks each field form in order, a call without fields, the target, a field named `target`, the
  level of `log_any_level!`, a `;` inside a string literal, a closure, and a block, raw keys, a key
  repeated across field forms and across a raw and a plain identifier, and each malformed call with
  its message.
- [log_handling_desugar/expansion.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/log_handling_desugar/expansion.rs)
  checks every static-level macro with one field of each kind, and `log_any_level!` with a target and
  without fields, with and without a receiver, under `QualifiedSelf::SelfType` and a
  `QualifiedSelf::Type` context.
- [log_handling_desugar/bounds.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/log_handling_desugar/bounds.rs)
  checks that the bounds follow the calls once per level, and that a magic macro inside another's
  field is rewritten with its bounds first.
- [log_handling_desugar/scope.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/log_handling_desugar/scope.rs)
  checks that a nested item and path macros stay as written, that closures and `async` blocks are
  rewritten, and that a macro body is rewritten only when it holds a bare magic macro, which neither a
  name without `!` nor a path-qualified macro is.
- [log_handling_desugar/two_attributes.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/log_handling_desugar/two_attributes.rs)
  checks that `#[cgp_fn]` and `#[cgp_impl]` give the same expansion for both orders of
  `#[handle_log]` and `#[handle_error]`, with a magic method in a log field rewritten.
- [parser_rejections/handle_log.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/parser_rejections/handle_log.rs)
  pins the rejections through the hosts: a malformed call, a magic macro in a macro body that does
  not parse, every rejection of a body and of a provider's methods, a second `#[handle_log]` and one
  with arguments, and the attribute on each trait macro.

The integration tests run `#[handle_log]` functions and a provider through a recording logger in the
`logging` target of `cgp-tests`:

- [logging/magic_macros.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/logging/magic_macros.rs)
  checks that a recorded call carries its site, line, message, and typed fields after the context's
  common fields, that a call whose filter is wired to `IgnoreLog` evaluates neither its field nor
  its format argument, that a `log_any_level!` call reaches the logger wired for `AnyLogLevel` with
  its level evaluated once, that a function without a receiver logs through `CanLog`, that an
  `async fn` awaits in its fields and message with a `Send` future, that a `?` in a field returns
  its error from the function before the logger runs, and that a field of a `&mut self` method may
  mutate the context.
- [logging/call_site_shared_by_contexts.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/logging/call_site_shared_by_contexts.rs)
  runs one call site on two contexts, which share the site's `static LogSite`, and checks that each
  record carries its own context's common fields.
- [logging/log_without_context.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/logging/log_without_context.rs)
  runs a call with a receiver through `LogWithoutContext` to a context's `Logger`, with the loggers
  wired by their bare keys and, inside `DefaultNamespace`, by each key's path.
- [logging/raised_errors.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/logging/raised_errors.rs)
  runs a higher-order error raiser that logs what its inner raiser raises: an `ErrorRaiser` that
  logs through `CanLog`, and an `ErrorRaiserWithContext` that logs through `CanLogWithContext` into
  the calling context, each checking the raised error and the one ERROR call.
- [logging/namespace_wiring.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/logging/namespace_wiring.rs)
  runs calls with and without a receiver in contexts that join `DefaultNamespace`, wired by each
  role's path, by a whole-path logger beside a filter that drops TRACE, and by one aggregate
  provider.
- [logging/provider_methods.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/logging/provider_methods.rs)
  runs a `#[cgp_impl]` provider whose methods log with and without a receiver, each through its
  logger.
- [logging/recording.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/logging/recording.rs)
  holds the recording logger, which records each call, with each field's `LogPrimitive` variant,
  through `log_with_context` into the calling context's `recorded_calls` field, which it reads
  through a `#[cgp_auto_getter]` trait, or through `log` into a thread-local for a call without a
  receiver.

Build checks outside the integration targets cover the expansion:
[cgp-no-std-tests/src/lib.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-no-std-tests/src/lib.rs)
builds a `#[handle_log]` function with a receiver and one without for `x86_64-unknown-none`, with
and without `alloc`. The snapshots are indexed in
[entrypoints/cgp_fn.md](../../entrypoints/cgp_fn.md#snapshots) for `#[cgp_fn]` and
[entrypoints/cgp_impl.md](../../entrypoints/cgp_impl.md#snapshots) for `#[cgp_impl]`.

## Source

- `HandleLogAttribute`, `LogMacroArgs`, `LogMacroLevel`, `LogField`, and `LogFieldKind` are in
  [cgp-macro-core/src/types/attributes/handle_log/](https://github.com/contextgeneric/cgp/tree/main/crates/macros/cgp-macro-core/src/types/attributes/handle_log/).
- `desugar_log_handlers` and `LogHandlingVisitor` are in
  [cgp-macro-core/src/visitors/handle_log.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/visitors/handle_log.rs).
- The hosts' lowering is in `ItemCgpFn::preprocess`, in
  [cgp_fn/item.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/cgp_fn/item.rs),
  and `ItemCgpImpl::lower`, in
  [cgp_impl/item.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/cgp_impl/item.rs);
  the rejection is in `CgpComponentAttributes`, in
  [cgp_component_attributes.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/attributes/cgp_component_attributes.rs).
