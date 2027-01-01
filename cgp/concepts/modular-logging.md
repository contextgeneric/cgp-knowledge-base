# Modular logging

Code can log without naming a logging library. A function calls `log_info!`, and the context's
wiring decides which library records the call, which levels run at all, and which fields every line
gets.

## A function that logs

A function that calls `tracing::info!` depends on `tracing`, and so does every program that uses it.
[`#[handle_log]`](../reference/attributes/handle_log.md) gives a function macros that read the same
and name no library:

```rust
#[cgp_fn]
#[handle_error]
#[handle_log]
fn parse_port(&self, raw: &str) -> Result<u16, Error> {
    log_debug!("parsing {raw:?}");

    let port = raw
        .parse::<u16>()
        .raise_and_wrap_error::<ParseIntError>("invalid port {raw:?}")?;

    log_info!(port = port; "parsed the port");
    Ok(port)
}
```

An application names its library once, in its wiring. This one uses `tracing`, with `anyhow` for its
errors:

```rust
pub struct Server;

delegate_components! {
    Server {
        namespace DefaultNamespace;

        @cgp.core.error: UseAnyhowError,
        @cgp.core.log: LogToTracingComponents,
    }
}
```

The application sets up its subscriber in `main`, as any program with `tracing` does.
`Server.parse_port("8080")` then records two events, which `tracing-subscriber` prints with the name
of the crate as their target:

```text
DEBUG modular_logging: parsing "8080"
 INFO modular_logging: parsed the port port=8080
```

`Server` is an **environmental context**, and so are the others here.

## Another library for the same function

A second application sends the same calls to another library by another entry. `parse_port` does not
change:

```rust
pub struct Cli;

delegate_components! {
    Cli {
        namespace DefaultNamespace;

        @cgp.core.error: UseEyreError,
        @cgp.core.log: LogToLogComponents,
    }
}
```

`Cli.parse_port("8080")` reaches the logger of the `log` crate, here `env_logger` with its feature
`kv`:

```text
[DEBUG modular_logging] parsing "8080"
[INFO  modular_logging] parsed the port port=8080
```

`tracing` and `log` already let an application choose where its events go, through a subscriber or a
logger. The code that logs still depends on one of them, and the choice is usually made once for the
whole program. With CGP, the function depends on neither, and each context chooses for itself.

The libraries are connected by crates of their own, the [logging
backends](../../projects/log/README.md): `cgp-log-tracing`, `cgp-log-log`, and `cgp-log-slog`.

## The level as a type

Each macro names its level as a type, such as [`LevelDebug`](../reference/types/log_levels.md) for
`log_debug!`. Wiring looks up providers by type, so a context can treat each level differently. This
one leaves out the two lowest:

```rust
pub struct QuietServer;

delegate_components! {
    QuietServer {
        namespace DefaultNamespace;

        @cgp.core.error: UseAnyhowError,
        @cgp.core.log.logger: LogToTracing,
        @cgp.core.log.fields: NoCommonLogFields,
        @cgp.core.log.filter.LogFilterComponent.[LevelTrace, LevelDebug]: IgnoreLog,
        @cgp.core.log.filter.LogFilterComponent.[LevelInfo, LevelWarn, LevelError]: LogToTracing,
    }
}
```

`QuietServer.parse_port("8080")` records the INFO event alone, also under a subscriber that asks for
DEBUG. The decision belongs to one context, while the Cargo features of `log` and `tracing` that
remove a level act on a whole build.

`log_any_level!` takes a level that is a value, such as one read from a file, and its level type is
`AnyLogLevel`. A context whose functions use it wires that type beside the five, which `QuietServer`
leaves out. The wiring cannot tell these calls apart by their level, so the backend filters them
while the program runs.

## The filter and the logger

Two components serve each log call:

- **The filter** says whether the call is wanted.
  [`CanFilterLog`](../reference/components/can_log.md) answers before the call computes anything.
  After a `false`, neither the fields nor the message of the call is evaluated, so a field with a
  costly value costs nothing at a level that is off.
- **The logger** records the call. `CanLogWithContext` records a call from a function with a
  receiver, and gives the provider the context. `CanLog` records a call from a function without one.

The macro writes the filter's check and the call of the logger, and adds the bounds for both to the
generated impl. They are [impl-side dependencies](impl-side-dependencies.md), so the trait of
`parse_port` does not show that the function logs.

The entry `@cgp.core.log: LogToTracingComponents` serves the filter, both loggers, and the fields of
the next section. A context that decides one of them separately wires the three paths one by one, as
`QuietServer` does, because an entry for the whole path overlaps one beneath it.

## Fields from the context

A line often needs a value that the logging function does not know, such as the ID of the request.
The context adds it to every call, through a provider of
[`HasCommonLogFields`](../reference/components/has_common_log_fields.md):

```rust
#[cgp_impl(new RequestIdFields)]
impl CommonLogFieldsGetter {
    const COMMON_LOG_KEYS: &'static [&'static str] = &["request_id"];

    fn with_common_log_values<R>(
        &self,
        #[implicit] request_id: &u64,
        f: impl FnOnce(&[&dyn LogValue]) -> R,
    ) -> R {
        f(&[request_id])
    }
}

#[derive(HasField)]
pub struct Request {
    pub request_id: u64,
}

delegate_components! {
    Request {
        namespace DefaultNamespace;

        @cgp.core.error: UseAnyhowError,
        @cgp.core.log: LogToTracingComponents<RequestIdFields>,
    }
}
```

`Request { request_id: 7 }.parse_port("8080")` prints the ID on both lines:

```text
DEBUG modular_logging: parsing "8080" request_id=7
 INFO modular_logging: parsed the port request_id=7 port=8080
```

The keys are a constant, because the filter runs without a value of the context, and `tracing` wants
the names of an event's fields before the first event. Only a call from a function with a receiver
gets the fields, since any other call has no context to read.

## A log that a test reads

A test can wire a logger of its own, which writes into a field of its context. It does not need a
global subscriber, so tests that run at the same time do not see each other's lines:

```rust
#[cgp_impl(new RecordLog)]
impl<'a, Level: Debug> LoggerWithContext<Level, LogEvent<'a>> {
    fn log_with_context(
        &self,
        #[implicit] log_lines: &RefCell<Vec<String>>,
        level: Level,
        event: LogEvent<'a>,
    ) {
        log_lines.borrow_mut().push(format!("{level:?} {}", event.message));
    }
}

#[derive(HasField, Default)]
pub struct TestApp {
    pub log_lines: RefCell<Vec<String>>,
}

delegate_components! {
    TestApp {
        namespace DefaultNamespace;

        @cgp.core.error: UseAnyhowError,
        @cgp.core.log.logger: RecordLog,
        @cgp.core.log.filter: EnableLog,
    }
}
```

After `app.parse_port("8080")`, the field holds `LevelDebug parsing "8080"` and
`LevelInfo parsed the port`. `EnableLog` admits every call, which suits a logger that keeps all of
them.

## The limits of the abstraction

- **It covers events, and not spans.** The components record a message with its fields. An
  application that uses `tracing` can open a span itself around a call, and the events inside belong
  to that span.
- **The macros name six levels,** the five level types and `AnyLogLevel`. A program can map a level
  type of its own to one backend, by implementing that backend's level trait, such as
  `AsTracingLevel`. Code then logs at it by calling the components, and not through a macro.
- **A level that is off keeps its bound.** A function that logs at DEBUG asks for a logger at that
  level, also in a context whose filter drops every DEBUG call. Wire the logger for every level, and
  only the filter for each.

Errors follow the same design: [modular error handling](modular-error-handling.md) has the component
for the error type and those that raise and wrap. The [payment
import](../../examples/payment-import.md) uses both in one program, with its batch as the common
field. [Choosing a backend](../../projects/log/guides/choosing-a-backend.md) compares the three
libraries and the forms of the wiring.
