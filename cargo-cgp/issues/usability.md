# Usability issues

This document lists the ways `cargo-cgp` presents errors that carry the root cause but bury it: the
problems a reader hits even when the diagnostic contains everything needed to find the cause. What
separates these from a [hidden root cause](hidden-root-cause.md) is that the information is present:
the cause could be recovered from the output by a careful reader or a post-processor, so the work
here is re-presentation, not recovery. Every issue is backed by a fixture under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/) whose header declares `//@quality: usability`, in the directory of its error
class. When a fixture's presentation reaches the bar, its header changes to
`//@quality: acceptable` and its issue is deleted from this document.

## Errors the tool cannot settle

Some failures carry a cause the tool has no way to confirm, or produce no error at all, so their
output stays as the compiler wrote it:

- **A namespace inheritance cycle:** two namespaces that inherit from each other compile under the
  pinned nightly with both trait solvers, so `cargo cgp check` reports nothing; the tool checks only
  what the next-generation solver rejects
  ([`namespace_inheritance_cycle`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/namespace-inheritance-cycle/namespace_inheritance_cycle.rs)).
- **A bare `Error` that no requirement explains:** a `#[cgp_fn]` signature or a provider body names
  `Error` without `#[use_type]`, and no requirement of the component names the trait that declares
  it. Name resolution reports an `E0425` suggesting `std::error::Error` and its namesakes, and since
  the author may mean one of them, the tool cannot check that `#[use_type(HasErrorType.Error)]` is
  the fix ([`error_alias_in_cgp_fn`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/error_alias_in_cgp_fn.rs),
  [`error_alias_in_provider_body`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/error_alias_in_provider_body.rs)).
- **`Self::Error` with two candidate traits:** when a second abstract-type trait declares an
  `Error`, the import cannot be chosen, so rustc's `E0220` on `__Context__` stays
  ([`self_error_two_traits`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/self_error_two_traits.rs)).
- **An optional reference to an unsized type named by a path:** `#[cgp_auto_getter]` over
  `Option<&Path>` generates a bound on the unsized `Option<Path>`, and the compiler's `E0277` lands
  on the attribute naming `[u8]`, with notes naming `Path` and `Option`
  ([`option_unsized_path`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/ill-formed-generated-type/option_unsized_path.rs)). The getter macros reject an
  optional reference to a slice or a trait object at expansion, since its shape shows the referent
  is unsized, but a type named by a path has a size only the compiler knows.
- **A consumer method on an unbounded type parameter, with no one bound to name:** a method two
  consumer traits declare keeps rustc's `E0599`, since either bound would let the call resolve, and
  a method of a consumer trait with a parameter keeps it too, since a bound written from the call's
  arguments would be a guess
  ([`generic_fn_two_consumers_one_method`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/generic_fn_two_consumers_one_method.rs),
  [`generic_fn_missing_bound_on_generic_consumer`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/generic_fn_missing_bound_on_generic_consumer.rs)).
- **A wrong provider or forwarding entry with no one fix:** a provider whose impls differ from its
  wiring at two arguments keeps the `[CGP-E002]` text rewrite, since no single argument is the one
  to change, and a forwarding entry for a component with a type parameter keeps rustc's two errors
  and their `trivial_bounds` suggestion, which does not fix the program, since the entry names no
  value for the parameter
  ([`provider_for_other_context_and_input`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/providers/provider_for_other_context_and_input.rs),
  [`generic_component_forwarding_missing_key`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/missing-wiring/generic_component_forwarding_missing_key.rs)).
- **A generic component's provider trait in `#[uses]` with no arguments:** `#[uses(AreaCalculator)]`
  for `CanCalculateArea<Shape>` reads as `[CGP-E037]`, but the program wrote no argument for `Shape`,
  so the help names the consumer trait bare, `#[uses(CanCalculateArea)]`, which still needs the
  argument the program means
  ([`uses_provider_trait_generic_bare`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/wrong-component-half/uses_provider_trait_generic_bare.rs)).
  Written with the component's own arguments, the same mistake gets a complete help.

When a lowering error's cause is visible to the macro, fixing it in `cgp` beats teaching the tool to
reconstruct it. The getter rejection above is one case; a cyclic `#[use_type]` routing is another,
which `#[use_type]`
[rejects at macro time](../../cgp/implementation/asts/attributes/use_type.md#ground_specs), so
nothing reaches the compiler for the tool to reshape.

## Errors no anchor or classifier reaches

These errors keep the compiler's output because nothing in the tool starts from them:

- **Two orphan registrations in one crate:** each `#[default_impl]` caret sits on its attribute and
  each impl on its key, so neither caret picks a registration, and both keep rustc's `E0210` naming
  `__Components__` ([`two_orphan_registrations`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/orphan-rule/two_orphan_registrations.rs)).
- **`delegate_components!` on a foreign type:** rustc's `E0117` says the type is not local, and its
  `E0210` beside it names `__Context__`
  ([`orphan_registration_beside_foreign_table`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/orphan-rule/orphan_registration_beside_foreign_table.rs)).
- **A lifetime requirement on a check entry:** an error detail borrowed through a wrapper that needs
  `'static` details, or a provider bounded on `FieldsRef<'b>` for every lifetime and checked for an
  enum with a lifetime, fails with a bare `E0477` on the check entry. The resolver walks trait
  obligations, and a lifetime requirement gives it no chain to the bound that demands `'static`
  ([`borrowed_detail`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/ordinary-trait-bound/borrowed_detail.rs),
  [`fields_ref_for_all_lifetimes`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/fields_ref_for_all_lifetimes.rs)).
  An enum with a lifetime parameter dispatched by reference through `UseDispatch` fails the same
  way, with an `E0477` for each type that borrows
  ([`dispatch_borrowing_enum_by_ref`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/dispatch_borrowing_enum_by_ref.rs)).
- **A conflict with a namespace another crate joins or inherits:** a local key wired on an upstream
  context that joins a namespace, or registered into an upstream namespace and the parent it
  inherits, overlaps a blanket impl in the other crate. rustc names that impl only in a note, so the
  conflict classifier finds no local entry to compare with, and each `E0119` keeps rustc's wording
  ([`upstream_namespace_join_overlap`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/upstream_namespace_join_overlap.rs),
  [`upstream_namespace_inheritance_overlap`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/namespace-override-conflict/upstream_namespace_inheritance_overlap.rs)).
- **A check that carries a generic parameter:** `check_components! { <T> App<T> { … } }` keeps
  rustc's headline over the renamed notes, whose `help` still names the missing field. The resolver
  solves under an empty parameter environment, where the solver does not prove a wiring lookup that
  names the check's own `T`, so a walk would report a wired component as missing. It declines any
  seed holding a type parameter
  ([`generic_check_context`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/generic/generic_check_context.rs),
  and the same seed from a generic wrapper impl,
  [`generic_wrapper_impl`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/generic/generic_wrapper_impl.rs),
  and from an overflow,
  [`generic_check_cycle`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/generic_check_cycle.rs)).
  Checking or calling one instantiation resolves as usual.
- **A method's own `where` bound:** a generic method bounded by `where Self: CanLoad<T, Output = T>`
  keeps rustc's report, since the bound-call anchor reads a path call's function and not a method's
  bound
  ([`method_own_bound_call`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/method_own_bound_call.rs),
  [`method_own_bound_output_mismatch`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/method_own_bound_output_mismatch.rs)).
- **A generic consumer called on a field access:** only typeck could type the receiver, and the
  component's parameter rides in the call
  ([`generic_consumer_field_access_receiver`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/generic_consumer_field_access_receiver.rs)).
- **A `Symbol!` digit tag in a direct field read:** `pair.get_field(PhantomData::<Symbol!("0")>)` on
  a tuple struct keeps rustc's `E0277`, whose labels list the `Index<0>` and `Index<1>` tags the
  struct implements; the same tag reached through a check is a missing field with an `Index<0>`
  help ([`symbol_tag_on_tuple_struct`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/fields/symbol_tag_on_tuple_struct.rs)).
- **An unconstrained parameter the structural codes do not word:** a per-entry lifetime the
  provider uses, a blanket entry keyed by its own parameter, and a `#[default_impl]` of a generic
  provider struct at a path key or with a second parameter keep rustc's `E0207`s, whose suggestions
  (adding the parameter to the context, or removing it) do not compile
  ([`entry_lifetime_not_in_key`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unconstrained-generic/entry_lifetime_not_in_key.rs),
  [`entry_generic_blanket_key`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unconstrained-generic/entry_generic_blanket_key.rs),
  [`default_impl_unregistrable_provider_struct`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unconstrained-generic/default_impl_unregistrable_provider_struct.rs)).
- **A provider called by its own path, or an inner provider two traits could import:** a provider
  body calling another provider directly without its requirement keeps rustc's `E0277` on the
  generated `__Context__`, and an unimported inner provider whose function two provider traits
  declare, neither of them the impl's, keeps rustc's `E0599` with its consumer-trait bounds, where
  the `#[use_provider]` import is the fix (the tool drops its provider-trait bounds, which name
  `__Context__`)
  ([`missing_use_provider_concrete_qualifier`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/missing_use_provider_concrete_qualifier.rs),
  [`missing_use_provider_shared_method_name`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/missing_use_provider_shared_method_name.rs)).
  A provider trait bounding an inner provider without its context argument keeps rustc's `E0107`
  with no fix named (the tool drops its help, which adds the generated `__Context__`)
  ([`provider_trait_in_inner_bound`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/wrong-component-half/provider_trait_in_inner_bound.rs)).
- **A wiring name the tool cannot settle or does not reach:** a key that two components share the
  name of, or that two consumer traits could be guessed from, and a type nested in a value's generic
  arguments (`UseDelegate<Missing>`) keep rustc's `E0425`s, whose suggestions of a similarly named
  item or a type parameter do not fit a wiring entry
  ([`ambiguous_component_names`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/ambiguous_component_names.rs),
  [`value_nested_type_not_declared`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/value_nested_type_not_declared.rs)).
- **A provider impl a macro writes without `#[cgp_provider]`:** the `[CGP-E039]` detector takes
  only an impl whose trait reference the program wrote, so an impl a `macro_rules!` macro writes
  falls to the `[CGP-E002]` text rewrite, which calls the impl's parameter a context, over rustc's
  list of `IsProviderFor` implementors
  ([`provider_impl_from_macro_rules`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/provider-impl-without-macro/provider_impl_from_macro_rules.rs)).
  A provider whose `IsProviderFor` impl covers fewer contexts than its provider-trait impl falls to
  the same text rewrite
  ([`provider_impl_with_partial_marker`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/provider-impl-without-macro/provider_impl_with_partial_marker.rs)).
- **A data operation's tag with a computed index:** the data-call anchor reads a const argument
  only when it is a literal, bare or in braces, since evaluating a constant from inside the emitter
  could report into the diagnostic it is rewriting. A `build_field` set twice through
  `Index<{ 0 + 1 }>` therefore keeps rustc's `E0271` on the builder's `Mapper`, where `Index<1>`
  reads ``[CGP-E050] field `1` of `Pair` is already set``
  ([`build_field_twice_computed_tag`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/build_field_twice_computed_tag.rs)).
- **A consumer method out of scope on an unbounded type parameter:** rustc's "no method named"
  `E0599` goes only to the data-call anchor, so the call-site anchor does not read it, and the error
  keeps its bound on the consumer trait, which the module does not import (the tool drops the bound
  on the provider trait, which names `__Context__`)
  ([`generic_fn_consumer_not_in_scope`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/generic_fn_consumer_not_in_scope.rs)).
- **A blanket-trait bound on a struct named only in a type:** `pub holder: Holder<App>` for a
  `Holder<T: GetName>` has no expression to read `App` from and no span on `App`'s definition, so the
  error keeps rustc's `E0277`, which states the missing field in a `help` under the bound
  ([`cgp_fn_struct_bound_in_type`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/cgp_fn_struct_bound_in_type.rs)).

- **A builder step's method call:** the tool lacks an anchor for a builder trait's method, so a step
  called out of order, a field built twice, a step whose component the record does not wire, a
  `UseDyn` component called in a step, a module step that needs another step's field, and chains
  that end in different partial records each keep rustc's `E0599`. Each names the unmet bound, such
  as the missing `HasField` on the nightly or a `Mapper = IsNothing`, among the step's other bounds
  ([`builder_step_before_its_field`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_step_before_its_field.rs),
  [`builder_step_field_built_twice`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_step_field_built_twice.rs),
  [`builder_step_missing_wiring`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_step_missing_wiring.rs),
  [`builder_step_use_dyn_on_partial`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_step_use_dyn_on_partial.rs),
  [`builder_module_step_reads_own_field`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_module_step_reads_own_field.rs),
  [`builder_chains_diverge`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_chains_diverge.rs)).
  A chain of steps finalized early keeps the "no method named `finalize_build`". The data-call
  anchor types `build_field` chains but not a step's result
  ([`builder_steps_finalized_early`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_steps_finalized_early.rs)).
  Other builder mistakes keep rustc's `E0599` the same way: record steps that set a field twice,
  read an unbuilt field, or return a field missing from the target; an initializer whose function
  needs wiring; a step that reads a set field as the wrong type; and the program's own blanket trait
  over `BuildField`
  ([`record_step_field_set_twice`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/record_step_field_set_twice.rs),
  [`record_step_source_reads_unbuilt_field`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/record_step_source_reads_unbuilt_field.rs),
  [`record_step_field_not_in_target`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/record_step_field_not_in_target.rs),
  [`initializer_step_without_error_type`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/initializer_step_without_error_type.rs),
  [`builder_step_reads_present_field_of_other_type`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_step_reads_present_field_of_other_type.rs),
  [`hand_written_build_field_trait_field_set`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/hand_written_build_field_trait_field_set.rs)).
- **A method's result as a receiver:** the call-site anchor does not type a method call's result, so
  `AppFactory.make().next_port()` keeps rustc's `E0599`. Its note names the unmet
  `App: HasField<Symbol!("port")>` among the bounds
  ([`shared_method_name_feeds_call`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/shared_method_name_feeds_call.rs)).
- **A composite's body that calls a step out of order:** rustc's `E0599` on `__Context__` stays. The
  tool drops its help, which splices a bound into the `#[cgp_builder]` attribute, and the output
  never names the chain's order
  ([`cgp_builder_body_out_of_order`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/cgp_builder_body_out_of_order.rs)).

## Errors needing new classes or walks

These errors are reshaped in part or not at all, and stating their cause needs a class, a walk, or a
reading of the compiler's state the tool does not have:

- **A misspelled name in the body of a misused `#[cgp_impl]`:** the `[CGP-E032]` drops the body's
  errors by their spans, so the typo appears only once the header is fixed
  ([`consumer_trait_in_provider_impl_body_typo`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/wrong-component-half/consumer_trait_in_provider_impl_body_typo.rs)).
- **A qualified key in a structural code:** `[CGP-E019]` and its neighbours print a key's type by its
  own name, so `std::io::Error` reads `Error`, and only the caret tells it from a local `Error`
  ([`entry_generic_qualified_key`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unconstrained-generic/entry_generic_qualified_key.rs)).
- **A matcher where a handler or an enum belongs:** a value matcher wired as a `Handler` names its
  expansion, `MatchWithHandlers<Product![ExtractFieldAndHandle<…>, …]>`, as the type that is not a
  provider, and one applied to a struct ends at a bound on the internal `HasFieldHandlers` trait.
  Neither says which construct the program wrote wrong
  ([`matcher_wired_to_handler`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/handlers/matcher_wired_to_handler.rs),
  [`value_matcher_on_struct`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/handlers/value_matcher_on_struct.rs)).
- **One implicit field read as two types:** two methods of one provider read `count` as `u32` and
  as `u64`, and rustc's `E0284` and `E0282` on the provider name `__Context__` without saying that
  the methods disagree ([`implicit_conflicting_types`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/uncataloged/implicit-arguments/implicit_conflicting_types.rs)).
- **A dispatcher wired as the entry for the type it dispatches:** the `[CGP-E020]` help names the
  provider whose requirement closes the loop (`EvalAdd`), while the fix is a wrapper provider for
  the dispatcher's own entry, which the walk cannot infer
  ([`dispatcher_cycle`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/dispatcher_cycle.rs)).
- **A cycle through a plain blanket trait across two contexts:** the walk reads a plain bound on
  another type as a leaf, so the cycle is not named: merged with a missing field, it is reported as
  that bound, `Outer: Linked`, beside the field
  ([`cross_context_cycle_reuse`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/cross_context_cycle_reuse.rs)),
  and on its own the overflow keeps rustc's wording
  ([`cross_context_cycle_reuse_distinct`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/cross_context_cycle_reuse_distinct.rs)).
- **An untyped raise in a `#[handle_error]` body:** an untyped `.raise_error()` whose source type
  nothing declares keeps rustc's `E0277` on `__Context__: CanRaiseErrorWithContext<_>`, or
  `CanRaiseError<_>` in a function without a receiver, with the source type as `_`, where an
  explicit `Self::raise_error(…)` gets `[CGP-E030]` and a `#[uses(CanRaiseError<…>)]` help; nothing
  names the attribute's list or the type the `Result` holds
  ([`untyped_raise_without_source`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/untyped_raise_without_source.rs)).
- **A turbofish type declared in a `#[handle_error]` body:** the `E0425` "cannot find type" lands on
  a type the body declares, because the macro copies the turbofish into a bound outside the body, and
  nothing in the output says so
  ([`turbofish_type_declared_in_body`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/out-of-scope-generated-name/turbofish_type_declared_in_body.rs)).
  The attribute's [known issues](../../cgp/reference/attributes/handle_error.md#known-issues) record
  the defect.
- **An open import that omits a `#[generics]` default:** the `E0107` on the pin and on the signature
  names the alias's parameters, `Context`, `T`, and `V`, but its `help:` adds `V` to the `#[cgp_fn]`
  attribute and the opened name, and `T, V` to the signature, where the fix is the trait's argument,
  `Tags<u8>`; the `E0277` that follows asks the misplaced argument to implement the module's
  abstract-type trait
  ([`cgp_module_open_omits_default`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/module-type-parameters/cgp_module_open_omits_default.rs)).
  The open import's [known issues](../../cgp/reference/attributes/use_type.md#known-issues) record
  the limit.
- **A dyn provider that fails at its conversion:** an `AsDyn::<P>::new()` converted to a context's
  dyn type, where `P` needs a field the context lacks, keeps rustc's `E0277` on `P: Notifier<App>`,
  required for `AsDyn<P>` to implement the dyn-compatible trait; the missing field appears only in a
  `help:` note on the provider, as a truncated `HasField` bound, where a `#[check_providers]` check
  gets `[CGP-E002]` with the field as its root cause
  ([`as_dyn_conversion_unsatisfied_provider`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/use-site/as_dyn_conversion_unsatisfied_provider.rs)).
  The attribute's [known issues](../../cgp/reference/attributes/derive_dyn.md#known-issues) record
  the limit.
- **An empty enum dispatched for a trait with an associated type:** the tree ends at the hidden
  helper's bound on the empty variant list,
  `` `Sum![]: __CgpDispatchType__Summarizer__Summary<App, UseContext>` ``, without a `[CGP-E001]`
  headline.
  Nothing in the output says that the enum has no variant to take the type from
  ([`dispatch_empty_enum_associated_type`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/dispatch/dispatch_empty_enum_associated_type.rs)).
- **A foreign error in a `#[handle_error]` body:** `?` on a `ParseIntError`, `.wrap_error()` on a
  `Result` that holds one, and a `Result<u32, String>` return under `raise_error!` keep rustc's
  `E0277` and `E0308`. These name the generated `__Context__` or the abstract `Error`, and never the
  magic method or the return type that fixes the body
  ([`handle_error_question_mark_on_foreign_error`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/uncataloged/handle-error-bodies/handle_error_question_mark_on_foreign_error.rs),
  [`handle_error_wrap_error_on_foreign_error`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/uncataloged/handle-error-bodies/handle_error_wrap_error_on_foreign_error.rs),
  [`handle_error_concrete_error_return`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/uncataloged/handle-error-bodies/handle_error_concrete_error_return.rs)).
  A plain `#[cgp_impl]` body's `?` on a foreign error keeps rustc's `E0277` without its help, and
  nothing names `#[handle_error]`
  ([`cgp_impl_question_mark_without_handle_error`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/uncataloged/handle-error-bodies/cgp_impl_question_mark_without_handle_error.rs)).
- **A log field that is not a `LogValue`:** a field of a concrete type, such as a `Debug` struct,
  `Vec<String>`, `Option<String>`, or `PathBuf`, keeps rustc's `E0277` with the trait's implementors
  listed. A field of an abstract or generic type that nothing bounds keeps rustc's `E0277` too.
  Nothing names the `?` or `%` shorthand or the bound that fixes the field
  ([`log_field_not_log_value`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/uncataloged/log-fields/log_field_not_log_value.rs),
  [`log_field_std_types`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/uncataloged/log-fields/log_field_std_types.rs),
  [`log_field_abstract_type_unbounded`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/uncataloged/log-fields/log_field_abstract_type_unbounded.rs),
  [`log_field_generic_type_unbounded`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/uncataloged/log-fields/log_field_generic_type_unbounded.rs)).
- **A builder step whose source copies a non-`Copy` field:** a bare owned `#[implicit]` read in a
  step's source keeps rustc's `E0599`. The error lists `Config: Copy` among the step's bounds and
  suggests deriving `Copy` on a struct with a `String` field
  ([`builder_step_source_owned_implicit`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_step_source_owned_implicit.rs)).
- **A `UseDyn` field of the provider trait:** `Arc<dyn Greeter<App>>` keeps rustc's two `E0038`s
  before the tool's error for the `UseDyn` bound. Each `E0038` suggests a `&self` argument that does
  not compile, and nothing names `DynGreeter<App>`
  ([`use_dyn_field_of_provider_trait`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/dyn-incompatible-trait/use_dyn_field_of_provider_trait.rs)).
- **Path entries without the namespace they need:** no lookup reaches `@cgp.core.log` or
  `@cgp.core.error` entries on a context that joins no namespace. The same holds on a context whose
  namespace does not inherit `DefaultNamespace`. The tool reports the logging or error components as
  unwired, though the wiring holds entries for them, and does not name the namespace. The error
  backend's tree also gives one entry's provider as `_`
  ([`log_paths_without_default_namespace`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/log_paths_without_default_namespace.rs),
  [`log_paths_in_namespace_without_default`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/log_paths_in_namespace_without_default.rs),
  [`error_backend_path_without_namespace`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/error_backend_path_without_namespace.rs)).
- **An error type raised through a generic source:** a `#[handle_error]` function generic over its
  source, called with a type that lacks `ErrorImplKind`, gets the `[CGP-E002]` text rewrite. That
  rewrite blames the raise provider. The failing kind trait shows only in rustc's quoted impl, while
  the same type checked directly gets it as the headline
  ([`user_error_raised_through_generic_source`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/user_error_raised_through_generic_source.rs)).
- **Per-type entries without `open`:** without the component's `open` statement, no lookup reaches
  raiser or encoder entries keyed under the component. The tool reports the component as unwired,
  with a help to wire it, and does not name `open`. The raiser's two chains print without the branch
  that joins them
  ([`raiser_entries_without_open`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/raiser_entries_without_open.rs),
  [`dispatch_entries_without_open`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/dispatch/dispatch_entries_without_open.rs)).
- **A handler key without its `Code` segment:** `@ComputerComponent.Shape: UseDispatch` keeps
  rustc's `E0119` against `@ComputerComponent.<Code> Code.Square`. The check's near-miss help names
  the short key. Neither error says that the key lacks a segment for `Code`
  ([`dispatch_handler_key_without_code_segment`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/dispatch_handler_key_without_code_segment.rs)).
- **A `#[cgp_auto_dispatch]` payload the blanket impl excludes:** a call on a fieldless variant
  keeps rustc's `E0599` on `Nil: HasArea`. An impl of the trait for `Nil`, for a foreign payload, or
  for the enum itself keeps rustc's `E0119`. None of these errors says to give the variant a payload
  struct, to hold the foreign type in a local one, or that the macro implements the trait for the
  enum
  ([`auto_dispatch_fieldless_variant_call`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/auto_dispatch_fieldless_variant_call.rs),
  [`auto_dispatch_impl_for_nil`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/auto_dispatch_impl_for_nil.rs),
  [`auto_dispatch_impl_for_foreign_payload`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/auto_dispatch_impl_for_foreign_payload.rs),
  [`auto_dispatch_impl_on_enum`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/auto_dispatch_impl_on_enum.rs)).
- **A `#[cgp_auto_dispatch]` trait reached through a generic bound:** a payload's mismatched
  associated type keeps rustc's `E0271`. A fieldless variant's tree prints under rustc's headline
  without a code, where the method-call form gets the tool's headline
  ([`auto_dispatch_associated_type_mismatch_generic_bound`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/auto_dispatch_associated_type_mismatch_generic_bound.rs),
  [`auto_dispatch_fieldless_variant_generic_bound`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/auto_dispatch_fieldless_variant_generic_bound.rs)).
- **A borrowing enum under `#[cgp_auto_dispatch]`:** a call on an enum that borrows its payload's
  data keeps rustc's `E0521`, whose note names the `'static` lifetime that the macro's bound
  implies. Nothing names the fix, a receiver borrowed for a lifetime the trait declares
  ([`auto_dispatch_borrowing_enum`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/uncataloged/macro-defects/auto_dispatch_borrowing_enum.rs)).
- **A follow-on error after a rejected variant:** when `#[derive(CgpData)]` rejects a struct-like or
  two-field variant, the call on the enum gets a second error, `[CGP-E003]`. Its help asks for the
  derives that the failed derive would have given
  ([`auto_dispatch_struct_variant`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/auto_dispatch_struct_variant.rs),
  [`auto_dispatch_two_field_variant`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/auto_dispatch_two_field_variant.rs)).

## What good presentation looks like

The bar is the one the check-trait-failure family meets: lead with the cause as one plain sentence,
name the decoded construct, give a short dependency path, and never let a misleading `rustc`
heuristic outrank the real cause. For the shapes above, that means naming the construct the program
wrote in place of the machinery it expands to, and keeping only suggestions that compile. The
[CGP-side tooling notes](../../cgp/errors/checks/check-trait-failure.md#how-cargo-cgp-presents-it)
describe the same extraction from the catalog side and are the reference to build against.
