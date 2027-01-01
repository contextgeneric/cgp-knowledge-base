# Abstract types in a context's fields

Name a context's own abstract type in a field through the context, and do not put a bare one last.
Write `<App as HasQuantityType>::Quantity` for a bare abstract type, and `Amount<App>` for a type of
a [`#[cgp_module]`](../reference/macros/cgp_module.md):

```rust
#[derive(HasField)]
pub struct App {
    pub balance: Amount<App>,
    pub limit: <App as HasQuantityType>::Quantity,
    pub name: String,
}

delegate_components! {
    App {
        type currency_type_provider::Currency = String;
        type quantity_type_provider::Quantity = u64;
    }
}
```

The field can also name the concrete type, `u64`, since the author of the context chooses it anyway.
If the field and the wiring then disagree, each method that reads the field is missing, with an
`E0599`.

## Overflows

**Two cases fail with an `E0275`,** "overflow evaluating the requirement", at the field and at the
wiring. To look the type up in the wiring, the compiler first has to know something about `App` that
depends on the field. The error does not say how to fix it:

| Case | Why | Fix |
| --- | --- | --- |
| The bare abstract type is the last field | `App` is `Sized` only if its last field is, and the wiring needs a `Sized` context | put another field last |
| The type's trait has `Send` as a supertrait, as `trait HasQuantityType: Send` | `App` is `Send` only if every field is, so the field fails in any position | put the bound on the type, as `type Quantity: Send` |

The first case does not concern `Amount<App>` and `Option<<App as HasQuantityType>::Quantity>`,
which can be the last field. The second case does.

## When the trait is not yours

When you cannot change the trait, take a form that does not look the type up in the wiring of `App`.
These forms serve both cases:

- **The concrete type** in the field, as above.
- **An impl by hand,** `impl HasQuantityType for App { type Quantity = u64; }`, in place of the
  `type` statement. The partial records of [builder steps](../reference/attributes/builder.md)
  forward the wiring alone, so a step that needs the type does not find it.
- **A table for the types.** A unit struct wires them, the fields name them through it, and the
  context delegates its type components to it:

```rust
pub struct AppTypes;

delegate_components! {
    AppTypes {
        type currency_type_provider::Currency = String;
        type quantity_type_provider::Quantity = u64;
    }
}

#[derive(HasField)]
pub struct App {
    pub balance: Amount<AppTypes>,
    pub limit: <AppTypes as HasQuantityType>::Quantity,
}

delegate_components! {
    App {
        [currency_type_provider::Currency, quantity_type_provider::Quantity]: AppTypes,
    }
}
```

Where the types have [a common
prefix](namespaces-and-prefixes.md#sharing-abstract-types-under-a-prefix), one entry for the prefix
takes the place of the list, as `@app.types: AppTypes`.

**A module type that mentions `Self` does not work through such a table.** With a field
`fn(&Self) -> bool`, the type holds the context itself, so `Amount<AppTypes>` and `Amount<App>`
differ. A function that expects the context's own type is then missing on `App`, with an `E0599`. In
the example, the two are one type, and a function that reads `balance` accepts the field.
