# `#[derive_dyn]`

`#[derive_dyn]` is an attribute on a `#[cgp_component]` trait that lets a context choose the
component's provider at runtime: it generates a dyn-compatible trait for the component, implements
that trait for [`AsDyn<Provider>`](../providers/as_dyn.md), and implements the provider trait for
[`UseDyn<Tag>`](../providers/use_dyn.md), which reads a value of the dyn-compatible trait from the
context's field `Tag` and calls through it.

## Purpose

`#[derive_dyn]` serves a program that picks a component's implementation from configuration, from a
test, or while it runs, without a separate context type for each choice. Ordinary wiring fixes the
provider at compile time: [`delegate_components!`](../macros/delegate_components.md) names one
provider per component, and the compiler turns each call into a direct, statically dispatched call.
A service that sends notifications by email or by Slack, as its operators configure it, would then
need one context type per choice.

With the attribute, the context stores the chosen provider as a trait object in a field, and the
component is wired once, to `UseDyn` over that field. Each call reads the field and makes one
indirect call through the trait object's vtable. Everything behind that call stays static: the
chosen provider's own dependencies, such as the fields it reads and the error raiser it calls,
resolve against the concrete context at compile time, as in any other wiring. The context's other
components keep their static wiring.

The field can also hold a value with state, which a zero-sized provider cannot be. A type in the
user's crate implements the dyn-compatible trait directly, so a test can store a notifier that
records what it was asked to send.

**The context must satisfy every provider it may choose.** A provider is converted to the trait
object for the concrete context, so `AsDyn::<NotifyByEmail>::new()` becomes a
`dyn DynNotifier<App>` only when `App` has the fields and the components that `NotifyByEmail` needs.
A context that may choose email or Slack therefore carries the fields of both.

## Syntax

`#[derive_dyn]` is applied as an outer attribute on a `#[cgp_component]` trait, beside the other
companion attributes. The bare form names the dyn-compatible trait `Dyn` followed by the provider
trait's name:

```rust
#[cgp_component(Notifier)]
#[derive_dyn]
#[use_type(HasErrorType.Error)]
pub trait CanNotify {
    fn notify(&self, recipient: &str, message: &str) -> Result<String, Error>;
}
```

This component gets `DynNotifier<Context>`. A form with an argument names the trait explicitly, for
a component whose default name would clash with another item:

```rust
#[cgp_component(Announcer)]
#[derive_dyn(AnnouncerObject)]
pub trait CanAnnounce {
    fn announce(&self, news: &str) -> String;
}
```

The attribute may appear once on a component; a second one is rejected with
`` `#[derive_dyn]` may appear once on a component ``. A context imports the two types the generated
items name, `UseDyn` and `AsDyn`, from `cgp::core::component`, since neither is in the prelude.

**Only a trait whose dyn-compatible counterpart Rust accepts, and whose methods can reach the
context, takes the attribute.** The macro checks the consumer trait before it generates anything,
and rejects each item below with a message on the item:

| Item in the component | Verdict | Message, or why it is accepted |
| --- | --- | --- |
| A method with a `&self` receiver, of any lifetime | Accepted | `UseDyn` borrows the field from the context the method receives |
| An output that leaves its lifetime out, as `&str`, `Option<&str>`, or `Cow<'_, str>` | Accepted | it borrows from the context, as in the trait that the user wrote. Beside a second borrowed argument, [every component](../macros/cgp_component.md#known-issues) needs the lifetime written |
| A method without a receiver | Rejected | `` `#[derive_dyn]` needs a `&self` receiver on each method, since `UseDyn` reads the dyn value from the context `` |
| A `&mut self`, `self`, or `mut self` receiver, or a typed one such as `self: &Self` or `self: Box<Self>` | Rejected | `` `#[derive_dyn]` accepts only methods with a `&self` receiver `` |
| A method with type or const parameters | Rejected | `` `#[derive_dyn]` cannot serve a method with type or const parameters, which a dyn-compatible method cannot have ``; lifetime parameters are accepted |
| An `impl Trait` in an argument's type, at any depth, as in `Option<impl Fn()>` | Rejected | `` `#[derive_dyn]` cannot serve a method with an `impl Trait` argument, which is a type parameter that a dyn-compatible method cannot have `` |
| An `impl Future` in the return type | Rejected | `` `#[derive_dyn]` cannot serve a method that returns `impl Future`; write an `async fn`, with `#[async_trait::async_trait]` from the `async-trait` crate below `#[cgp_component]` `` |
| Any other `impl Trait` in the return type, at any depth | Rejected | `` `#[derive_dyn]` cannot serve a method that returns `impl Trait`, which a dyn-compatible method cannot return `` |
| An `async fn` | Accepted | the async attribute beside it decides whether the dyn type compiles, as [Async methods](#async-methods) describes |
| An associated type without parameters | Accepted | the user names it in the dyn type, as `dyn DynTemplateRenderer<App, Output = String>` |
| A generic associated type | Rejected | `` `#[derive_dyn]` cannot serve a trait with a generic associated type, which a dyn-compatible trait cannot have `` |
| An associated const | Rejected | `` `#[derive_dyn]` cannot serve a trait with an associated const, which a dyn-compatible trait cannot have `` |
| `Self` in a signature | Accepted | the provider trait has already replaced it with the context |

Rustc judges every other part of the dyn-compatible trait, and reports `E0038` where the user names
a dyn type that is not dyn compatible, as for a hand-written trait. A `&mut self` or `self` method
is rejected because `UseDyn` would have to clone the pointer out of the field first, which this
version of the attribute does not do. A method without a receiver, such as
[`CanRaiseError`](../components/can_raise_error.md)'s `raise_error`, has no context from which to
read the field, so the error components cannot take the attribute.

**`#[cgp_type]` and `#[cgp_getter]` reject the attribute.** Both build on the component pipeline, so
they collect it, and each refuses it with a message on the trait's name:
`` `#[derive_dyn]` does not apply to a `#[cgp_type]` trait, which declares an abstract type and no method to call through a dyn value ``,
and
`` `#[derive_dyn]` does not apply to a `#[cgp_getter]` trait, whose getters read the context's fields, so a dyn value would have nothing to choose ``.
[`#[cgp_auto_getter]`](../macros/cgp_auto_getter.md) instead drops the attribute without an error,
as Known issues records.

### Async methods

An `async fn` passes the check, and whether its dyn type compiles depends on the async attribute
beside it:

- **CGP's [`#[async_trait]`](../macros/async_trait.md):** it leaves the method an `async fn`, in the
  generated trait too, so naming the dyn type of a component whose provider trait is `Fetcher`
  fails with ``E0038 the trait `DynFetcher` is not dyn compatible``, as the
  [dyn-incompatible generated trait](../../errors/lowering/dyn-incompatible-trait.md) class
  describes. Its order beside `#[cgp_component]` makes no difference.
- **The `async-trait` crate below `#[cgp_component]`:** the crate's attribute is copied onto the
  dyn-compatible trait and both impls, where it boxes each future, so the dyn type compiles and
  runs. Its default form returns a `Send` future and needs a `Sync` context, such as through
  [`#[extend(Sync)]`](extend.md); a context whose field holds `dyn DynFetcher<App> + Send + Sync`
  is then `Sync`. Its `?Send` form, `#[async_trait::async_trait(?Send)]`, needs neither.

The `async-trait` crate below `#[cgp_component]` is the form that works through a dyn value today.

## Syntax Grammar

The attribute's argument is at most one identifier, the dyn-compatible trait's name:

```ebnf
DeriveDynArgs -> IDENTIFIER?
```

The argument list may be left out entirely. The bare `#[derive_dyn]` and the empty `#[derive_dyn()]`
both take the default name, `Dyn{Provider}`, where `Provider` is the provider trait's identifier.
The name is a plain `IDENTIFIER`, so it takes no generic arguments: the dyn-compatible trait always
has the provider trait's generics. Anything after the identifier, and the name-value form
`#[derive_dyn = "Name"]`, is rejected.

## Expansion

The attribute adds three items to what [`#[cgp_component]`](../macros/cgp_component.md) generates:
the dyn-compatible trait and its `AsDyn` impl, emitted right after the component marker, and the
`UseDyn` provider impl, emitted after the `UseContext`, `RedirectLookup`, and `UseDelegate` impls
with an [`IsProviderFor`](../traits/is_provider_for.md) impl under the same bounds. A component
without the attribute expands exactly as before. Starting from this component:

```rust
#[cgp_component(TemplateRenderer)]
#[derive_dyn]
#[use_type(HasErrorType.Error)]
pub trait CanRenderTemplate {
    type Output;

    fn render(&self, template: &str, width: usize) -> Result<Self::Output, Error>;

    #[track_caller]
    fn call_site(&self) -> u32;
}
```

the macro emits, first, the **dyn-compatible trait**. It is the provider trait under the new name,
with a `&self` receiver in front of each method's context parameter:

```rust
/// Dyn-compatible trait for [`CanRenderTemplate`]. A context stores a value of it in a field and
/// wires [`TemplateRendererComponent`] to `UseDyn`.
pub trait DynTemplateRenderer<__Context__>
where
    __Context__: HasErrorType,
{
    type Output;

    fn render(
        &self,
        __context__: &__Context__,
        template: &str,
        width: usize,
    ) -> Result<Self::Output, <__Context__ as HasErrorType>::Error>;

    #[track_caller]
    fn call_site(&self, __context__: &__Context__) -> u32;
}
```

The trait takes these parts from the provider trait:

- **Kept:** the generics, the `where` clause with the consumer trait's supertraits lowered onto the
  context, each method's signature and attributes, and the trait's own attributes, apart from the
  provider trait's generated doc line. A `#[track_caller]` method keeps reporting its caller's line
  through the dyn call, and an `async-trait` attribute reaches the trait.
- **Changed:** each method gains the `&self` receiver, loses its default body, and loses the `mut`
  of any parameter, which a declaration without a body may not bind. An output that leaves its
  lifetime out gets the lifetime of the context, which takes the name `'__a__` unless the author
  named it. An associated type loses its default.
- **Removed:** the `IsProviderFor` supertrait, because the trait's implementors are values, not
  providers.
- **Added:** a doc line of its own, after any doc copied from the consumer trait and an empty doc
  line, so a crate that denies `missing_docs` accepts the trait.

Because the provider trait has already replaced `Self` with the context, a signature such as
`fn merge(&self, other: &Self) -> Self` names the context in the dyn-compatible trait and stays dyn
compatible.

Rust ties an output without a lifetime to `&self`, which is the stored value here. So
`fn label(&self) -> &str` becomes a method that names the context's lifetime:

```rust
fn label<'__a__>(&self, __context__: &'__a__ __Context__) -> &'__a__ str;
```

A type of the user's own that implements the dyn-compatible trait therefore returns a borrow of the
context there, and not of itself.

Second, the **`AsDyn` impl** implements the trait for every provider's value form. Each method calls
the provider trait's method by a qualified call, with every argument but `&self`, and each
associated type is the provider's:

```rust
impl<__Context__, __Provider__> DynTemplateRenderer<__Context__> for AsDyn<__Provider__>
where
    __Context__: HasErrorType,
    __Provider__: TemplateRenderer<__Context__>,
{
    type Output = <__Provider__ as TemplateRenderer<__Context__>>::Output;

    fn render(
        &self,
        __context__: &__Context__,
        template: &str,
        width: usize,
    ) -> Result<Self::Output, <__Context__ as HasErrorType>::Error> {
        <__Provider__ as TemplateRenderer<__Context__>>::render(__context__, template, width)
    }

    fn call_site(&self, __context__: &__Context__) -> u32 {
        <__Provider__ as TemplateRenderer<__Context__>>::call_site(__context__)
    }
}
```

Third, the **`UseDyn` impl** implements the provider trait by reading the field. It reads the field
`__Tag__` through [`HasField`](../traits/has_field.md), dereferences it, and calls the dyn-compatible
trait's method on the result with the context and the other arguments:

```rust
impl<__Context__, __Tag__, __Value__, __Dyn__> TemplateRenderer<__Context__> for UseDyn<__Tag__>
where
    __Context__: HasErrorType,
    __Context__: HasField<__Tag__, Value = __Value__>,
    __Value__: ::core::ops::Deref<Target = __Dyn__>,
    __Dyn__: ?Sized + DynTemplateRenderer<__Context__>,
{
    type Output = <__Dyn__ as DynTemplateRenderer<__Context__>>::Output;

    fn render(
        __context__: &__Context__,
        template: &str,
        width: usize,
    ) -> Result<Self::Output, <__Context__ as HasErrorType>::Error> {
        <__Dyn__ as DynTemplateRenderer<__Context__>>::render(
            ::core::ops::Deref::deref(
                HasField::get_field(__context__, ::core::marker::PhantomData::<__Tag__>),
            ),
            __context__,
            template,
            width,
        )
    }

    fn call_site(__context__: &__Context__) -> u32 {
        <__Dyn__ as DynTemplateRenderer<__Context__>>::call_site(
            ::core::ops::Deref::deref(
                HasField::get_field(__context__, ::core::marker::PhantomData::<__Tag__>),
            ),
            __context__,
        )
    }
}
```

The `IsProviderFor<TemplateRendererComponent, __Context__, ()>` impl for `UseDyn<__Tag__>` carries
the same four bounds, so a missing field or a field of the wrong type is reported by name through
the [check traits](../../concepts/check-traits.md).

A few details of the expansion are easy to miss:

- **The field bound goes through `Deref`.** `UseDyn` accepts any pointer in the field that
  dereferences to the dyn value, such as `Box`, `Arc`, `Rc`, or `&`, with no impl per pointer type.
  An `async fn` call appends `.await` to the forwarded call.
- **Every forwarded call is qualified**, as `<__Provider__ as TemplateRenderer<__Context__>>::render`,
  so it names one trait even when another trait in scope has a method of the same name.
- **Both impls copy the provider trait's attributes**, as the `UseContext` and `RedirectLookup`
  impls do, so an `async-trait` attribute on the component reaches them.
- **The `UseDyn` body names the context by the provider method's own parameter.** A component whose
  `context:` key renames the context, as `context: App`, gets a body that reads the field from that
  parameter.
- **A component with parameters keeps them.** A lifetime parameter gives `DynLabeler<'a, Context>`,
  which a context stores as a higher-ranked dyn type, `Box<dyn for<'a> DynLabeler<'a, App>>`, so one
  value serves every lifetime. A type parameter gives one dyn-compatible trait over it, and `open`
  can wire each value of the parameter to its own field, as
  `@PriceFormatterComponent.Usd: UseDyn<Symbol!("usd_formatter")>`.

## Examples

A notification service chooses its notifier from configuration. The component and its two providers
are ordinary CGP, and each provider reads its own field from the context:

```rust
use std::sync::Arc;

use cgp::core::component::{AsDyn, UseDyn};
use cgp::core::error::{ErrorRaiserComponent, ErrorTypeProviderComponent};
use cgp::extra::error::RaiseFrom;
use cgp::prelude::*;

#[cgp_component(Notifier)]
#[derive_dyn]
#[use_type(HasErrorType.Error)]
pub trait CanNotify {
    fn notify(&self, recipient: &str, message: &str) -> Result<String, Error>;
}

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

The context stores the notifier as a trait object, carries the fields of both providers, and wires
the component to `UseDyn` over the field. A function turns the configured name into the value form
of the matching provider:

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

An `App` built with `notifier_from_config("email")` answers
`app.notify("ada@example.com", "deployed")` through `NotifyByEmail`, and one built with `"slack"`
through `NotifyBySlack`. `App` is an **environmental context** and the component is
**self-targeted**.

`check_components!` on the `UseDyn` entry checks the field and its dyn type, not the providers the
field may hold. A second check names every provider the configuration may choose, through
[`#[check_providers]`](../macros/check_components.md), so a provider that `App` cannot satisfy fails
there, with the missing field or component named:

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

A test can store a value with state instead of a provider. The type implements the dyn-compatible
trait directly, generic over the context:

```rust
use std::sync::Mutex;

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

An `App` whose `notifier` holds an `Arc<RecordingNotifier>` records each call, and the test reads
the log through a second handle to the same `Arc`.

## Related constructs

`#[derive_dyn]` works with these constructs:

- [`#[cgp_component]`](../macros/cgp_component.md): the macro it is an attribute of.
- [`UseDyn`](../providers/use_dyn.md): the provider whose impl it generates, which reads the dyn
  value from a field.
- [`AsDyn`](../providers/as_dyn.md): the value form of a provider, for which it implements the
  dyn-compatible trait.
- [`HasField`](../traits/has_field.md) and its derive: the field access `UseDyn` reads through.
- [`check_components!`](../macros/check_components.md): checks the `UseDyn` entry, and through
  `#[check_providers]` each provider the context may choose.
- [`#[derive_delegate]`](derive_delegate.md): a companion attribute that adds a provider impl to a
  component, choosing a provider per type at compile time.
- [`#[derive_dispatch]`](derive_dispatch.md): a companion attribute that adds a `UseDispatch`
  provider impl, matching a value on its enum variant; a component may take both.

## Known issues

**A provider the context cannot satisfy fails at its conversion, unless a check names it.**
`check_components!` on a `UseDyn` entry checks only the field. Without `#[check_providers]`, a
provider whose field `App` lacks fails first where its value form becomes the trait object, as in
`Arc::new(AsDyn::<P>::new())`. That `E0277` leads with the provider and its provider trait, as
``the trait bound `P: Notifier<App>` is not satisfied``, and names the missing field only in a
`help:` note on the provider, as a truncated `HasField<Symbol<…>>` bound. On stable `rustc`, the
`#[check_providers]` check in Examples names the field in its headline instead, as an `E0277` on
an unsatisfied `App: HasField<Symbol<…>>` bound. The fixtures
[`as_dyn_conversion_unsatisfied_provider`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/use-site/as_dyn_conversion_unsatisfied_provider.rs)
and
[`check_providers_unsatisfied_dyn_provider`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/providers/check_providers_unsatisfied_dyn_provider.rs)
of `cargo-cgp` pin the two cases.

**The default name can clash with a user's item.** `Dyn{Provider}` is an ordinary identifier, so a
module that already declares an item of that name fails with `E0428`. `#[derive_dyn(Name)]` names
the trait otherwise.

**`#[cgp_auto_getter]` drops the attribute without an error.** The macro runs the component's
attribute collector so that `#[extend]` and `#[use_type]` apply, then discards what it collected,
so `#[derive_dyn]` on a `#[cgp_auto_getter]` trait generates nothing and reports nothing, as
`#[prefix]` and `#[derive_delegate]` there do.

## Known limitations

- **An output that hides its lifetime.** `fn name(&self) -> Cow<str>` works in a plain component.
  With the attribute, it fails with "lifetime may not live long enough" and with `E0311` on
  `__Value__` and `__Dyn__`. The macro sees only the tokens, which do not show that `Cow` has a
  lifetime. Write it, as `Cow<'_, str>`.

## Source

- Parsing: `DeriveDynAttribute` and its parser in
  [crates/macros/cgp-macro-core/src/types/attributes/derive_dyn/attribute.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/attributes/derive_dyn/attribute.rs).
- The checks: `check_dyn_component` and `check_dyn_method` in
  [crates/macros/cgp-macro-core/src/types/attributes/derive_dyn/check.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/attributes/derive_dyn/check.rs).
- Collection: `CgpComponentAttributes::parse` in
  [crates/macros/cgp-macro-core/src/types/attributes/cgp_component_attributes.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/attributes/cgp_component_attributes.rs).
- The generated items: `to_dyn_trait`, `to_as_dyn_impl`, and `to_use_dyn_impl` in
  [crates/macros/cgp-macro-core/src/types/cgp_component/evaluated/to_dyn_items.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/cgp_component/evaluated/to_dyn_items.rs).
- The rejection on the other component macros: `ItemCgpType::to_items` and `ItemCgpGetter::to_items`
  in `types/cgp_type/item.rs` and `types/cgp_getter/item.rs`.
- The two types: `UseDyn` and `AsDyn` in
  [crates/core/cgp-component/src/providers/](https://github.com/contextgeneric/cgp/tree/main/crates/core/cgp-component/src/providers/).
- Implementation document (the checks and the builders):
  [implementation/asts/attributes/derive_dyn.md](../../implementation/asts/attributes/derive_dyn.md).
