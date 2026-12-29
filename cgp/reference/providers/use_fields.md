# `UseFields`

`UseFields` is the provider that reads, for each method of a getter component, the field with the
method's name.

## Purpose

The provider serves a [`#[cgp_getter]`](../macros/cgp_getter.md) component in a context whose
fields have the names of the methods. It is the only generated provider for a getter with several
methods:

```rust
use cgp::core::component::UseFields;
use cgp::prelude::*;

#[cgp_getter]
pub trait HasFooBar {
    fn foo(&self) -> &str;
    fn bar(&self) -> &u8;
}

#[derive(HasField)]
pub struct App {
    pub foo: String,
    pub bar: u8,
}

delegate_components! {
    App {
        FooBarGetterComponent: UseFields,
    }
}
```

When every context would wire `UseFields`, the getter needs no component:
[`#[cgp_auto_getter]`](../macros/cgp_auto_getter.md) reads the same fields without wiring. For a
field with another name, give the method a trait of its own, and wire [`UseField`](use_field.md).

## Definition

`UseFields` is a unit struct in `cgp::core::component`:

```rust
pub struct UseFields;
```

`#[cgp_getter]` writes its impl, with one `HasField` bound for each method. The return types
convert as in [the table of the getter macros](../macros/cgp_auto_getter.md#return-types).
