# Entry generics

A wiring entry or registration that declares a generic parameter its key never uses fails with an
`E0207`. The compiler reports it through the items that the macro generates. Its error therefore
names those items and offers a fix that does not apply. Each mistake is recognized from the
generated items at the caret, by a detector under
[`detect::structural`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-driver/src/detect/structural):

| Code | Mistake | Error, and what makes it safe |
| --- | --- | --- |
| `CGP-E017` | A `for` loop whose key skips its variable | `E0207` on a loop-generated entry |
| `CGP-E018` | A `#[default_impl]` on a generic provider impl | `E0207` on a registration impl |
| `CGP-E019` | A wiring entry whose key skips its generic parameters | `E0207` on an entry nothing binds |

These corners need care:

- **`CGP-E019` tells a namespace entry from a registration,** since a `#[default_impl]` copies its
  provider impl's parameters: an entry is the only impl declaring its parameter. An entry bounded by
  a lookup trait on the parameter is a `for` loop's.
- **`CGP-E018` does not tell them apart, and its detector runs first.** A namespace entry whose
  provider does not use the parameter is therefore
  [reported as a registration](../../issues/usability.md#errors-needing-new-classes-or-walks).
- **One mistake can produce several `E0207`s,** a loop's two variables or a parameter in each impl
  an entry lowers to, so each is reported once.
- **The `E0207` detectors print a type by its own name,** rather than through the trimmed-paths map.
  An `E0207` comes before any type was printed with trimmed paths. The first such print records
  itself on the diagnostic context, whose lock the emitter holds. The name drops a qualifier, so a
  key written `std::io::Error` reads `Error` in these messages.
- **`CGP-E018` counts type parameters alone,** so a const parameter or a lifetime of the provider
  struct reads as unused
  (`tests/ui/wiring/unconstrained-generic/default_impl_const_parameter.rs`,
  `tests/ui/wiring/unconstrained-generic/default_impl_lifetime_parameter.rs`). `CGP-E019` counts
  type and const parameters, and leaves an entry's lifetime to rustc.
- **`CGP-E018` takes a redirect for a provider** when a namespace entry never uses its parameter
  (`tests/ui/wiring/unconstrained-generic/namespace_redirect_unused_generic.rs`). `CGP-E019` tells
  the two apart, and leaves the lifetimes out of the provider that it names
  (`tests/ui/wiring/unconstrained-generic/entry_provider_lifetime.rs`).
- **`CGP-E019` counts a bound on the entry's own impl,** which rustc does not. A parameter that only
  such a bound names keeps rustc's error
  (`tests/ui/wiring/unconstrained-generic/entry_bound_on_itself.rs`).
- **A loop in a `cgp_namespace!` body keeps rustc's errors.** `CGP-E017` reads a context's entries
  alone, and `CGP-E019` leaves a loop's own variable
  (`tests/ui/wiring/unconstrained-generic/for_loop_unreported_keys.rs`).

## Tests

The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui). These tests cover this document:

- [`cargo-cgp-entry-generics/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-entry-generics/tests):
  each mistake's wording.
- `tests/ui/wiring/unconstrained-generic/`: the mistakes, end to end.

## Source

- [`detect/structural/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-driver/src/detect/structural):
  the detectors `loop_key`, `default_impl`, and `entry_parameters`.
- [`cargo-cgp-entry-generics`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-entry-generics):
  the classes, their wording, and their codes.
