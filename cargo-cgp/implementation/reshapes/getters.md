# Getters

A `#[cgp_auto_getter]` or `#[cgp_getter]` method copies an owned return through `cgp-field`'s
`copy_value`, which requires `Copy`. A `String` return therefore fails with an `E0277` on
`String: Copy` at the attribute, which names neither the getter nor a fix. The reshape `[CGP-E071]`
names the getter and the type, with a `help` that returns a reference
(`tests/ui/uncataloged/implicit-arguments/getter_trait_owned_string.rs`).

The macro writes its `copy_value` calls with the attribute's span, so the caret and the calls share
one expansion. The stage runs only for an `E0277` on an unmet `Copy` bound, so other errors skip the
walk of the crate's bodies. The decision takes each local call of `copy_value`, by `DefId`, whose
span comes from the caret's expansion. The method that holds the call gives a getter. A getter whose
return type is `Copy` is left out
(`tests/ui/uncataloged/implicit-arguments/getter_trait_mixed_owned_returns.rs`). These neighbours
bound the class:

- **Two getter traits:** each error names the getters of the trait at its caret alone
  (`tests/ui/uncataloged/implicit-arguments/getter_traits_two_owned_returns.rs`).
- **A getter component:** `#[cgp_getter]` writes its call in the impl of each provider that it gives
  the getter: `UseFields`, and for a trait with one getter `UseField` and `WithProvider`. The method
  of the provider trait names the getter, which is reported once
  (`tests/ui/uncataloged/implicit-arguments/getter_component_owned_string.rs`). A context that wires
  and checks the component gets no error of its own
  (`tests/ui/uncataloged/implicit-arguments/getter_component_owned_string_wired.rs`).
- **A renamed macro:** a getter is known by its `copy_value` call and not by the macro's name. So
  one under a renamed import gets its `[CGP-E071]`
  (`tests/ui/uncataloged/implicit-arguments/getter_traits_under_renamed_macros.rs`).
- **A program's own call:** a call that no macro wrote keeps the program's span, so rustc's error
  stays (`tests/ui/pass-through/copy_value_called_by_hand.rs`). A program's own macro that calls
  `copy_value` counts as a getter's in the method of an impl of a trait
  (`tests/ui/pass-through/getter_return_copied_by_program_macro.rs`), and is left
  elsewhere (`tests/ui/pass-through/copy_value_called_by_macro.rs`). One in the default that a
  trait gives does not count.
- **Several traits by one macro call:** the calls are compared by their outermost macro call, so
  each error names the getters of all of them
  (`tests/ui/uncataloged/implicit-arguments/getter_traits_by_one_macro.rs`).
- **A type that depends on a parameter:** a type parameter, an abstract type, or a lifetime of the
  trait leaves the getter out, since only a use of the trait settles whether it is `Copy`
  (`tests/ui/uncataloged/implicit-arguments/getter_traits_generic_returns.rs`).
- **A tuple:** rustc's message ends in "is not satisfied in `(String, u8)`", which the gate does not
  take, so rustc's error stays
  (`tests/ui/uncataloged/implicit-arguments/getter_traits_tuple_return.rs`).

An `Option<String>` return reports `String: Copy` too, so the type in rustc's message does not pick
the getter. The return type is read from the trait's method
(`tests/ui/uncataloged/implicit-arguments/getter_trait_owned_option_string.rs`).

## Tests

The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui). These tests cover this document:

- [`cargo-cgp-getters/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-getters/tests):
  the wording, and the rustc phrasing of an unmet `Copy` bound. The decision runs over a program
  given as lists, and the stage over a diagnostic of the test's own.
- [`tests/driver/getter_copies.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/tests/driver/getter_copies.rs):
  which methods copy their return in what a macro call wrote, and which types are `Copy`.
- `tests/ui/uncataloged/implicit-arguments/`: the getters, end to end.

## Source

- [`detect/getter_copy.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/detect/getter_copy.rs):
  the readers that answer the decision's facts.
- [`cargo-cgp-rustc-bodies`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-bodies):
  the search through a program's bodies.
- [`cargo-cgp-borrow-shape`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-borrow-shape):
  the borrowed form that the `help` names.
- [`cargo-cgp-rustc-borrow-shape`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-borrow-shape):
  the reading of that form from a type.
- [`cargo-cgp-getters`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-getters):
  the class, its wording, its code, the match of an unmet `Copy` bound's message, the decision, and
  the stage.
