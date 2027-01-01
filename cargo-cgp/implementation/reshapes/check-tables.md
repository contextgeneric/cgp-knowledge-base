# Check tables

The compiler rejects a mistake in the shape of a `check_components!` or
`delegate_and_check_components!` table through the items that the macro generates. Its error
therefore names those items and offers a fix that does not apply. Four codes name the mistake
instead. [Mistakes in a check table](../../../cgp/errors/checks/check-tables.md) has what a user
sees and does. The decisions are in `cargo-cgp-check-tables`, and `cargo-cgp-rustc-check-tables`
answers what they ask of the compiler. The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui).

| Code | Mistake | Error that it is read from |
| --- | --- | --- |
| `CGP-E015` | A check that conflicts with its own repeat, an overlapping entry, an impl by hand, or a repeated provider | `E0119` on two impls of a check trait |
| `CGP-E016` | Two check tables that share a check-trait name | `E0428` during name resolution |
| `CGP-E060` | A check entry that names no parameters for a component that takes some | `E0277` at a check impl for `CanUseComponent<Marker, ()>` |
| `CGP-E062` | A check entry for a type that is no component's key | `E0277` at a check impl whose `CanUseComponent` names such a type |

## How a check is found

Each entry becomes an impl of the table's check trait. The trait has `CanUseComponent` as a
supertrait, or `IsProviderFor` in a table with `#[check_providers]`. A provider trait has an
`IsProviderFor` supertrait too, but it names its own component there, where a check trait has a
parameter. The supertrait gives the context, the component, the parameters, and the provider.

**The place of the error gives the impls,** and it differs by the code:

| Error | Its caret |
| --- | --- |
| `E0277`, an entry with one parameter or none | the key |
| `E0277`, an entry that lists more parameters than keys | the parameter |
| `E0119` | from the start of the macro call to that key or parameter |
| either one, with `#[check_providers]` | the provider in the attribute, which the caret of an `E0119` ends at |

**The message picks one of several checks at a place.** A list of parameters puts several checks
on one key, a macro of the program can write the tables of several contexts at one place, and all
checks of one provider stand at its mention. rustc's message names the trait with its arguments,
and the context.

**The macro is known by its definition,** from the span of the impl. A table under a renaming
import is therefore handled as one under the macro's own name
(`tests/ui/checks/check-tables/check_entry_twice_renamed_macro.rs`,
`tests/ui/checks/check-tables/check_unit_params_renamed_macro.rs`). `CGP-E016` alone goes by the
name in the call, since no query is safe while the compiler resolves names.

**A check that the program writes by hand is no entry of a table,** and gets none of these codes,
also when it is of a table's check trait. One at the unit parameters goes on to the resolver,
which names its cause (`tests/ui/checks/check-tables/check_by_hand_without_parameters.rs`). A
check trait of the program's own that is implemented twice keeps rustc's error, also when a macro
of the program's own named `check_components!` writes the impls
(`tests/ui/pass-through/own_check_trait_implemented_twice.rs`). Such a trait can lack the
parameters that a generated one has, so nothing reads them before this test.

**A repeat is known by its table.** The stages share one memory, which holds each reported mistake
with the check trait of its table. An equal mistake in another table therefore gets its own error,
also for two contexts of one name. Several errors on one entry share the check trait, so a wrong
key with a list of parameters gives one report. For `CGP-E016`, which has no trait to ask for yet,
the memory holds the place of the error
(`tests/ui/checks/check-tables/same_mistake_in_two_tables.rs`,
`tests/ui/checks/check-tables/check_twice_in_several_modules.rs`).

## A check that conflicts (`CGP-E015`)

**The drop:** a `delegate_and_check_components!` table that lists an entry twice also wires it
twice, which has a `[CGP-E010]` of its own. The `E0119` on the check restates it and is dropped
(`tests/ui/checks/check-tables/delegate_and_check_entry_twice.rs`,
`tests/ui/checks/check-tables/delegate_and_check_keys_overlap.rs`). The decision first asks
whether two entries wire the component for the context. Where only one does, nothing else reports
the conflict, so it becomes a `[CGP-E015]`. That is so when `#[check_params(...)]` names a
parameter twice or two that overlap, and beside an impl by hand
(`tests/ui/checks/check-tables/delegate_and_check_conflicts_alone.rs`).

**The check** at the caret is the one that fits the message best. These parts are compared, and an
earlier one counts more:

1. The own name of the check trait, which tells the tables of one module apart.
2. The context, for tables of one name in two modules. The message leaves a parameter open, as in
   `Mall<_>`, so a context then fits by the name of its type.
3. The component, then the parameters.
4. Where these leave several, a repeated entry comes before one that is listed once.

`tests/ui/checks/check-tables/check_entries_at_one_place.rs` and
`tests/ui/checks/check-tables/check_entries_repeated_at_one_place.rs` show both cases.

**The kind of conflict** is then read in this order:

- **An impl by hand:** no check macro wrote the impl at the label of the error, and the `help`
  asks to remove it (`tests/ui/checks/check-tables/check_entry_beside_impl_by_hand.rs`,
  `tests/ui/checks/check-tables/check_entry_beside_impl_shapes.rs`). When the caret is on that
  impl, as it can be when a macro of the program writes it, rustc's error stays.
- **A repeat:** a check macro wrote several impls of the check trait for the same types. The
  message has their number, and an impl by hand is not counted. rustc gives an `E0119` for each
  impl after the first, and those after the first error are dropped as repeats
  (`tests/ui/checks/check-tables/check_entry_three_times.rs`).
- **An overlap:** the impl is the only one for its types, as `ShowerComponent: T` beside
  `ShowerComponent: u8` (`tests/ui/checks/check-tables/check_entries_that_overlap.rs`).

Each type prints with its lifetimes, as `&'static str` or `Borrowed<'a>`
(`tests/ui/checks/check-tables/check_entry_twice_type_forms.rs`).

**With `#[check_providers]`,** all checks of one mention of a provider share a place:

- **The entry** comes from the message, by its component and then its parameters. The context does
  not count, since rustc writes `App<u8>` for `App<T>` where the two impls overlap there. When the
  message has other parameters than any entry, as `(u8, u8)` for `(T, u8)` and `(u8, U)`, the
  report names the component alone. The same holds for the arguments of a key, as in
  `KeyedComponent<T>` (`tests/ui/checks/check-tables/check_providers_conflict_shapes.rs`).
- **A provider that is named twice** is told by its two places, and is reported once and not for
  each entry.
- **Two providers that only overlap** keep rustc's error, and a provider that one argument of a
  macro names twice reads as a repeated entry
  ([the limits on checks](../../issues/usability.md#checks)).

## Two tables of one name (`CGP-E016`)

The error comes from name resolution, so the stage reads the expansion data of the spans alone. It
takes both definitions' macros, from the caret and from rustc's label on the earlier definition:

- **The macro** counts by the last segment of its path. So `cgp::prelude::check_components!`
  counts, and a crate's own `table_check_components!` does not
  (`tests/ui/pass-through/own_check_components_macro.rs`).
- **The message** names each table's macro. It says which context the tables check only when both
  come from one macro and the name has that macro's prefix, `__Check` or `__CanUse`, since the
  name then ends with the context's.

These keep rustc's `E0428`:

- **A check macro under another name.** The definition of the macro cannot be asked for yet, and
  holding the error back until it can be would take a pass like that of
  [the unresolved names](wiring-names.md#when-each-error-arrives).
- **Two tables in one macro call.** rustc puts both definitions at the call, so there is no label
  to read.
- **A trait that the program wrote,** with the name of a check trait
  (`tests/ui/pass-through/own_trait_named_like_check_trait.rs`).
- **The struct of a nested table,** such as `UseDelegate<new AreaComponents { … }>`, that two
  tables define. It stands on the name that the program writes.

## A check without parameters (`CGP-E060`)

**It runs before the resolver,** which declines an obligation at the unit parameters
(`tests/ui/checks/check-tables/generic_component_unit_params.rs`). An entry that writes `()`
generates the same impl as one that names nothing, so the message calls it one without parameters
too.

**The `help` offers only parameters that hold.** They are the `Params` of each `IsProviderFor`
impl that unifies with the check's component and context, resolved in full and other than `()`.
Each stays only when `CanUseComponent` holds for it in the environment of the check. A lifetime
counts too: a provider for `'static` alone gives `Life<'static>`, and one for every lifetime gives
nothing (`tests/ui/checks/check-tables/check_at_a_lifetime_parameter.rs`).

**Without any to offer, two facts decide,** and the message then has no `help`
(`tests/ui/checks/check-tables/two_parameters_checked_without_any.rs`). The unit type cannot be
the component's parameters, and the context has an entry for the component. The first fact is read
from the `IsProviderFor` supertrait of the provider trait. Two or more parameters are a tuple, a
lifetime is a `Life`, and a key such as `KeyedComponent<u8>` fixes its parameter.

In every other case the decision declines, since the parameters are not known to be what the entry
lacks:

- **One type parameter** can be `()`, so the check is a real one. A provider that is generic over
  it, or a type without its bound, keeps its own cause
  (`tests/ui/checks/check-tables/check_without_a_parameter_to_offer.rs`).
- **A component without an entry** has the missing wiring as its cause, which the walk names for
  one type parameter. Where `()` cannot be the parameters, [rustc's text
  stays](../../issues/usability.md#checks). An `open` statement and the path of a joined namespace
  count as an entry, also where nothing is wired at the path.

**The context comes from the message** where one macro of the program writes the tables of several
contexts. The first check at the key can then be one that passes
(`tests/ui/checks/check-tables/check_unit_params_by_one_macro.rs`). Otherwise an entry without
parameters stands alone at its key.

## A check of no component (`CGP-E062`)

**Every check of the context at the caret has to be of one type.** An entry with more parameters
than keys puts a check of each key on each parameter, and a component among them can fail for a
reason of its own. The decision declines then
(`tests/ui/checks/check-tables/check_of_non_component_beside_others.rs`). It compares whole spans,
which an incremental compilation marks with their item. It then finds only one of the checks, and
reports it ([the limits on checks](../../issues/usability.md#checks)). Where one macro writes the
tables of several contexts, the message names the one, as for `CGP-E060`
(`tests/ui/checks/check-tables/check_of_non_component_by_one_macro.rs`).

**The message names the type** and not the text at the caret, which can be a parameter
(`tests/ui/checks/check-tables/check_of_non_component_forms.rs`). The type prints as in rustc's
messages, with a path where two types share a name. Two wrong keys of one name in one table would
otherwise read as a repeat
(`tests/ui/checks/check-tables/check_of_two_non_components_of_one_name.rs`).

**An associated type counts as the type that it stands for,** which can be a component's key whose
check fails for a reason of its own. One that the program does not settle, such as `T::Key`, can
be a key or not, and keeps rustc's error
(`tests/ui/checks/check-tables/check_of_associated_type.rs`).

## Checks of providers

`CGP-E060` and `CGP-E062` look for `CanUseComponent`, so they leave a `#[check_providers]` table
alone. An entry without parameters is clear there without them: the message says that the provider
serves only `T = String`, not `T = ()`
(`tests/ui/checks/check-tables/check_providers_without_parameters.rs`). An entry that is no
component keeps rustc's `E0277` ([the limits on checks](../../issues/usability.md#checks)).
