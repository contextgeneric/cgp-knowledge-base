# `#[handle_log]`

`#[handle_log]` lets a [`#[cgp_fn]`](../macros/cgp_fn.md) function, a
[`#[cgp_impl]`](../macros/cgp_impl.md) provider, or a [`#[cgp_module]`](../macros/cgp_module.md)
log through *magic macros*, `log_trace!` to `log_error!` and `log_any_level!`, which the macro
rewrites into a [`CanFilterLog`](../components/can_log.md) check and a call of
[`CanLogWithContext` or `CanLog`](../components/can_log.md), adding the bounds those calls need.

## Purpose

`#[handle_log]` removes the code a log call through the logging components otherwise repeats.
Without it, each call declares its [`LogSite`](../types/log_event.md) and its field keys, asks
`log_enabled`, builds a `LogEvent`, and the function lists a filter bound and a logger bound for each
level it uses, as the [`CanLog` example](../components/can_log.md#examples) does by hand.
With it, the function writes one macro call per log line, and the macro supplies the rest.

A *magic macro* only looks like a macro call: the enclosing macro rewrites it before the compiler
sees it, as [`#[handle_error]`](handle_error.md) rewrites its magic methods. Each macro names its
level, so a call never names a level type:

- **`log_trace!(…)` to `log_error!(…)`** log at [`LevelTrace` to `LevelError`](../types/log_levels.md).
- **`log_any_level!(level, …)`** logs at a level chosen at runtime, which must be an
  [`AnyLogLevel`](../types/log_levels.md).

A call's fields and message run only when the context's filter for the level answers `true`, so a
level whose filter is wired to [`IgnoreLog`](../providers/log_providers.md) skips the call's field
expressions and format arguments. [Removing a level](../components/can_log.md#removing-a-level) says
what such a call still costs. A call in a function with a receiver logs through
`CanLogWithContext::log_with_context` on the context, which gives the logger the context and so its
[common fields](../components/has_common_log_fields.md), and a call without one logs through
`CanLog::log`. Both pass the same `LogEvent`. A context whose logger implements only `Logger` serves
the calls with a receiver by wiring [`LogWithoutContext`](../providers/log_providers.md), which
hands them to its `CanLog`.

## Syntax

`#[handle_log]` is written bare beneath `#[cgp_fn]`, `#[cgp_impl]`, or `#[cgp_module]`, and the
magic macros take an optional target, the fields ended by a `;`, and the format string and its
arguments:

```rust
#[cgp_fn]
#[handle_log]
pub fn serve(&self, #[implicit] name: &str, port: u16) {
    log_debug!(summary = expensive_summary(); "starting {name}");
    log_info!(target: "app::server", port = port, %name; "listening on {port}");
}
```

> **Warning:** An attribute on a magic macro is ignored, a `#[cfg]` included. `#[cfg(debug_assertions)] log_debug!("…");` also logs in a release build, and nothing reports it. Wire the level's filter to `IgnoreLog`, or put the attribute on a block around the call, as [Known limitations](#known-limitations) shows.

Each part of a call has these rules:

- **Target:** an optional `target: "…",` comes first and names the call's target, which defaults to
  the module path. It must be a string literal.
- **Level:** `log_any_level!` takes its level next, followed by a `,`. The macro binds it as an
  `AnyLogLevel` once, before the filter, so a level of another type fails to compile there.
- **Fields:** each field is `key = value`, `key = %value`, or `key = ?value`, which record the value
  through its own [`LogValue`](../traits/log_value.md) impl, through `Display`, or through `Debug`,
  or `%key` and `?key`, which record the variable named `key`. A `;` ends the fields, and a call
  without fields omits it. A key may be a raw identifier, as `r#type`, which is recorded as `type`.
  Each value is recorded by reference, so a field such as `name = self.name` borrows the context's
  field rather than moving it. A concrete error type has no `LogValue` impl:
  `e = &e as &(dyn Error + 'static)` records it as [an error with its
  sources](../traits/log_value.md#recording-an-error), and `%e` its text alone.
- **Message:** a format string and its arguments, as `format!` takes them, inline captures such as
  `{name}` included.

The fields and the message run inside the function's own body, so an `.await` or a `?` among them
behaves as it does anywhere else in the function: an `async fn` may await in a field, and a `?` that
fails returns from the function before the call is logged.

The fields come first and end with a `;`, as in `log`'s macros, and the `%` and `?` shorthands are
`tracing`'s. A bare `key` without `=` is rejected, rather than read as `key = key` as `tracing` reads
it.

Each field takes its own key, and a call that repeats a key in any field form, as `%name, name = 1`
does, is rejected at compile time. `tracing`, `log`, and `slog` accept such a call instead and pass
both values to the backend. The check covers the call's own fields only. The context's common
fields come from its wiring, which the macro cannot see.

`#[handle_log]` is accepted on `#[cgp_fn]` and `#[cgp_impl]`, and on
[`#[cgp_module]`](../macros/cgp_module.md) at the module level, where it rewrites every function and
joins their bounds on both impls; it takes no arguments, and may appear once. On a `#[cgp_impl]`
block it applies to every method, with or without a receiver. The trait macros, `#[cgp_component]`,
`#[cgp_type]`, `#[cgp_getter]`, and `#[cgp_auto_getter]`, reject it with a message on the attribute,
since a trait definition lacks a body to rewrite.

A function may carry `#[handle_error]` as well, in either order. The log calls are rewritten first,
so a magic method inside a field or the message, such as `parsed = input.wrap_error("…")?`, is
rewritten too.

The rewrite changes every magic macro in the function's body, including those inside closures,
`async` blocks, another magic macro's fields or message, and a macro call whose body parses as
comma-separated expressions, such as `vec![…]`. It does not change these:

- **Nested items:** a nested `fn`, `impl`, or other item has its own `Self` and `self`, so its magic
  macros stay as written.
- **Path macros:** a macro named by a path, such as `log::info!`, `tracing::info!`, or
  `crate::log_info!`, is not a magic macro, so the logging libraries' own macros keep their meaning.

The macro rejects a call it cannot rewrite, with a message on the offending token. It reports
every such call in the function, or in every method of a `#[cgp_impl]` block, at once. In a
`#[cgp_module]`, it reports those of one function at a time. A malformed call hides those inside
its own arguments:

- a field without `=`, a bare `key` included, a field that repeats an earlier field's key, or a
  field list that is empty before its `;`;
- a missing message, or one that does not start with a string literal;
- a target that is not a string literal;
- a `log_any_level!` call without a level, or without a message after it;
- a magic macro inside a macro call whose body does not parse as expressions, such as
  `vec![log_info!("m"); 2]`;
- arguments on the attribute, or a second `#[handle_log]` on the function or the block.

## Syntax Grammar

The attribute takes no arguments. The magic macros' arguments follow this grammar, where
`log_trace!` to `log_error!` take `LogArgs` and `log_any_level!` takes `LogAnyLevelArgs`:

```ebnf
LogArgs -> LogTarget? LogFields? LogMessage
LogAnyLevelArgs -> LogTarget? Expression `,` LogFields? LogMessage
LogTarget -> `target` `:` STRING_LITERAL `,`
LogFields -> LogField ( `,` LogField )* `,`? `;`
LogField -> IDENTIFIER `=` LogSigil? Expression | LogSigil IDENTIFIER
LogSigil -> `%` | `?`
LogMessage -> STRING_LITERAL ( `,` Expression )* `,`?
```

The parser splits a call's tokens once, at the first `;` outside any group, so a `;` inside a block,
a closure, or a string literal stays in its field or argument. A `LogMessage` argument may be a named
argument, as `format!` takes it, which parses as an assignment `Expression`. The grammar admits a
`LogFields` that repeats a key, but the parser rejects such a call, as the rejections above list.

## Expansion

Each magic macro expands to a block that declares the call's site and keys, asks the filter, and
only then evaluates the fields and the message and calls the logger with a `LogEvent`. `L` is the
level type the macro names, `AnyLogLevel` for `log_any_level!`:

| Written | Level value | Logger call | Bounds on `Self` |
| --- | --- | --- | --- |
| `log_trace!(…)` to `log_error!(…)`, with a receiver | the level type's unit value | `CanLogWithContext::log_with_context` on the borrowed context | `CanFilterLog<L> + for<'__log> CanLogWithContext<L, LogEvent<'__log>>` |
| the same, without a receiver | the level type's unit value | `CanLog::log` | `CanFilterLog<L> + for<'__log> CanLog<L, LogEvent<'__log>>` |
| `log_any_level!(level, …)` | `level`, bound once as an `AnyLogLevel` | by the receiver, as above | the same, with `L` = `AnyLogLevel` |

Given the `serve` function above, the macro generates the trait `Serve` and this impl, whose `where`
clause holds one filter and one logger bound per level, in the order of the calls, before the
implicit argument's `HasField` bound:

```rust
impl<__Context__> Serve for __Context__
where
    Self: CanFilterLog<LevelDebug>
        + for<'__log> CanLogWithContext<LevelDebug, LogEvent<'__log>>
        + CanFilterLog<LevelInfo>
        + for<'__log> CanLogWithContext<LevelInfo, LogEvent<'__log>>,
    Self: HasField<Symbol!("name"), Value: AsRef<str>>,
{
    fn serve(&self, port: u16) {
        let name: &str = AsRef::as_ref(self.get_field(PhantomData::<Symbol!("name")>));
        {
            static __CGP_LOG_SITE: LogSite =
                LogSite::new(module_path!(), module_path!(), file!(), line!());
            const __CGP_LOG_KEYS: &[&str; 1] = &["summary"];
            if <Self as CanFilterLog<LevelDebug>>::log_enabled(
                &LevelDebug,
                &__CGP_LOG_SITE,
                __CGP_LOG_KEYS,
            ) {
                let __cgp_log_value_0 = &(expensive_summary());
                <Self as CanLogWithContext<LevelDebug, LogEvent<'_>>>::log_with_context(
                    Borrow::<Self>::borrow(&self),
                    LevelDebug,
                    LogEvent {
                        site: &__CGP_LOG_SITE,
                        message: format_args!("starting {name}"),
                        fields: LogFields::new(
                            __CGP_LOG_KEYS,
                            &[__cgp_log_value_0 as &dyn LogValue],
                        ),
                    },
                );
            }
        };
        {
            static __CGP_LOG_SITE: LogSite =
                LogSite::new("app::server", module_path!(), file!(), line!());
            const __CGP_LOG_KEYS: &[&str; 2] = &["port", "name"];
            if <Self as CanFilterLog<LevelInfo>>::log_enabled(
                &LevelInfo,
                &__CGP_LOG_SITE,
                __CGP_LOG_KEYS,
            ) {
                let __cgp_log_value_0 = &(port);
                let __cgp_log_value_1 = &(name);
                // The same `log_with_context` call at `LevelInfo`, with the fields
                // `&[__cgp_log_value_0 as &dyn LogValue, &LogDisplay(__cgp_log_value_1) as &dyn LogValue]`.
            }
        };
    }
}
```

The real expansion names every CGP item through `::cgp::macro_prelude` and every standard one
through `::core`, so it compiles without the prelude in scope. A `%` field is recorded as
`&LogDisplay(value)` and a `?` field as `&LogDebug(value)`. `log_any_level!` adds
`let __cgp_log_level: AnyLogLevel = level;` before the `if` and passes `&__cgp_log_level` to the
filter and `__cgp_log_level` to the logger.

These parts of the expansion matter to a caller:

- **The site:** the `static LogSite` uses none of the function's generic parameters, so Rust accepts
  it inside the generic impl, and every context that calls the function shares it. Its line is the
  line of the magic macro.
- **The context:** `Borrow::<Self>::borrow(&self)` borrows the context that `log_with_context`
  receives, for every receiver form that implements `Borrow<Self>`, as in `#[handle_error]`'s
  messages. [Known issues](#known-issues) has the receivers that do not.
- **Missing bounds at a call site:** each bound carries the span of the `!` of the first call that
  needs it, so the compiler's note "unsatisfied trait bound introduced here" points at that call
  when a context lacks the wiring for a level.

**In a `#[cgp_impl]` provider**, the expansion names the provider's context type where the
`#[cgp_fn]` expansion names `Self`: the type after `for`, or the `__Context__` the macro inserts when
the header omits `for`. The bounds appear on the provider impl and its `IsProviderFor` impl alike.
The `#[cgp_fn]` impl's `where` clause places them after `#[handle_error]`'s predicate, as
[`#[cgp_fn]`](../macros/cgp_fn.md#expansion) records.

## Examples

`App`, an environmental context, records INFO calls through `RecordLog`, a provider of
`LoggerWithContext` it defines, and drops DEBUG calls through `IgnoreLog`. `RecordLog` writes each
line into the calling context's `log_lines` field, which it reads through the `HasLogLines` getter:

```rust
use core::cell::RefCell;
use core::fmt::Debug;

use cgp::core::log::{
    IgnoreLog, LevelDebug, LevelInfo, LoggerWithContext, LoggerWithContextComponent,
};
use cgp::core::log::{EnableLog, LogFilterComponent};
use cgp::prelude::*;

#[cgp_auto_getter]
pub trait HasLogLines {
    fn log_lines(&self) -> &RefCell<Vec<String>>;
}

#[cgp_impl(new RecordLog)]
#[uses(HasLogLines)]
impl<'a, Level: Debug> LoggerWithContext<Level, LogEvent<'a>> {
    fn log_with_context(&self, level: Level, event: LogEvent<'a>) {
        let mut line = format!("{level:?} {}: {}", event.site.target, event.message);
        for (key, value) in event.fields.keys().iter().zip(event.fields.values()) {
            line.push_str(&format!(" {key}={value}"));
        }
        self.log_lines().borrow_mut().push(line);
    }
}

#[derive(HasField)]
pub struct App {
    pub name: String,
    pub log_lines: RefCell<Vec<String>>,
}

delegate_components! {
    App {
        open { LoggerWithContextComponent, LogFilterComponent };

        @[LogFilterComponent, LoggerWithContextComponent].LevelDebug: IgnoreLog,
        @LogFilterComponent.LevelInfo: EnableLog,
        @LoggerWithContextComponent.LevelInfo: RecordLog,
    }
}

fn expensive_summary() -> String {
    println!("summarizing");
    "summary".to_owned()
}

#[cgp_fn]
#[handle_log]
pub fn serve(&self, #[implicit] name: &str, port: u16) {
    log_debug!(summary = expensive_summary(); "starting {name}");
    log_info!(target: "app::server", port = port, %name; "listening on {port}");
}
```

The `summary` field's value is a `String`, whose `LogValue` impl needs `cgp`'s `alloc` feature, so
the example builds with `cgp = { version = "0.9", features = ["alloc"] }`.

`serve(8080)` on an `App` named `"api"` adds
`LevelInfo app::server: listening on 8080 port=8080 name=api` to its `log_lines` and never prints
`summarizing`, because the DEBUG filter answers `false` before the call evaluates its field. The
[payment import](../../../examples/payment-import.md) logs from a module, through `tracing` in its
application and into a list in its tests.

## Known issues

- **Some receivers cannot lend the context.** Severity: low. Confidence: confirmed. A magic macro
  under `self: Pin<&mut Self>` or `self: &Arc<Self>` fails with `E0277` on its `!`, for the reason
  that [`#[handle_error]`](handle_error.md#known-issues) gives. Until that is fixed, move the log
  call into a function with `&self`. The pinned function can call it, since Rust dereferences the
  receiver there.
- **A magic macro in a fragment of a `macro_rules!` macro does not find `self`.** Severity:
  medium. Confidence: confirmed. It fails with an `E0424` on its `!` when the macro that takes the
  fragment writes a function with a receiver, for the reason that
  [`#[handle_error]`](handle_error.md#known-issues) gives. Until that is fixed, let the macro
  write the log call, and pass it the values.

## Known limitations

A magic macro shares these limitations with a [magic method](handle_error.md#known-limitations),
whose document gives the reasons:

- **The message and the target are string literals.** `log_info!(concat!("a", "b"))` is refused, and
  so is a constant as the target. A `macro_rules!` macro that passes either one on takes it as
  `$message:tt`, because a `$message:literal` arrives as a group and is refused too.
- **A magic macro is known by its name alone.** In a `#[handle_log]` function, a bare `log_info!`
  never calls a `macro_rules!` macro of that name, except in a nested item.
- **A call that moves the context has none left to pass.** In a function that takes `self` by value,
  a field that moves `self` fails with ``E0382 borrow of moved value: `self` ``, and a message
  argument that does fails with `E0505`. Compute the value from a reference.
- **A message argument cannot borrow the context mutably.** In a `&mut self` function,
  `log_info!("next {}", self.advance_id())` fails with `E0502`. The fields run before the context is
  borrowed, so `log_info!(id = self.advance_id(); "next")` works, and so does a `let` before the
  call.
- **An attribute directly on a magic macro has no effect.** The first call below logs without the
  feature, and a block keeps its attribute:

  ```rust
  #[cfg(feature = "trace-state")]
  log_debug!("state {state:?}"); // logs in every configuration

  #[cfg(feature = "trace-state")]
  {
      log_debug!("state {state:?}"); // removed without the feature
  }
  ```

  The bounds of a removed call stay on the impl, so the context still wires the filter and the
  logger for its level. To leave out a level, wire its filter to
  [`IgnoreLog`](../providers/log_providers.md) in place of a `#[cfg]`.
