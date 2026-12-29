# Entry generics

A wiring entry or registration that declares a generic parameter its key never uses fails with an
`E0207`. The compiler reports it through the items that the macro generates. Its error therefore
names those items and offers a fix that does not apply. Each mistake is recognized from the
generated items at the caret, by a stage of its own:

| Code | Mistake | Error, and what makes it safe |
| --- | --- | --- |
| `CGP-E017` | A `for` loop whose key skips its variable | `E0207` on a loop-generated entry |
| `CGP-E018` | A `#[default_impl]` on a generic provider impl | `E0207` on a registration impl |
| `CGP-E019` | A wiring entry whose key skips its generic parameters | `E0207` on an entry nothing binds |

These corners need care:

- **`CGP-E019` tells a namespace entry from a registration,** since a `#[default_impl]` copies its
  provider impl's parameters: an entry is the only impl declaring its parameter. An entry bounded by
  a lookup trait on the parameter is a `for` loop's. The stage of `CGP-E018` runs first, and takes a
  registration by the same test: the impl of its provider declares the parameter too
  (`tests/ui/wiring/unconstrained-generic/namespace_entry_unused_generic.rs`).
- **A repeat is known by its entry.** One mistake can produce several `E0207`s: a loop's two
  variables, or a parameter in each impl that an entry lowers to. The decision takes the same impl
  for all of them, and the stages remember each reported mistake with that impl. An equal mistake
  in another entry gets its own error, such as that of a second context with the same name
  (`tests/ui/wiring/unconstrained-generic/same_mistake_in_two_entries.rs`).
- **The `E0207` decisions print a type by its own name,** rather than through the trimmed-paths map.
  An `E0207` comes before any type was printed with trimmed paths. The first such print records
  itself on the diagnostic context, whose lock the emitter holds. The name drops a qualifier, so a
  key written `std::io::Error` reads `Error` in these messages.
- **A lifetime counts when the entry's value uses it.** rustc rejects an unbound type or constant in
  every impl, and an unbound lifetime only when an associated type names it. `unbound_params`
  applies the same rule (`tests/ui/wiring/unconstrained-generic/entry_lifetime_shapes.rs`).
- **The help follows the kind of the parameter.** `CGP-E019` asks for a type, a value, or a lifetime
  in place of each. `CGP-E018` puts the key in place of a type that the provider struct names, and
  asks for one value or one lifetime in place of any other
  (`tests/ui/wiring/unconstrained-generic/default_impl_parameter_kinds.rs`).
- **A provider is quoted only when its text shows the lifetime.** The compiler prints a reference
  without its lifetime, so for `GreetWith<&'a u8>` the help points at where the entry uses it.
- **A redirect is never named as a provider,** since the program does not write `RedirectLookup`
  (`tests/ui/wiring/unconstrained-generic/namespace_redirect_unused_generic.rs`).
- **A bound on the entry itself binds nothing.** An entry by hand can ask for its own `Delegate`,
  and the reader leaves such a bound out, as the compiler does. The same bound on another entry
  counts (`tests/ui/wiring/unconstrained-generic/entry_bound_on_itself_shapes.rs`).
- **A bound on an associated type binds the parameters on its right,** once those in its own types
  are bound, whichever bound comes first
  (`tests/ui/wiring/unconstrained-generic/hand_written_entry_parameters.rs`).
- **`CGP-E017` tries every entry at the place of the loop's variables,** which the entries of one
  loop share. It names the first key that skips the variable and has a wording
  (`tests/ui/wiring/unconstrained-generic/for_loop_several_keys.rs`,
  `tests/ui/wiring/unconstrained-generic/for_loop_later_keys.rs`).
- **Two calls of one macro are told apart by the expansion.** What the calls write shares a range,
  so the impls of the call that the caret comes from stand first. Each error then names what its own
  call wrote (`tests/ui/wiring/unconstrained-generic/for_loops_by_one_macro.rs`,
  `tests/ui/wiring/unconstrained-generic/unused_generics_by_one_macro.rs`).
- **A loop over a table that the tool takes for no namespace reads as an entry.** It gets a
  `CGP-E019`, which names the loop's variables. Only a trait that a program writes by hand can be
  such a table, when its entries are for types alone, as [the
  recognizers](../typed-resolution/recognizers.md#namespaces) describe
  (`tests/ui/wiring/unconstrained-generic/for_loop_hand_written_table.rs`).
- **A loop in a `cgp_namespace!` body is named by its namespace.** Its entries are impls of the
  namespace for the key, as a registration is, so `CGP-E017` leaves a registration out by the test
  that `CGP-E019` uses (`tests/ui/wiring/unconstrained-generic/for_loops_in_a_namespace.rs`).
- **A key that is a type with a parameter reads by the parameter's name,** as `Wrap<U>`, in each of
  the three codes
  (`tests/ui/wiring/unconstrained-generic/generic_type_key_unused_parameter.rs`,
  `tests/ui/wiring/unconstrained-generic/for_loop_generic_key_and_namespace.rs`).

## Tests

The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui). These tests cover this document:

- [`cargo-cgp-entry-generics/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-entry-generics/tests):
  each mistake's wording, and which parameters of an impl nothing binds. The three decisions run
  over programs given as lists, and the stages over a diagnostic of the test's own.
- [`cargo-cgp-rustc-entry-generics/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-entry-generics/tests):
  which impls declare a parameter at a place and in which order, what bounds and binds the
  parameters of an impl, and how a namespace reads by the own names of its types.
- `tests/ui/wiring/unconstrained-generic/`: the mistakes, end to end.

## Source

- [`cargo-cgp-rustc-entry-generics`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-entry-generics):
  the readers of the facts that the decisions ask for.
- [`cargo-cgp-rustc-keys`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-keys)
  and [`cargo-cgp-rustc-wiring-entries`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-wiring-entries):
  the text of a key, a type, and a namespace, and what an entry maps its key to.
- [`cargo-cgp-entry-generics`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-entry-generics):
  the classes, their wording, and their codes, with the decisions and the stages.
