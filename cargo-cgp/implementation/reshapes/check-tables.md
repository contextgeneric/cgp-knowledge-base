# Check tables

The compiler rejects a mistake in the shape of a `check_components!` or
`delegate_and_check_components!` table through the items that the macro generates. Its error
therefore names those items and offers a fix that does not apply. Each mistake is recognized from
the generated items at the caret:

| Code | Mistake | Error, and what makes it safe |
| --- | --- | --- |
| `CGP-E015` | A check that conflicts with its own repeat, an overlapping entry, an impl by hand, or a repeated provider | `E0119` on two impls of a check trait; rustc's carets stay |
| `CGP-E016` | Two check tables sharing a check-trait name | `E0428` during name resolution, so only the span's expansion data is read |
| `CGP-E060` | A check entry naming no parameters for a component that takes some | `E0277` at a check impl asserting `CanUseComponent<Marker, ()>` |
| `CGP-E062` | A check entry for a type that is no component's key | `E0277` at a check impl whose `CanUseComponent` names a type that keys no provider trait |

These corners need care:

- **An entry that is wired twice is reported once, as the `[CGP-E010]`.** A
  `delegate_and_check_components!` table that lists an entry twice wires it twice too, so the check
  impls' `E0119` restates that mistake and is dropped
  (`tests/ui/wiring/conflicting-wiring/delegate_and_check_entry_twice.rs`,
  `tests/ui/wiring/conflicting-wiring/delegate_and_check_keys_overlap.rs`). The decision asks
  whether two entries wire the component for the context. Where only one does, nothing else reports
  the conflict, so it becomes a `[CGP-E015]`. That is so when `#[check_params(...)]` names a
  parameter twice or two that overlap, and beside an impl by hand
  (`tests/ui/wiring/conflicting-wiring/delegate_and_check_conflicts_alone.rs`).
- **The macro of a check is known by its definition,** from the span of its impl. A table under a
  renaming import is therefore worded and dropped as one under the macro's own name
  (`tests/ui/wiring/conflicting-wiring/check_entry_twice_renamed_macro.rs`,
  `tests/ui/checks/check-trait-failure/checks/check_unit_params_renamed_macro.rs`). `CGP-E016` alone
  goes by the name in the call, since no query is safe while the compiler resolves names.
- **A check that the program writes by hand is no entry of a table.** An impl that no check macro of
  CGP's wrote gets no `[CGP-E015]`, `[CGP-E060]`, or `[CGP-E062]` of its own, also when it is of a
  table's check trait. One at the unit parameters goes on to the resolver, which names its cause
  (`tests/ui/checks/check-trait-failure/checks/check_by_hand_without_parameters.rs`). A check trait
  of the program's own that is implemented twice keeps rustc's error, also when a macro of the
  program's own named `check_components!` writes the impls
  (`tests/ui/pass-through/own_check_trait_implemented_twice.rs`). Such a trait can lack the
  parameters that a generated one has, so nothing reads them before this test.
- **A repeat is known by its table.** The stages share one memory, which holds each reported
  mistake with the check trait of its table. An equal mistake in another table therefore gets its
  own error, also for two contexts of one name. Several errors on one entry share the check trait,
  so a wrong key with a list of parameters gives one report. For `CGP-E016`, which has no trait to
  ask for yet, the memory holds the place of the error
  (`tests/ui/checks/check-trait-failure/checks/same_mistake_in_two_tables.rs`,
  `tests/ui/wiring/conflicting-wiring/check_twice_in_several_modules.rs`).
- **An entry listed three times is reported once, with its count.** rustc gives an `E0119` for each
  check impl after the first, and those after the first error are repeats. The count is that of the
  impls of the check trait for the same types that a check macro wrote. An impl that the program
  writes by hand is therefore no repeat
  (`tests/ui/wiring/conflicting-wiring/check_entry_three_times.rs`).
- **What the check conflicts with decides the wording.** An impl that no check macro wrote, at the
  label of the error, is one by hand, and the `help` asks to remove it
  (`tests/ui/wiring/conflicting-wiring/check_entry_beside_impl_by_hand.rs`,
  `tests/ui/wiring/conflicting-wiring/check_entry_beside_impl_shapes.rs`). Otherwise the count tells
  the two kinds apart. A count of one is an entry that overlaps another one, as `ShowerComponent: T`
  beside `ShowerComponent: u8` (`tests/ui/wiring/conflicting-wiring/check_entries_that_overlap.rs`).
  When the caret is on the impl by hand, as it can be when a macro of the program writes it, rustc's
  error stays.
- **Of several check impls at the caret, the one that the message names is taken.** The macro can
  put the checks of a list of parameters on one key, and a macro of the program's own can write the
  tables of several contexts. rustc's message names the trait with its arguments, and the context.
  The decision compares each check with these. The own name of the check trait comes first, which
  tells the tables of one module apart. The printed context comes next, for tables of one name in
  two modules. The message leaves a parameter open, as in `Mall<_>`, so a context then fits by the
  name of its type. The component and the parameters come last. Where the message names no check
  exactly, a repeated entry comes before one that is listed once
  (`tests/ui/wiring/conflicting-wiring/check_entries_at_one_place.rs`,
  `tests/ui/wiring/conflicting-wiring/check_entries_repeated_at_one_place.rs`).
- **`CGP-E015` prints each type with its lifetimes,** as `&'static str` or `Borrowed<'a>`
  (`tests/ui/wiring/conflicting-wiring/check_entry_twice_type_forms.rs`).
- **`CGP-E016` compares the macro's last path segment,** so `cgp::prelude::check_components!` counts
  and a crate's own `table_check_components!` does not
  (`tests/ui/pass-through/own_check_components_macro.rs`). It reads both definitions' macros, from
  the caret and from rustc's earlier-definition label. A table colliding with a trait the program
  wrote therefore keeps rustc's error (`tests/ui/pass-through/own_trait_named_like_check_trait.rs`).
  The message names each table's macro. A name is read as derived only when both tables come from
  one macro and it carries that macro's prefix, `__Check` or `__CanUse`. The struct of a nested
  table, such as `UseDelegate<new AreaComponents { … }>`, stands on the name that the program
  writes. Two tables that each define it therefore keep rustc's error.
- **`CGP-E060`'s help offers only parameters that hold.** They are the `Params` of each
  `IsProviderFor` impl unifying with the check's component and context, fully resolved and not `()`,
  each kept only when `CanUseComponent` holds in the check impl's environment. A lifetime counts
  too: a provider for `'static` alone gives `Life<'static>`, and one for every lifetime gives
  nothing (`tests/ui/checks/check-trait-failure/checks/check_at_a_lifetime_parameter.rs`). Without
  any, the decision declines. It runs before the resolver, which declines the unit-parameter
  obligation (`tests/ui/checks/check-trait-failure/checks/generic_component_unit_params.rs`).
- **`CGP-E060` takes the context that the message names.** An entry without parameters stands alone
  at its key, unless one macro of the program writes the tables of several contexts. The first check
  there can then be one that passes, so the context of the unmet bound picks the check
  (`tests/ui/checks/check-trait-failure/checks/check_unit_params_by_one_macro.rs`).
- **`CGP-E062` reads every check of the context at the caret.** Where one macro of the program
  writes the tables of several contexts, the message names the one, as for `CGP-E060`
  (`tests/ui/checks/check-trait-failure/checks/check_of_non_component_by_one_macro.rs`). An entry
  with more parameters than keys puts a check of each key on each parameter, and a component among
  them can fail for a reason of its own. The decision therefore declines unless each check of the
  context there is of one type
  (`tests/ui/checks/check-trait-failure/checks/check_of_non_component_beside_others.rs`). The
  message names the type and not the text at the caret, which can be a parameter
  (`tests/ui/checks/check-trait-failure/checks/check_of_non_component_forms.rs`). The type prints
  as in rustc's messages, with a path where two types share a name. Two wrong keys of one name in
  one table would otherwise read as a repeat
  (`tests/ui/checks/check-trait-failure/checks/check_of_two_non_components_of_one_name.rs`).
- **`CGP-E062` reads an associated type as the type that it stands for.** That type can be a
  component's key, whose check fails for a reason of its own. An associated type that the program
  does not settle, such as `T::Key`, keeps rustc's error
  (`tests/ui/checks/check-trait-failure/checks/check_of_associated_type.rs`).
- **The check trait of a `#[check_providers]` table asserts `IsProviderFor` on the provider.** Each
  component's provider trait has that supertrait too, but names its own component there, where the
  check trait has a parameter. `CGP-E015` reads such a check with its provider.
- **All checks of one provider stand at its place in the attribute.** The message picks the entry,
  by its component and then its parameters. The context between them does not count, since rustc
  writes `App<u8>` for `App<T>` where the two impls overlap there. When the message has other
  parameters than any entry, as `(u8, u8)` for `(T, u8)` and `(u8, U)`, the report names the
  component alone. The same holds for the arguments of a key, as in `KeyedComponent<T>`
  (`tests/ui/wiring/conflicting-wiring/check_providers_conflict_shapes.rs`).
- **A provider that the attribute names twice is told by its two places,** and is reported once and
  not for each entry. Two mentions that a macro of the program writes with one argument share a
  place, and read as a repeated entry
  (`tests/ui/wiring/conflicting-wiring/check_providers_by_one_argument.rs`). Two providers that only
  overlap keep rustc's error
  (`tests/ui/wiring/conflicting-wiring/check_providers_that_overlap.rs`).
- **`CGP-E060` and `CGP-E062` leave a `#[check_providers]` table alone,** since they look for
  `CanUseComponent`
  (`tests/ui/checks/check-trait-failure/checks/check_providers_without_parameters.rs`,
  `tests/ui/checks/check-trait-failure/checks/check_of_non_component_beside_others.rs`).

## Tests

The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui). These tests cover this document:

- [`cargo-cgp-check-tables/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-check-tables/tests):
  each mistake's wording, and where the name of a check trait comes from. The decisions on a check
  that conflicts, on one without parameters, and on one that names no component run over programs
  given as lists, and the four stages over a diagnostic of the test's own.
- [`cargo-cgp-rustc-check-tables/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-check-tables/tests):
  which checks stand at a place, with their order, and which one an impl gives, how often a table
  lists an entry, whether two entries wire it, which macro wrote a definition or an impl, and the
  parameters at which a check would pass.
- [`cargo-cgp-rustc-check-impls/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-check-impls/tests):
  the check at the place of an entry, and which traits check a context or a provider.
- `tests/ui/wiring/conflicting-wiring/` and `tests/ui/checks/check-trait-failure/checks/`: the
  mistakes, end to end.

## Source

- [`cargo-cgp-rustc-check-tables`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-check-tables):
  the readers of the facts that the decisions ask for.
- [`cargo-cgp-rustc-check-impls`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-check-impls):
  the search for the check at a place, and for the supertrait that makes a trait a check trait.
- [`cargo-cgp-check-tables`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-check-tables):
  the classes, their wording, and their codes, with the decisions and the stages.
