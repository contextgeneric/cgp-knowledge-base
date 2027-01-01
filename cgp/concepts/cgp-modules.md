# CGP modules

A CGP module holds functions together with the structs that they share, and the structs can have
fields whose types the context chooses. Callers and signatures name such a struct without type
parameters.

## Parameters that spread

A struct over abstract types needs a type parameter for each of them, and every function that
touches the struct repeats the parameters. An amount of money shows this. The application chooses
its currency and its number type, so both are [abstract types](abstract-types.md):

```rust
#[cgp_type]
pub trait HasCurrencyType {
    type Currency: Display;
}

#[cgp_type]
pub trait HasQuantityType {
    type Quantity: PartialOrd + Display;
}

pub struct Amount<Currency, Quantity> {
    pub currency: Currency,
    pub quantity: Quantity,
}

#[cgp_fn]
#[use_type(HasCurrencyType.Currency, HasQuantityType.Quantity)]
pub fn new_amount(currency: Currency, quantity: Quantity) -> Amount<Currency, Quantity> {
    Amount { currency, quantity }
}

#[cgp_fn]
#[use_type(HasCurrencyType.Currency, HasQuantityType.Quantity)]
pub fn within_limit(
    &self,
    #[implicit] max_quantity: &Quantity,
    amount: &Amount<Currency, Quantity>,
) -> bool {
    amount.quantity <= *max_quantity
}
```

Each function imports both types, also one that only passes an amount on. A third abstract type in
`Amount`, such as a rate, changes the signature of each. A struct that holds an `Amount` needs the
parameters as well, so they spread through the data as they do through the code.

## A module over the context's types

[`#[cgp_module]`](../reference/macros/cgp_module.md) imports the types once, for every item in an
inline module. The struct and the functions then name them bare:

```rust
#[cgp_module]
#[use_type(HasCurrencyType.Currency, HasQuantityType.Quantity)]
#[handle_error]
pub mod transfers {
    use super::{HasCurrencyType, HasQuantityType};

    #[derive(Debug, PartialEq)]
    pub struct Amount {
        pub currency: Currency,
        pub quantity: Quantity,
    }

    pub fn new_amount(currency: Currency, quantity: Quantity) -> Amount {
        Amount { currency, quantity }
    }

    pub fn within_limit(&self, #[implicit] max_quantity: &Quantity, amount: &Amount) -> bool {
        amount.quantity <= *max_quantity
    }

    pub fn check_amount(&self, amount: Amount) -> Result<Amount, Error> {
        if !self.within_limit(&amount) {
            return Err(raise_error!("{} {} is above the limit", amount.quantity, amount.currency));
        }

        Ok(amount)
    }
}
```

The module becomes one trait, `Transfers`, with a method for each public function and an associated
type for `Amount`. It has one implementation, for every context that supplies what the functions
need. An attribute on the module holds for all of them, so `#[handle_error]` is written once and
serves each function that raises an error.

An application gets the functions when it chooses the types and has the field:

```rust
#[derive(HasField)]
pub struct App {
    pub max_quantity: u64,
}

delegate_components! {
    App {
        namespace DefaultNamespace;
        type currency_type_provider::Currency = String;
        type quantity_type_provider::Quantity = u64;

        @cgp.core.error: UseAnyhowError,
    }
}

let app = App { max_quantity: 10 };
let amount = App::new_amount("EUR".to_owned(), 5);
assert!(app.within_limit(&amount));
```

An amount above the limit fails in `check_amount` with `11 EUR is above the limit`. `App` is an
**environmental context**, and `Transfers` is **self-targeted**.

## The struct behind the name

The macro still writes the generic struct, and hides its parameters. It keeps
`Amount<Currency, Quantity>` in an inner module, and exports an alias over the context:
`Amount<App>` is the amount of `App`, with the types that `App` chose. Code that knows its
application uses the alias, as in the field of another struct:

```rust
#[derive(HasField)]
pub struct Account {
    pub balance: Amount<App>,
}
```

Since the parameters are the abstract types and not the context, a derive asks the right types for
its bounds. `#[derive(Debug)]` works for every application whose currency and quantity have `Debug`,
and does not ask for it on the application.

## The struct outside the module

Generic code outside the module imports the struct as it imports an abstract type. A plain import
keeps it opaque. The function can pass an amount on, and cannot look inside:

```rust
#[cgp_fn]
#[use_type(HasErrorType.Error, Transfers.Amount)]
fn check_all(&self, amounts: Vec<Amount>) -> Result<Vec<Amount>, Error> {
    amounts.into_iter().map(|amount| self.check_amount(amount)).collect()
}
```

An [open import](../reference/attributes/use_type_open.md) also tells the compiler which struct
stands behind the name, so the function can build one and read its fields:

```rust
#[cgp_fn]
#[use_type(Transfers.{open Amount})]
fn describe(&self, amount: &Amount) -> String {
    let Amount { currency, quantity } = amount;
    format!("{quantity} {currency}")
}
```

Prefer the plain import. It lets the module change the fields of `Amount` without a change to code
that only passes amounts on, and the open import shows where code depends on them.

## The limits of a module

- **A module has one implementation.** Every context runs the same functions. An operation that
  applications should be able to replace belongs in a
  [component](consumer-and-provider-traits.md), and the module can call it through `#[uses]`.
- **The functions share their requirements.** A context needs what any function of the module needs,
  even to call another one. `App` needs the field `max_quantity` to call `new_amount`. Divide a
  module whose functions have different needs.
- **A module is not checked by `check_components!`,** since it is no component and has no key. A
  context that lacks a field or an entry fails at the first call, which may be in a test. A function
  such as `fn check<C: Transfers>() {}`, called as `check::<App>()`, finds the gap earlier.
- **A macro's call hides a name.** Inside `vec![..]` or `matches!(..)`, the struct is written with
  its context, as `Outcome::<Self>::Held(_)`. [The
  reference](../reference/macros/cgp_module.md#the-name-of-a-type-in-the-module) lists these places.

## Choosing a module

Take a module when several functions share a struct, and the struct holds abstract types. One
function needs only [`#[cgp_fn]`](../reference/macros/cgp_fn.md), also when it uses abstract types.
Functions that share a struct without abstract types have less to gain from a module, because such a
struct has no parameters to hide.

The [payment import](../../examples/payment-import.md) is a program with such a module, which raises
errors and logs as well. [Importing abstract
types](../guides/importing-abstract-types.md#import-a-module-type-plain-or-open) compares the two
imports, and [abstract types in fields](../guides/abstract-types-in-fields.md) covers a context that
stores a module's struct.
