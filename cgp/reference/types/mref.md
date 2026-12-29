# `MRef`

`MRef<'a, T>` holds either a borrow of a `T` or an owned `T`. A getter that returns one can lend a
stored value or hand over a new one.

## Purpose

A getter that returns `&T` makes every context store a `T`, and one that returns `T` makes every
context give one away. With `MRef`, each context does what suits it, and the caller reads both in
the same way:

```rust
use cgp::core::field::impls::UseField;
use cgp::core::field::types::MRef;
use cgp::prelude::*;

#[cgp_getter]
pub trait HasGreeting {
    fn greeting(&self) -> MRef<'_, String>;
}

#[cgp_impl(new BuildGreeting)]
impl GreetingGetter {
    fn greeting(&self, #[implicit] name: &str) -> MRef<'_, String> {
        MRef::Owned(format!("Hello, {name}!"))
    }
}

#[derive(HasField)]
pub struct Stored {
    pub greeting: String,
}

#[derive(HasField)]
pub struct Computed {
    pub name: String,
}

delegate_components! {
    Stored {
        GreetingGetterComponent: UseField<Symbol!("greeting")>,
    }
}

delegate_components! {
    Computed {
        GreetingGetterComponent: BuildGreeting,
    }
}

pub fn shout<Context: HasGreeting>(context: &Context) -> String {
    context.greeting().to_uppercase()
}
```

Return a plain `&T` when every context stores the value.

## Definition

The type comes from `cgp::core::field::types`:

```rust
pub enum MRef<'a, T> {
    Ref(&'a T),
    Owned(T),
}
```

## Behavior

`MRef` works like a pointer to its `T`:

- **Reading:** it implements `Deref<Target = T>` and `AsRef<T>`, for both variants.
- **Building:** `MRef::from` and `.into()` make a `Ref` of a `&T` and an `Owned` of a `T`.
- **Taking the value:** `get_or_clone` moves an owned value out, and clones a borrowed one. It
  needs `T: Clone`.
- **Cloning:** `MRef` has no `Clone`, so `value.clone()` clones the `T` behind it, and returns a
  `T`.

A getter and an [`#[implicit]`](../attributes/implicit.md#access-forms) argument of the type
`MRef<'_, T>` read a field `T`, and lend it as `MRef::Ref`.

`T` has a size, so `MRef<'_, str>` does not exist. Use a `String`, or the standard `Cow<'_, str>`
in a trait that you implement by hand.

## Known issues

- **`MRef` has no `Debug`, `PartialEq`, or `Eq`.** Severity: low. Confidence: confirmed. A struct
  with such a field cannot derive them, and `==` on two values fails with an `E0369`. Compare and
  print the values, as `*first == *second`. Two values of one content should be equal whether they
  are borrowed or owned, so a derived `PartialEq` would be wrong.
