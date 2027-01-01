# Abstract types in a context's fields

A context's field can have a type that the context itself chooses. Name it through the context, and
keep a bare abstract type away from the last field. The type is `Amount<App>` for a type of a
[`#[cgp_module]`](../reference/macros/cgp_module.md), and `<App as HasQuantityType>::Quantity` for a
bare abstract type:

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
wiring. The compiler looks the type up in the wiring of `App`, and first has to know something about
`App` that depends on the field. The error names no remedy:

| Case | Why | Fix |
| --- | --- | --- |
| The bare abstract type is the last field | `App` is `Sized` only if its last field is, and the wiring needs a `Sized` context | put another field last |
| The type's trait has `Send` as a supertrait, as `trait HasQuantityType: Send` | `App` is `Send` only if every field is, so the field fails in any position | put the bound on the type, as `type Quantity: Send` |

`Amount<App>` and `Option<<App as HasQuantityType>::Quantity>` can be the last field. The second
case includes them.

## When the trait is not yours

A trait of another crate keeps its supertrait. These forms avoid the look-up, and serve both cases:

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

`Amount<AppTypes>` and `Amount<App>` are one type here, so a function that reads `balance` as the
context's own `Amount` accepts the field. A module type that mentions `Self`, as one with a field
`fn(&Self) -> bool`, holds the context itself. The two then differ, and a function that expects the
context's own is missing on `App`, with an `E0599`.
