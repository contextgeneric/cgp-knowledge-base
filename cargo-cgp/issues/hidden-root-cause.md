# Hidden root cause

This document catalogs the cases where `cargo-cgp`'s output lacks the root cause of an error, so
that no downstream processing could recover it. The test is *sufficiency*, not readability, which
[usability](usability.md) handles. An issue belongs here only when a fixture under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui) reproduces it.

## Open cases

These fixtures have `hidden` quality, because the output lacks their cause. In the first four, a
provider or a `#[cgp_fn]` reads a field that the context lacks, and rustc's error stays without the
field's name. The last two of them keep rustc's "no method named `greet`" `E0599`, which
[one anchor](../implementation/typed-resolution/call-site.md#methods-that-the-compiler-does-not-find)
reads by the type of the receiver alone:

- **A generic consumer called on a field access:** for `holder.app.encode(&1u32)`, only typeck could
  type the receiver, and the component's parameter rides in the call. rustc's `E0599` names the
  provider and `IsProviderFor`
  (`tests/ui/hidden/unsatisfied-dependency/generic_consumer_field_access_receiver.rs`).
- **A blanket-trait bound on a struct named only in a type:** `pub holder: Holder<App>` for a
  `Holder<T: GetName>` has no expression to read `App` from and no span on `App`'s definition.
  rustc's `E0277` says that `App` lacks `GetName`
  (`tests/ui/hidden/unsatisfied-dependency/cgp_fn_struct_bound_in_type.rs`).
- **A receiver without a type that the tool can read:** `self.app.greet()`, in a module that does
  not import the provider trait, calls the method on a field access, and `Rc<App>` is no context. A
  local variable of the type `App`, or an import of the provider trait, gets the cause
  (`tests/ui/hidden/unsatisfied-dependency/field_call_provider_trait_not_in_scope.rs`).
- **A receiver that only leads to a context:** `Guard` wires nothing and dereferences to `App`,
  whose provider lacks a field. The call means the trait of `App`, so the anchor declines rather
  than ask to wire `Guard`
  (`tests/ui/hidden/unsatisfied-dependency/call_through_deref_provider_trait_not_in_scope.rs`).
  Where one trait alone declares the method, the call-site anchor does ask to wire `Guard`. No
  fixture shows that one.

One is a call beside another mistake:

- **A wired component beside a key that does not resolve:** the key can stand for any key, so the
  compiler does not settle a lookup in that table. The tool keeps rustc's `E0599`, which asks for
  `IsProviderFor` on the context. The missing field shows once the key is right
  (`tests/ui/wiring/unresolved-wiring-name/wired_component_beside_unresolved_key.rs`,
  `tests/ui/wiring/unresolved-wiring-name/wired_component_beside_unresolved_key_in_generic_context.rs`).

Two are `#[cgp_auto_dispatch]` calls:

- **An async method's future that is not `Send`:** on the pinned nightly, rustc's `E0277` names
  neither the payload whose future holds an `Rc` nor the `.await`. It also suggests removing the
  call (`tests/ui/uncataloged/macro-defects/auto_dispatch_async_future_not_send.rs`).
- **A payload whose own impl fails deeper:** `Labelled<T>` implements the trait only for
  `T: Display`, and the variant holds `Labelled<Opaque>`. The walk stops at the payload's bound,
  `[CGP-E117]`, and does not descend the payload's own impl, so the output loses rustc's
  `Opaque: Display`
  (`tests/ui/hidden/unsatisfied-dependency/auto_dispatch_payload_impl_fails_deeper.rs`).

Two are needs of a request type, or of another type that is no context. The walk
[names a field](../implementation/typed-resolution/walk.md#which-obligations-the-walk-follows) that
the getter itself requires there, and stops at these
(`tests/ui/checks/check-trait-failure/fields/request_field_behind_second_trait.rs`):

- **A field behind a second trait:** the provider asks for `Login: HasOwner`, whose impl requires
  `Login: HasUser`, which reads the missing field. The message ends at `HasOwner`, `[CGP-E117]`, and
  rustc's `E0277` names the `HasField` bound.
- **A field read as a `&str` that is no text:** a `#[cgp_fn]` on the request reads `user`, a `u64`,
  as `#[implicit] user: &str`. The message ends at the function's trait, and rustc's `E0277` says
  that `u64: AsRef<str>` is not satisfied.

One is behind a limit of the tool:

- **A cause at the end of a long lookup:** a lookup that uses up a list reaches the walk's depth cap
  after some sixty steps, and
  [is given up](../implementation/typed-resolution/walk.md#ending-a-branch-early). When its last
  provider lacks a field, rustc's `E0275` stays, and asks for a higher recursion limit. With that
  limit, rustc says that the check does not hold, and the tool still gives up before the field
  (`tests/ui/wiring/wiring-cycle/long_lookup_that_lacks_a_field.rs`). A list whose state doubles at
  each step is given up for its size after about twenty steps, with the same result. So is a lookup
  that asks for the rest of its list in two branches
  (`tests/ui/wiring/wiring-cycle/long_lookup_in_two_branches_lacks_a_field.rs`).

One is a second mistake behind a reported one:

- **A need of a provider behind a mistake in its impl, for a check with a type parameter:** the
  header of the provider derives another component's name, `check_components!` checks `<T> App<T>`,
  and `App<T>` also lacks a field. rustc's `E0277` on the check does not name the field. The tool
  [searches no causes](usability.md#checks) for such a check, and
  drops it as a consequence of the `[CGP-E070]`. The same holds behind a `[CGP-E039]`. The field
  shows once the impl is fixed
  (`tests/ui/wiring/unresolved-wiring-name/provider_header_names_another_struct_generic_check.rs`).

A namespace inheritance cycle produces no diagnostic at all, but because the compiler accepts it,
not because a cause is suppressed ([usability](usability.md#cycles-and-long-lookups)).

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

A
[semantic error](https://github.com/contextgeneric/cargo-cgp/blob/main/AGENTS.md#what-the-tool-is-for)
belongs here when its cause survives *both* flags or the tool's rewrite loses it. Its fixture, of
`hidden` quality and in its error class's directory, proves that the text lacks the cause. The
catalog's [hidden-versus-surfaced axis](../../cgp/errors/README.md#hidden-and-surfaced-causes) is
the same distinction from the CGP side.
