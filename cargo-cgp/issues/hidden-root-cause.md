# Hidden root cause

This document catalogs the cases where `cargo-cgp`'s output lacks the root cause of an error, so that no
downstream processing could recover it. The test is *sufficiency*, not readability, which
[usability](usability.md) handles. An issue belongs here only when a fixture under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui) reproduces it.

## Open cases

Two fixtures of builder steps have `hidden` quality, because the output lacks their cause:

- **A step out of order, called through its trait path:**
  `BuildDatabase::build_database(App::builder())` takes `[CGP-E003]`. The call-site anchor types
  `App::builder()` as `App` rather than as its partial record, so the tree blames an `UpdateField`
  bound on `App` for `database`. rustc's `HasField` for `config`, the real cause, is missing from
  the output
  ([`builder_step_before_its_field_qualified`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_step_before_its_field_qualified.rs)).
  The fix is in the anchor's typing of `builder()`, whose result is the partial record.
- **A step whose provider reads an unbuilt field:** the `E0599` names the provider's unmet
  `IsProviderFor` on the partial record but not the field it reads, under the next-generation solver
  as well
  ([`builder_step_provider_reads_unbuilt_field`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_step_provider_reads_unbuilt_field.rs)).
  A walk from the step's method call, as the call-site anchor does for a consumer method, would
  reach the field.

A raiser with a context has `hidden` quality too, because the tree names a cause that nothing in
the program requires:

- **No raiser with a context beside an incomplete plain raiser:** a `#[handle_error]` method with a
  receiver requires `CanRaiseErrorWithContext<ParseIntError>`. The context wires no
  `ErrorRaiserWithContextComponent`, and it opens `ErrorRaiserComponent` with an entry for
  `ParseIntError` alone. The tree starts at `CanRaiseError<ParseIntError>` and ends at the missing
  `@ErrorRaiserComponent.String`. The missing component with a context, which plain rustc names, is
  absent from the output
  ([`raiser_with_context_unwired_beside_partial_raiser`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/raiser_with_context_unwired_beside_partial_raiser.rs)).
  Without the `open` statement, or with the plain raiser complete, the tool names the missing
  component.

Three `#[cgp_auto_dispatch]` fixtures have `hidden` quality, because the output lacks their cause:

- **A payload without the trait, through a generic bound:** the tree follows the trait's blanket
  impl for the payload rather than the walk. It blames the payload's missing `HasFields`, with a
  help to derive it, and the cause, the payload's missing impl, is absent
  ([`auto_dispatch_payload_missing_impl_generic_bound`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/auto_dispatch_payload_missing_impl_generic_bound.rs)).
- **An enum without the derive, through a generic bound:** rustc's `E0277` on `Shape: HasArea`
  stays, with a help that the trait is implemented for a payload. No line names the missing
  `#[derive(CgpData)]`
  ([`auto_dispatch_missing_derive_generic_bound`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/auto_dispatch_missing_derive_generic_bound.rs)).
- **An async method's future that is not `Send`:** on the pinned nightly, rustc's `E0277` names
  neither the payload whose future holds an `Rc` nor the `.await`. It also suggests removing the
  call
  ([`auto_dispatch_async_future_not_send`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/uncataloged/macro-defects/auto_dispatch_async_future_not_send.rs)).

A method call that feeds a CGP call has `hidden` quality, because the call-site anchor does not
type the method's result:

- **A method whose name two traits share:** `AppFactory.make().greet()` keeps rustc's `E0599`,
  "no method named `greet` found", and the field `greet` reads is absent. Another trait in scope has
  a `make` that returns a type with the field
  ([`shared_method_name_feeds_call`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/shared_method_name_feeds_call.rs)).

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
[`unsatisfied_dependency`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/unsatisfied_dependency.rs),
demonstrates the recovered cause, and since the typed resolver also presents it as a `[CGP-E001]`
headline over a `root cause:` note, it has `acceptable` quality rather than `usability`.

### Elided field names

This kind is a field name the compiler prints with a character missing, so the name cannot be read
back from the diagnostic. When a provider needs a field the context lacks and the context has a
*near-miss* field, rustc reports the unmet bound through its two-line "similar impl exists" hint
and, in that hint, diffs the two `HasField` symbols and replaces every generic argument they share
with `_`. In
[`base_area_1`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/fields/base_area_1.rs)
a `Rectangle` that has `width` but not `height` makes the two symbols share the character `'h'`, and
that shared `'h'` is collapsed to `_` in *both* names (`h,e,i,g,_,t` for `height`), so without the
flag below the field name is absent from the text, not merely encoded. `cargo-cgp` defeats this by
injecting `--verbose`, which turns off the compiler's matching-argument elision (along with two
related compressions) so the full `Symbol` always prints. That fixture, too, has `acceptable`
quality, because the typed resolver reads the field name straight from the `Symbol!` and states it
plainly.

## What a new case would look like

A wiring mistake belongs here when its cause survives *both* flags or the tool's rewrite loses it.
Its fixture, of `hidden` quality and in its error class's directory, proves that the text lacks the
cause. The catalog's
[hidden-versus-surfaced axis](../../cgp/errors/README.md#hidden-and-surfaced-causes) is the same
distinction from the CGP side.
