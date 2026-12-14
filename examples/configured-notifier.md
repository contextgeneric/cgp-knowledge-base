# Configured notifier

This example builds a service that sends notifications by email or by Slack, as its operators
choose in a configuration file, and that its tests run with a notifier that records what it was
asked to send. It progresses from a notifier component with two providers, through one context per
choice, to one context that reads its notifier from a field and calls it through a trait object. It
is a template for any operation whose implementation is chosen when the program starts or while it
runs, rather than when it is built.

The contexts here are **environmental contexts** (`EmailApp`, `SlackApp`, and `App` stand for the
service, carrying its settings and its wiring), and the component is **self-targeted**, since
sending a notification is something the service does. That is the shape most CGP code is in; see the
[modularity hierarchy](../cgp/concepts/modularity-hierarchy.md).

The concepts each step demonstrates are documented in full in the reference; this example only notes
which one is in play and links to it:

- components and named providers: [`#[cgp_component]`](../cgp/reference/macros/cgp_component.md) and
  [`#[cgp_impl]`](../cgp/reference/macros/cgp_impl.md), with
  [implicit arguments](../cgp/concepts/implicit-arguments.md)
- the abstract error type: [`#[use_type]`](../cgp/reference/attributes/use_type.md) and
  [`CanRaiseError`](../cgp/reference/components/can_raise_error.md)
- wiring a context: [`delegate_components!`](../cgp/reference/macros/delegate_components.md) and
  [`check_components!`](../cgp/reference/macros/check_components.md)
- choosing a provider at runtime: [`#[derive_dyn]`](../cgp/reference/attributes/derive_dyn.md),
  [`UseDyn`](../cgp/reference/providers/use_dyn.md), and
  [`AsDyn`](../cgp/reference/providers/as_dyn.md)

All snippets assume these imports. `UseDyn` and `AsDyn` are not in the prelude:

```rust
use std::sync::{Arc, Mutex};

use cgp::core::component::{AsDyn, UseDyn};
use cgp::core::error::{ErrorRaiserComponent, ErrorTypeProviderComponent};
use cgp::extra::error::RaiseFrom;
use cgp::prelude::*;
```

## The notifier component

The service sends a notification through one component. Its method returns the context's abstract
error, and returns a receipt, which here is a line describing what was sent:

```rust
#[cgp_component(Notifier)]
#[use_type(HasErrorType.Error)]
pub trait CanNotify {
    fn notify(&self, recipient: &str, message: &str) -> Result<String, Error>;
}
```

Each delivery channel is a provider. Each reads its own setting from the context as an implicit
argument, and the email provider rejects a recipient that is not an email address:

```rust
#[cgp_impl(new NotifyByEmail)]
#[uses(CanRaiseError<String>)]
#[use_type(HasErrorType.Error)]
impl Notifier {
    fn notify(
        &self,
        #[implicit] smtp_relay: &str,
        recipient: &str,
        message: &str,
    ) -> Result<String, Error> {
        if !recipient.contains('@') {
            return Err(Self::raise_error(format!("`{recipient}` is not an email address")));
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

Concepts: a component with two interchangeable providers, each with its own
[impl-side dependencies](../cgp/concepts/impl-side-dependencies.md).

## One context per choice

Ordinary wiring fixes each context's provider when the program is built. A service that offers both
channels then needs one context for each, with the settings its provider reads:

```rust
#[derive(HasField)]
pub struct EmailApp {
    pub smtp_relay: String,
}

#[derive(HasField)]
pub struct SlackApp {
    pub slack_channel: String,
}

delegate_components! {
    EmailApp {
        open ErrorRaiserComponent;

        ErrorTypeProviderComponent: UseType<String>,
        @ErrorRaiserComponent.String: RaiseFrom,
        NotifierComponent: NotifyByEmail,
    }
}

delegate_components! {
    SlackApp {
        ErrorTypeProviderComponent: UseType<String>,
        NotifierComponent: NotifyBySlack,
    }
}

check_components! { EmailApp { NotifierComponent } }
check_components! { SlackApp { NotifierComponent } }
```

Each call compiles to a direct call to its context's provider. The choice of channel, though, is
now a choice of type. Code that reads the channel from a configuration file at startup ends up with
an `EmailApp` or a `SlackApp`. The functions that receive the service are then generic over the
context, or the program matches on the channel once and runs a separate instantiation in each arm.

Concepts: [static wiring](../cgp/concepts/type-level-tables.md), checked per context.

## Choosing the provider at runtime

`#[derive_dyn]` on the component lets one context call whichever provider a field holds. The
attribute generates `DynNotifier<Context>`, a dyn-compatible trait implemented for the value form of
every provider, `AsDyn<Provider>`. The component now reads:

```rust
#[cgp_component(Notifier)]
#[derive_dyn]
#[use_type(HasErrorType.Error)]
pub trait CanNotify {
    fn notify(&self, recipient: &str, message: &str) -> Result<String, Error>;
}
```

The providers stay as they are. One context carries the settings of both, stores the chosen notifier
as a trait object, and wires the component to `UseDyn` over that field:

```rust
#[derive(HasField)]
pub struct App {
    pub smtp_relay: String,
    pub slack_channel: String,
    pub notifier: Arc<dyn DynNotifier<App> + Send + Sync>,
}

delegate_components! {
    App {
        open ErrorRaiserComponent;

        ErrorTypeProviderComponent: UseType<String>,
        @ErrorRaiserComponent.String: RaiseFrom,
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

The service builds one `App` from its configuration, and every call goes through the field:

```rust
let app = App {
    smtp_relay: "smtp.example.com".to_owned(),
    slack_channel: "#ops".to_owned(),
    notifier: notifier_from_config("email").unwrap(),
};

assert_eq!(
    app.notify("ada@example.com", "deployed"),
    Ok("email via smtp.example.com to ada@example.com: deployed".to_owned()),
);
assert_eq!(
    app.notify("ada", "deployed"),
    Err("`ada` is not an email address".to_owned()),
);
```

Each call reads the field and makes one indirect call through the trait object. Behind it,
`NotifyByEmail` still reads `smtp_relay` and raises its error through `App`'s static wiring, because
`AsDyn<NotifyByEmail>` became a `dyn DynNotifier<App>` for `App` itself. `AsDyn` is `Send` and
`Sync` whatever the provider, so the trait object can carry both.

Concepts: [`#[derive_dyn]`](../cgp/reference/attributes/derive_dyn.md) generates the trait and the
`UseDyn` provider, and [`AsDyn`](../cgp/reference/providers/as_dyn.md) is the provider's value form.

## Checking every provider the configuration may choose

A check on the `UseDyn` entry verifies the field and its type, not the providers the field may hold.
A second check names each provider the configuration may choose, so a provider whose setting `App`
lacks fails there, with the missing field named, rather than at the conversion in
`notifier_from_config`:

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

Concepts: [check traits](../cgp/concepts/check-traits.md), with
[`#[check_providers]`](../cgp/reference/macros/check_components.md) checking providers that no
wiring entry names.

## A recording notifier for tests

A test wants a notifier that records what it was asked to send, which needs state that a provider,
a type-level name, cannot hold. A type of the test's own implements the dyn-compatible trait
directly, for every context:

```rust
#[derive(Default)]
pub struct RecordingNotifier {
    pub sent: Mutex<Vec<(String, String)>>,
}

impl<Context: HasErrorType> DynNotifier<Context> for RecordingNotifier {
    fn notify(
        &self,
        _context: &Context,
        recipient: &str,
        message: &str,
    ) -> Result<String, Context::Error> {
        self.sent.lock().unwrap().push((recipient.to_owned(), message.to_owned()));
        Ok("recorded".to_owned())
    }
}
```

The test keeps a second handle to the recorder and reads it after the calls:

```rust
let recorder = Arc::new(RecordingNotifier::default());

let app = App {
    smtp_relay: String::new(),
    slack_channel: String::new(),
    notifier: recorder.clone(),
};

app.notify("ada", "deployed").unwrap();

assert_eq!(
    *recorder.sent.lock().unwrap(),
    vec![("ada".to_owned(), "deployed".to_owned())],
);
```

Assigning a new value to `app.notifier` changes the notifier for later calls in the same way, such
as when the service reloads its configuration.

Concepts: the dyn-compatible trait is an ordinary trait, so a type in the user's crate implements
it; [`UseDyn`](../cgp/reference/providers/use_dyn.md) calls whatever value the field holds.
