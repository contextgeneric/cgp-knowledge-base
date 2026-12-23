# Check tables

A mistake in the shape of a `check_components!` or `delegate_and_check_components!` table is
reworded over the table's entries.

Some mistakes are in the shape of what a macro was given, and the compiler rejects them through the
generated items, so its error names those items and offers a fix that does not apply. Each shape is
recognized from the generated items at the caret, by a detector under
[`detect::structural`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-driver/src/detect/structural):

| Code | Mistake | Error, and what makes it safe |
| --- | --- | --- |
| `CGP-E015` | A check entry listed twice | `E0119` on two impls of a check trait; rustc's carets stay |
| `CGP-E016` | Two check tables sharing a check-trait name | `E0428` during name resolution, so only the span's expansion data is read |
| `CGP-E060` | A check entry naming no parameters for a component that takes some | `E0277` at a check impl asserting `CanUseComponent<Marker, ()>` |

These corners need care:
- **`CGP-E015` is a `check_components!` table's.** A `delegate_and_check_components!` table that
  lists an entry twice wires it twice too, so the check impls' `E0119` restates the `[CGP-E010]`
  and is dropped, the impl's macro read from its span
  ([`delegate_and_check_entry_twice`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/delegate_and_check_entry_twice.rs)).
- **`CGP-E016` compares the macro's last path segment,** so `cgp::prelude::check_components!` counts
  and a crate's own `table_check_components!` does not
  ([`own_check_components_macro`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/pass-through/own_check_components_macro.rs)).
  It reads both definitions' macros, from the caret and from rustc's earlier-definition label, so a
  table colliding with a trait the program wrote keeps rustc's error
  ([`own_trait_named_like_check_trait`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/pass-through/own_trait_named_like_check_trait.rs)),
  and the message names each table's macro. A name is read as derived only when both tables come
  from one macro and it carries that macro's prefix, `__Check` or `__CanUse`.
- **`CGP-E060`'s help offers only parameters that hold.** They are the `Params` of each
  `IsProviderFor` impl unifying with the check's component and context, fully resolved and not `()`,
  each kept only when `CanUseComponent` holds in the check impl's environment. With none, the
  detector declines. It runs before the resolver, which declines the unit-parameter obligation
  ([`generic_component_unit_params`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/checks/generic_component_unit_params.rs)).

## Tests

- [`tests/ui/wiring/conflicting-wiring/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/wiring/conflicting-wiring) and
  [`tests/ui/checks/check-trait-failure/checks/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/checks/check-trait-failure/checks):
  the mistakes, end to end.

## Source

- [`detect/structural/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-driver/src/detect/structural):
  the detectors `duplicate_check`, `duplicate_check_trait`, and `unit_parameters`.
