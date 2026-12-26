# Hidden root cause

This document catalogs the cases where `cargo-cgp`'s output lacks the root cause of an error, so
that no downstream processing could recover it. The test is *sufficiency*, not readability, which
[usability](usability.md) handles. An issue belongs here only when a fixture under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui) reproduces it.

## Open cases

These fixtures have `hidden` quality, because the output lacks their cause. These keep rustc's
error:

- **A `#[cgp_fn]` trait required by a struct's bound:** building `Holder(app)` for a
  `Holder<T: GetName>`, or one whose `where` clause bounds `T`, keeps rustc's `E0277`. That error
  says that `App` does not implement `GetName`, and it never names the missing `name` field
  (`tests/ui/hidden/unsatisfied-dependency/cgp_fn_struct_bound.rs`,
  `tests/ui/hidden/unsatisfied-dependency/cgp_fn_struct_where_bound.rs`).
- **A `#[cgp_fn]` method on a tuple struct that lacks the named field:**
  `Person(String::new()).greet()` keeps rustc's "no method named `greet`" `E0599`, which names
  neither the field nor the trait's bound
  (`tests/ui/checks/check-trait-failure/fields/tuple_struct_named_field.rs`).
- **A consumer method called where the provider trait is not in scope:** a module that imports
  `CanGreet` and not `Greeter` gets rustc's "no method named `greet`" `E0599`, which no anchor for a
  consumer call reads. The error names the unmet `IsProviderFor` bound and not the missing field. A
  check of the wiring names the field
  (`tests/ui/hidden/unsatisfied-dependency/consumer_call_provider_trait_not_in_scope.rs`). The same
  holds for a component that is not wired
  (`tests/ui/hidden/unsatisfied-dependency/unwired_consumer_call_provider_trait_not_in_scope.rs`), and
  for a `#[cgp_fn]` method that shares its name with a trait which is not imported
  (`tests/ui/hidden/unsatisfied-dependency/method_call_with_one_of_two_traits_in_scope.rs`).

Two are `#[cgp_auto_dispatch]` calls:

- **An async method's future that is not `Send`:** on the pinned nightly, rustc's `E0277` names
  neither the payload whose future holds an `Rc` nor the `.await`. It also suggests removing the
  call (`tests/ui/uncataloged/macro-defects/auto_dispatch_async_future_not_send.rs`).
- **A payload whose own impl fails deeper:** `Labelled<T>` implements the trait only for
  `T: Display`, and the variant holds `Labelled<Opaque>`. The walk stops at the payload's bound,
  `[CGP-E117]`, and does not descend the payload's own impl, so the output loses rustc's
  `Opaque: Display`
  (`tests/ui/hidden/unsatisfied-dependency/auto_dispatch_payload_impl_fails_deeper.rs`).

One is a bound that the tool replaces with another cause:

- **A hand-written entry of a table without parameters, whose bound is unmet:** the impl of
  `DelegateComponent<GreeterComponent>` for `Bundle` asks for the entry of `SpareComponent`. rustc's
  `E0277` on the impl names that missing entry. The tool says there that `Bundle` lacks wiring for
  `GreeterComponent`, which is the entry that the impl writes. A check of the context passes, so no
  other error names the cause. For a table with a parameter, the error is on the use of the entry,
  and gets its `[CGP-E114]`
  (`tests/ui/checks/check-trait-failure/missing-wiring/entry_bound_without_parameter.rs`).

These get a report with a wrong cause:

- **A wired component beside a key that does not resolve:** `App` wires `GreeterComponent`, lacks a
  field that the provider reads, and also has an entry for an undeclared `LostComponent`. The
  compiler can say neither yes nor no to a lookup in such a table, and the tool takes the answer for
  an absent entry. A call of the component gets a `[CGP-E001]` that `GreeterComponent` is not wired
  (`tests/ui/wiring/unresolved-wiring-name/wired_component_beside_unresolved_key.rs`,
  `tests/ui/wiring/unresolved-wiring-name/wired_component_beside_unresolved_key_in_generic_context.rs`).
- **A context with a longer name than a type of the provider's body:** a call by path or a generic
  function's bound names the type that the method returns as the context, as
  [usability](usability.md#errors-no-anchor-or-classifier-reaches) describes for a struct literal
  (`tests/ui/hidden/unsatisfied-dependency/path_call_long_argument_name.rs`,
  `tests/ui/hidden/unsatisfied-dependency/bound_call_long_argument_name.rs`).
- **A long lookup that ends, read as one that does not:** a lookup that uses up a list reaches the
  depth cap after some sixty steps. When its last provider lacks a field, a `[CGP-E021]` says that
  it never resolves, where rustc asks for a higher recursion limit
  (`tests/ui/wiring/wiring-cycle/long_lookup_that_lacks_a_field.rs`,
  `tests/ui/wiring/wiring-cycle/long_lookup_in_two_branches_lacks_a_field.rs`). A list whose state
  doubles at each step is cut by its size after about twenty steps, and rustc's error then stays
  without the cause. No fixture shows that one.

One is a second mistake behind a reported one:

- **A need of a provider behind a mistake in its impl, for a check with a type parameter:** the
  header of the provider derives another component's name, `check_components!` checks `<T> App<T>`,
  and `App<T>` also lacks a field. rustc's `E0277` on the check does not name the field. The tool
  [searches no causes](usability.md#errors-no-anchor-or-classifier-reaches) for such a check, and
  drops it as a consequence of the `[CGP-E070]`. The same holds behind a `[CGP-E039]`. The field
  shows once the impl is fixed
  (`tests/ui/wiring/unresolved-wiring-name/provider_header_names_another_struct_generic_check.rs`).

One is a mismatch that the tool misnames:

- **A field of another type under a tag of the program's own:** a provider requires
  `HasField<Volume, Value = u64>` of a context that implements `HasField<Volume>` by hand with a
  `u32`. The field causes read a field that a `Symbol!` or an `Index` names, so the tool takes the
  requirement for an ordinary bound. It says that `App: HasField<Volume>` is not satisfied, although
  it is, and drops both types from rustc's `E0271`
  (`tests/ui/checks/check-trait-failure/field-types/own_tag_field_type_mismatch.rs`).

A namespace inheritance cycle produces no diagnostic at all, but because the compiler accepts it,
not because a cause is suppressed ([usability](usability.md#errors-the-tool-cannot-settle)).

A cause can be hidden in two ways, and each needs a different flag: the compiler **never computed
it**, a trait-solver problem, or it computed the cause and **elided it while printing**, a
diagnostic-printing problem. Both flags are in
[Architecture](../implementation/architecture.md#the-flow-of-a-diagnostic), and
[rustc diagnostic internals](../implementation/rustc-diagnostic-internals.md) maps the printing
side.

### Uncomputed causes

This kind is a wiring mistake exercised by a direct consumer-method call, where the compiler reports
only that a method's bounds are unsatisfied (`E0599`) without ever naming the failed dependency. On
that path the *default* solver's method-resolution heuristic stops at the provider trait and does
not compute the real missing leaf bound at all, so no amount of text processing could recover it,
since the leaf was never in the diagnostic. `cargo-cgp` defeats this by injecting
`-Znext-solver=globally`, which descends to the leaf and even renders CGP's own "add
`#[derive(HasField)]`" hint. The fixture for that path,
`tests/ui/hidden/unsatisfied-dependency/unsatisfied_dependency.rs`, demonstrates the recovered
cause, and since the typed resolver also presents it as a `[CGP-E001]` headline over a `root cause:`
note, it has `acceptable` quality rather than `usability`.

### Elided field names

This kind is a field name the compiler prints with a character missing, so the name cannot be read
back from the diagnostic. When a provider needs a field the context lacks and the context has a
*near-miss* field, rustc reports the unmet bound through its two-line "similar impl exists" hint
and, in that hint, diffs the two `HasField` symbols and replaces every generic argument they share
with `_`. In `tests/ui/checks/check-trait-failure/fields/base_area_1.rs` a `Rectangle` that has
`width` but not `height` makes the two symbols share the character `'h'`, and that shared `'h'` is
collapsed to `_` in *both* names (`h,e,i,g,_,t` for `height`), so without the flag below the field
name is absent from the text, not merely encoded. `cargo-cgp` defeats this by injecting `--verbose`,
which turns off the compiler's matching-argument elision (along with two related compressions) so
the full `Symbol` always prints. That fixture, too, has `acceptable` quality, because the typed
resolver reads the field name straight from the `Symbol!` and states it plainly.

## What a new case would look like

A wiring mistake belongs here when its cause survives *both* flags or the tool's rewrite loses it.
Its fixture, of `hidden` quality and in its error class's directory, proves that the text lacks the
cause. The catalog's
[hidden-versus-surfaced axis](../../cgp/errors/README.md#hidden-and-surfaced-causes) is the same
distinction from the CGP side.
