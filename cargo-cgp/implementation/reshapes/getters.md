# Getters

A `#[cgp_auto_getter]` or `#[cgp_getter]` method copies an owned return through `cgp-field`'s
`copy_value`, which requires `Copy`. A `String` return therefore fails with an `E0277`
on `String: Copy` at the attribute, which names neither the getter nor a fix. The reshape
`[CGP-E071]` names the getter and the type, with a `help` that returns a reference
([`getter_trait_owned_string`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/uncataloged/implicit-arguments/getter_trait_owned_string.rs)).

The macro writes its `copy_value` calls with the attribute's span, so the caret and the calls share
one expansion. The stage runs only for an `E0277` on an unmet `Copy` bound, so other errors skip
the walk of the crate's bodies. The detector takes each local call of `copy_value`, by
`DefId`, whose span comes from the caret's expansion. The method that holds the call gives a getter.
A getter whose return type is `Copy` is left out
([`getter_trait_mixed_owned_returns`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/uncataloged/implicit-arguments/getter_trait_mixed_owned_returns.rs)).
These neighbours bound the detector:

- **Two getter traits:** each error names the getters of the trait at its caret alone
  ([`getter_traits_two_owned_returns`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/uncataloged/implicit-arguments/getter_traits_two_owned_returns.rs)).
- **A getter component:** `#[cgp_getter]` writes its call in a `UseFields` impl, whose provider
  trait's method names the getter
  ([`getter_component_owned_string`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/uncataloged/implicit-arguments/getter_component_owned_string.rs)).
- **A program's own call:** the call keeps the program's span, so rustc's error stays
  ([`copy_value_called_by_hand`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/pass-through/copy_value_called_by_hand.rs)).

An `Option<String>` return reports `String: Copy` too, so the type in rustc's message does not pick
the getter. The return type is read from the trait's method
([`getter_trait_owned_option_string`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/uncataloged/implicit-arguments/getter_trait_owned_option_string.rs)).

## Tests

- [`tests/ui/uncataloged/implicit-arguments/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/uncataloged/implicit-arguments):
  the getters, end to end.

## Source

- [`detect/getter_copy.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/detect/getter_copy.rs):
  the detector.
