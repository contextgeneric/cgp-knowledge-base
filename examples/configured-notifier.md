# Configured notifier

A service sends notifications by email or by Slack, as its operators choose in a configuration file.
Its tests use a notifier that records what it was asked to send. The program fits any operation
whose implementation is chosen when the program starts or while it runs.

The contexts are **environmental contexts** and the component is **self-targeted**: `EmailApp`,
`SlackApp`, and `App` stand for the service, and sending a notification is something that the
service does. See the [modularity hierarchy](../cgp/concepts/modularity-hierarchy.md).

## The program

The crate [`notifier`](https://github.com/contextgeneric/cgp-examples/tree/main/notifier) holds the
program. `cargo test -p cgp-example-notifier` sends through both channels, chooses each by its name,
and reads what the recording notifier received. No message leaves the machine: each provider returns
the line that describes it.

## What it demonstrates

1. **Two providers with their own needs.**
   [`NotifyByEmail`](https://github.com/contextgeneric/cgp-examples/blob/main/notifier/src/providers/email.rs)
   reads the relay and raises a message with
   [`#[handle_error]`](../cgp/reference/attributes/handle_error.md).
   [`NotifyBySlack`](https://github.com/contextgeneric/cgp-examples/blob/main/notifier/src/providers/slack.rs)
   reads the channel and raises none. Each application wires `anyhow` in one entry, through
   [`cgp-error-anyhow`](../projects/error/cgp-error-anyhow/README.md), and neither provider names
   it.
2. **One application for each choice.** `EmailApp` and `SlackApp` fix the provider when the program
   is built, and each call is a direct one. The choice of a channel is then a choice of a type. A
   program that reads the channel from a file has to match on it once, and run a copy of its code
   for each arm.
3. **One application for both.** [`#[derive_dyn]`](../cgp/reference/attributes/derive_dyn.md) on the
   component generates `DynNotifier<Context>`, a trait for trait objects.
   [`App`](https://github.com/contextgeneric/cgp-examples/blob/main/notifier/src/contexts/app.rs)
   has the settings of both channels, and a field with the notifier in use. Its entry is
   [`UseDyn`](../cgp/reference/providers/use_dyn.md) over that field. The providers stay as they
   are, and [`AsDyn`](../cgp/reference/providers/as_dyn.md) turns each into a value.
4. **A check for what the field may hold.** The check of the entry covers the field and its type. It
   says nothing on the providers that the configuration can name. A second check with
   [`#[check_providers]`](../cgp/reference/macros/check_components.md) names both, so a setting that
   `App` lacks is reported there.
5. **A notifier with state.** A provider is only a type-level name. The
   [recorder of the test](https://github.com/contextgeneric/cgp-examples/blob/main/notifier/tests/recording.rs)
   needs a list, so it implements `DynNotifier` itself, for every context.

A new value in the field changes the notifier of later calls, as when the service reads its
configuration again.

The [runs of the crate](../projects/cgp-examples/notifier.md), and the error after a change of its
wiring, are recorded apart.
