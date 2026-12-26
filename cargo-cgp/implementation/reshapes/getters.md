# Getters

A `#[cgp_auto_getter]` or `#[cgp_getter]` method copies an owned return through `cgp-field`'s
`copy_value`, which requires `Copy`. A `String` return therefore fails with an `E0277` on
`String: Copy` at the attribute, which names neither the getter nor a fix. The reshape `[CGP-E071]`
names the getter and the type, with a `help` that returns a reference
(`tests/ui/uncataloged/implicit-arguments/getter_trait_owned_string.rs`).

The macro writes its `copy_value` calls with the attribute's span, so the caret and the calls share
one expansion. The stage runs only for an `E0277` on an unmet `Copy` bound whose note names a
function `copy_value`, so other errors skip the walk of the crate's bodies. The decision takes each
local call of `copy_value`, by `DefId`, whose span comes from the caret's expansion. The method that
holds the call gives a getter. A getter whose return type is `Copy`, by its impls or by the bounds
of the impl that copies it, is left out
(`tests/ui/uncataloged/implicit-arguments/getter_trait_mixed_owned_returns.rs`,
`tests/ui/uncataloged/implicit-arguments/getter_traits_declared_copy.rs`). These neighbours bound
the class:

- **Two getter traits:** each error names the getters of the trait at its caret alone
  (`tests/ui/uncataloged/implicit-arguments/getter_traits_two_owned_returns.rs`).
- **A getter component:** `#[cgp_getter]` writes its call in the impl of each provider that it gives
  the getter: `UseFields`, and for a trait with one getter `UseField` and `WithProvider`. The getter
  is read from the consumer trait's method, as the program wrote it, and is reported once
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
- **A type that depends on a parameter:** a type parameter, an abstract type, or the trait's own
  associated type may be `Copy`, and the message says so. The reader adds a bound on each such part
  of the return to the trait's bounds, and asks the solver again. It keeps the parts that the return
  cannot do without, so a `PhantomData<Key>` asks for nothing and a `Vec<Value>` cannot be helped
  (`tests/ui/uncataloged/implicit-arguments/getter_traits_generic_returns.rs`,
  `tests/ui/uncataloged/implicit-arguments/getter_components_generic_returns.rs`,
  `tests/ui/uncataloged/implicit-arguments/getter_traits_types_over_params.rs`). The help offers the
  bounds beside the reference, on the trait or on the trait's own `type`.
- **A tuple:** rustc's message ends in "is not satisfied in `(String, u8)`", which the gate takes
  too (`tests/ui/uncataloged/implicit-arguments/getter_traits_tuple_return.rs`).
- **Another bound at the attribute:** a type in a signature can need `Copy` itself, as `Limits<T>`
  with a `struct Limits<T: Copy>`. rustc reports it at the attribute, with a note on `Limits`, and
  the error stays
  (`tests/ui/uncataloged/implicit-arguments/getter_trait_return_over_bounded_param.rs`).

The `help` writes the getter with the parameters of the trait: its receiver, or the value of another
type and the tag that a getter can take
(`tests/ui/uncataloged/implicit-arguments/getter_traits_other_receivers.rs`). An abstract type reads
`Self::Name`, which the trait accepts whether it imports the type or has a supertrait. Under
`&mut self`, an `Option<String>` is lent as `Option<&mut str>`, since the macro does not accept
`Option<&str>` there (`tests/ui/uncataloged/implicit-arguments/getter_trait_mutable_option.rs`).

An `Option<String>` return reports `String: Copy` too, so the type in rustc's message does not pick
the getter. The return type is read from the trait's method
(`tests/ui/uncataloged/implicit-arguments/getter_trait_owned_option_string.rs`).

## Tests

The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui). These tests cover this document:

- [`cargo-cgp-getters/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-getters/tests):
  the wording, and the rustc phrasings of an unmet `Copy` bound and of its note. The decision runs
  over a program given as lists, and the stage over a diagnostic of the test's own.
- [`cargo-cgp-rustc-getters/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-getters/tests):
  which methods copy their return in what a macro call wrote, what their parameters are, and with
  which bounds a return is `Copy`.
- `tests/ui/uncataloged/implicit-arguments/`: the getters, end to end.

## Source

- [`cargo-cgp-rustc-getters`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-getters):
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
