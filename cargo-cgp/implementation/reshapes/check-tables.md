# Check tables

The compiler rejects a mistake in the shape of a `check_components!` or
`delegate_and_check_components!` table through the items that the macro generates. Its error
therefore names those items and offers a fix that does not apply. Each mistake is recognized from
the generated items at the caret, by a detector under
[`detect::structural`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-driver/src/detect/structural):

| Code | Mistake | Error, and what makes it safe |
| --- | --- | --- |
| `CGP-E015` | A check entry listed twice | `E0119` on two impls of a check trait; rustc's carets stay |
| `CGP-E016` | Two check tables sharing a check-trait name | `E0428` during name resolution, so only the span's expansion data is read |
| `CGP-E060` | A check entry naming no parameters for a component that takes some | `E0277` at a check impl asserting `CanUseComponent<Marker, ()>` |

These corners need care:

- **`CGP-E015` is a `check_components!` table's.** A `delegate_and_check_components!` table that
  lists an entry twice wires it twice too. The check impls' `E0119` then restates the `[CGP-E010]`
  and is dropped. The impl's macro is read from its span
  (`tests/ui/wiring/conflicting-wiring/delegate_and_check_entry_twice.rs`).
- **An entry listed three times is reported once.** rustc gives an `E0119` for each check impl after
  the first, and the stage drops a mistake that it already reported
  (`tests/ui/wiring/conflicting-wiring/check_entry_three_times.rs`).
- **`CGP-E016` compares the macro's last path segment,** so `cgp::prelude::check_components!` counts
  and a crate's own `table_check_components!` does not
  (`tests/ui/pass-through/own_check_components_macro.rs`). It reads both definitions' macros, from
  the caret and from rustc's earlier-definition label. A table colliding with a trait the program
  wrote therefore keeps rustc's error (`tests/ui/pass-through/own_trait_named_like_check_trait.rs`).
  The message names each table's macro. A name is read as derived only when both tables come from
  one macro and it carries that macro's prefix, `__Check` or `__CanUse`.
- **`CGP-E060`'s help offers only parameters that hold.** They are the `Params` of each
  `IsProviderFor` impl unifying with the check's component and context, fully resolved and not `()`,
  each kept only when `CanUseComponent` holds in the check impl's environment. Without any, the
  detector declines. It runs before the resolver, which declines the unit-parameter obligation
  (`tests/ui/checks/check-trait-failure/checks/generic_component_unit_params.rs`).
- **A `#[check_providers]` table is out of reach.** Its check trait asserts `IsProviderFor` on the
  provider, and both `CGP-E015` and `CGP-E060` look for `CanUseComponent`
  (`tests/ui/wiring/conflicting-wiring/check_providers_entry_twice.rs`,
  `tests/ui/checks/check-trait-failure/checks/check_providers_without_parameters.rs`).

## Tests

The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui). These tests cover this document:

- [`cargo-cgp-check-tables/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-check-tables/tests):
  each mistake's wording.
- `tests/ui/wiring/conflicting-wiring/` and `tests/ui/checks/check-trait-failure/checks/`: the
  mistakes, end to end.

## Source

- [`detect/structural/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-driver/src/detect/structural):
  the detectors `duplicate_check`, `duplicate_check_trait`, and `unit_parameters`.
- [`cargo-cgp-check-tables`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-check-tables):
  the classes, their wording, and their codes.
