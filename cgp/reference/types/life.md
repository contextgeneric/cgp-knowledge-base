# `Life`

`Life<'a>` is a lifetime as a type. CGP uses it where a component's parameters have to be types.

## Purpose

A component's parameters stand together in one tuple, the last argument of
[`IsProviderFor`](../traits/is_provider_for.md). A tuple holds types alone, so a lifetime goes in
as `Life<'a>`. The macros write it. You write it in one place: in the
[check](../macros/check_components.md) of a component with a lifetime.

## Definition

```rust
pub struct Life<'a>(pub PhantomData<*mut &'a ()>);
```

It is not in the prelude. It comes from `cgp::core::field::types`.

**`Life` is exact in its lifetime.** Neither a longer nor a shorter one can take its place, where
a `PhantomData<&'a ()>` would also stand for a shorter one. The pointer in the definition brings
this about.

## Examples

A component that returns a borrow has a lifetime. The context holds the borrow, and the check
names the parameters as `(Life<'a>, Config)`:

```rust
use cgp::core::field::traits::HasField;
use cgp::core::field::types::Life;
use cgp::prelude::*;

#[cgp_component(ReferenceGetter)]
pub trait HasReference<'a, T: 'a + ?Sized> {
    fn get_reference(&self) -> &'a T;
}

pub struct Config {
    pub name: String,
}

#[cgp_impl(new GetConfig)]
#[uses(HasField<Symbol!("config"), Value = &'a Config>)]
impl<'a> ReferenceGetter<'a, Config> {
    fn get_reference(&self) -> &'a Config {
        self.get_field(PhantomData::<Symbol!("config")>)
    }
}

#[derive(HasField)]
pub struct App<'a> {
    pub config: &'a Config,
}

delegate_components! {
    <'a> App<'a> {
        ReferenceGetterComponent: GetConfig,
    }
}

check_components! {
    <'a> App<'a> {
        ReferenceGetterComponent: (Life<'a>, Config),
    }
}
```

- **`('a, Config)` is refused** with "at least one trait is required for an object type", since
  Rust reads the bare lifetime as a trait object.
- **`Config` alone** is another list of parameters, and fails with an `E0277`.
- **An unsized type works** in the tuple, as `(Life<'a>, str)`, when the component declares
  `T: ?Sized`.

The generated provider trait has the same tuple:

```rust
pub trait ReferenceGetter<'a, __Context__, T: 'a + ?Sized>:
    IsProviderFor<ReferenceGetterComponent, __Context__, (Life<'a>, T)>
{
    fn get_reference(__context__: &__Context__) -> &'a T;
}
```

## Known issues

- **`Life` is neither `Send` nor `Sync`.** Severity: low. Confidence: confirmed. The raw pointer
  in it prevents both, and so for a provider struct with a lifetime, such as the one of
  `#[cgp_impl(new View<'a>)]`. A bound `Provider: Send` fails with "`*mut &'static ()` cannot be
  sent between threads safely" (`E0277`). Few programs have such a bound, since a provider struct
  has no values. A provider as a value, [`AsDyn`](../providers/use_dyn.md), is `Send` in any case.
  A fix would take `PhantomData<fn(&'a ()) -> &'a ()>`, which is exact as well, and is both.

On a component with a lifetime, rustc can leave out the cause of a failed check. This is
[an issue of `IsProviderFor`](../traits/is_provider_for.md#known-issues).
