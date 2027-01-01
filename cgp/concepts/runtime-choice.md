# Choosing a provider at runtime

A context can take one component's provider from a field, so a configuration file or a test decides
which implementation runs. Every other component keeps the provider that its wiring names.

## A choice that wiring cannot make

Wiring names a provider while the program is compiled, and a configuration file is read after that.
A service that notifies its operators by email or by Slack, as each installation sets it up, has
this problem. The component and its two providers are ordinary CGP:

```rust
#[cgp_component(Notifier)]
#[derive_dyn]
#[use_type(HasErrorType.Error)]
pub trait CanNotify {
    fn notify(&self, recipient: &str, message: &str) -> Result<String, Error>;
}

#[cgp_impl(new NotifyByEmail)]
#[handle_error]
impl Notifier {
    fn notify(
        &self,
        #[implicit] smtp_relay: &str,
        recipient: &str,
        message: &str,
    ) -> Result<String, Error> {
        if !recipient.contains('@') {
            return Err(raise_error!("`{recipient}` is not an email address"));
        }

        Ok(format!("email via {smtp_relay} to {recipient}: {message}"))
    }
}

#[cgp_impl(new NotifyBySlack)]
#[use_type(HasErrorType.Error)]
impl Notifier {
    fn notify(
        &self,
        #[implicit] slack_channel: &str,
        recipient: &str,
        message: &str,
    ) -> Result<String, Error> {
        Ok(format!("slack in {slack_channel} to @{recipient}: {message}"))
    }
}
```

Without the attribute `#[derive_dyn]`, each choice needs a context type of its own:

```rust
#[derive(HasField)]
pub struct EmailApp {
    pub smtp_relay: String,
}

delegate_components! {
    EmailApp {
        namespace DefaultNamespace;

        @cgp.core.error: UseAnyhowError,
        NotifierComponent: NotifyByEmail,
    }
}

// `SlackApp` has a `slack_channel`, and wires `NotifyBySlack`.
```

This arrangement suits a service whose channel is fixed when it is built. Each application has only
the settings that it uses, and every call is direct. A service that reads the channel from a file
has to match on the name once, and start the rest of the program with a different type in each arm.
A second choice multiplies the types: two notifiers and two storage services make four contexts.

The contexts here are **environmental contexts**, and the component is **self-targeted**.

## One context for every choice

[`#[derive_dyn]`](../reference/attributes/derive_dyn.md) lets one context type serve both channels.
It generates `DynNotifier<Context>`, a trait for trait objects. The context stores the chosen
notifier in a field, and wires the component to
[`UseDyn`](../reference/providers/use_dyn.md) over that field:

```rust
use std::sync::Arc;

use cgp::core::component::{AsDyn, UseDyn};

#[derive(HasField)]
pub struct App {
    pub smtp_relay: String,
    pub slack_channel: String,
    pub notifier: Arc<dyn DynNotifier<App> + Send + Sync>,
}

delegate_components! {
    App {
        namespace DefaultNamespace;

        @cgp.core.error: UseAnyhowError,
        NotifierComponent: UseDyn<Symbol!("notifier")>,
    }
}

pub fn notifier_from_config(kind: &str) -> Option<Arc<dyn DynNotifier<App> + Send + Sync>> {
    match kind {
        "email" => Some(Arc::new(AsDyn::<NotifyByEmail>::new())),
        "slack" => Some(Arc::new(AsDyn::<NotifyBySlack>::new())),
        _ => None,
    }
}
```

The match on the name remains, and it now returns a value instead of starting a program. Code that
uses the component does not change. This function runs on `EmailApp`, on `SlackApp`, and on `App`:

```rust
#[cgp_fn]
#[uses(CanNotify)]
#[use_type(HasErrorType.Error)]
fn announce_release(&self, recipient: &str, version: &str) -> Result<String, Error> {
    self.notify(recipient, &format!("version {version} is out"))
}
```

A new value in the field changes the provider of later calls, so a service can also switch its
channel when it reads its configuration again.

## A provider as a value

A provider is normally only a name. `NotifyByEmail` is a type without data that stands in a wiring
table, and the compiler finds its code from there. The running program never constructs it, and its
methods take the context in place of a `self`. A field needs a value, and a trait object needs
methods with a `self`, so a provider alone can fill neither.

[`AsDyn<NotifyByEmail>`](../reference/providers/as_dyn.md) is that value. Its methods take a
`&self`, which holds nothing, and the context beside it, and they call the provider with the
context. `UseDyn` does the reverse: it is a provider that reads the field and calls the value.
Together they lead a call from the wiring to a value and back to a provider.

Only the step to the value happens at runtime. The provider behind it resolves its own dependencies
against the concrete context at compile time, as in any wiring. `NotifyByEmail` reads `smtp_relay`
from `App`, and raises its error through the error type and the raiser that `App` wires. With a
plain field of type `Box<dyn Notify>`, each implementation instead holds its own settings or gets
them as arguments, and the trait fixes one error type for all of them.

A value does not have to come from a provider. A type of the program's own can implement
`DynNotifier` and hold state, which a provider cannot. A test uses this to record what was sent:

```rust
#[derive(Default)]
pub struct RecordingNotifier {
    pub sent: Mutex<Vec<String>>,
}

impl<Context: HasErrorType> DynNotifier<Context> for RecordingNotifier {
    fn notify(
        &self,
        _context: &Context,
        recipient: &str,
        message: &str,
    ) -> Result<String, Context::Error> {
        self.sent.lock().unwrap().push(format!("{recipient}: {message}"));
        Ok("recorded".to_owned())
    }
}
```

## What the checks cover

The wiring no longer names the providers, so a context has two checks:

```rust
check_components! {
    App {
        NotifierComponent,
    }
}

check_components! {
    #[check_trait(CheckSelectableNotifiers)]
    #[check_providers(NotifyByEmail, NotifyBySlack)]
    App {
        NotifierComponent,
    }
}
```

- **The check of the entry** verifies that `App` has a field `notifier`, and that it holds a
  `DynNotifier<App>`.
- **The check of the providers** verifies that `App` satisfies each provider that the configuration
  can name. When `App` lacks `slack_channel`, the error points at `NotifyBySlack` and leads with the
  field.

The program does not compile without the second condition either, since
`Arc::new(AsDyn::<NotifyBySlack>::new())` converts to the trait object only for a context that
`NotifyBySlack` accepts. The error there is harder to read, so the check is worth its lines.

## The limits of a runtime choice

- **The choice is among the providers that the program was built with.** `notifier_from_config`
  names each one. Loading an implementation that the program does not know still needs `dyn Trait`
  and a way to load code.
- **The context satisfies every provider that it may hold.** `App` has the settings of both
  channels, also in an installation that uses one.
- **Each call of the component goes through a vtable,** as a call of any `dyn Trait` does. The calls
  that the provider makes, and those of the other components, stay direct.
- **The component has to fit a trait object.** Its methods take `&self`, and have neither type
  parameters nor `impl Trait`. An `async fn` needs the `async-trait` crate, as
  [the reference](../reference/attributes/derive_dyn.md#async-methods) describes.

## Choosing between the two

Name the provider in the wiring when each program has one provider. A test with a context of its own
is such a program. Use `#[derive_dyn]` when the same program has to run with either. The attribute
adds to a component and changes none of its providers, so a component can start with the first form
and take the second later. One context can also fix a component to a provider while another wires it
to `UseDyn`.

A choice by a value's type is another question, which the [`open`
statement](../reference/macros/delegate_components.md) answers at compile time. A choice by an
enum's variant belongs to [dispatching](dispatching.md). The [modularity
hierarchy](modularity-hierarchy.md#a-provider-chosen-at-runtime) places the three, and the
[configured notifier](../../examples/configured-notifier.md) is this program in a crate with its
tests.
