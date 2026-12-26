# Usability issues

This document lists the ways `cargo-cgp` presents errors that carry the root cause but bury it: the
problems a reader hits even when the diagnostic contains everything needed to find the cause. What
separates these from a [hidden root cause](hidden-root-cause.md) is that the information is present:
the cause could be recovered from the output by a careful reader or a post-processor, so the work
here is re-presentation, not recovery. Every issue is backed by a fixture under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui) whose header declares
`//@quality: usability`, in the directory of its error class. When a fixture's presentation reaches
the bar, its header changes to `//@quality: acceptable` and its issue is deleted from this document.

## Errors the tool cannot settle

Some failures carry a cause the tool has no way to confirm, or produce no error at all, so their
output stays as the compiler wrote it:

- **A namespace inheritance cycle:** two namespaces that inherit from each other compile under the
  pinned nightly with both trait solvers, so `cargo cgp check` reports nothing; the tool checks only
  what the next-generation solver rejects
  (`tests/ui/wiring/namespace-inheritance-cycle/namespace_inheritance_cycle.rs`).
- **A bare `Error` that no requirement explains:** a `#[cgp_fn]` signature or a provider body names
  `Error` without `#[use_type]`, and no requirement of the component names the trait that declares
  it. Name resolution reports an `E0425` suggesting `std::error::Error` and its namesakes, and since
  the author may mean one of them, the tool cannot check that `#[use_type(HasErrorType.Error)]` is
  the fix (`tests/ui/lowering/undeclared-dependency/error_alias_in_cgp_fn.rs`,
  `tests/ui/lowering/undeclared-dependency/error_alias_in_provider_body.rs`,
  `tests/ui/lowering/undeclared-dependency/error_names_that_the_import_leaves.rs`,
  `tests/ui/lowering/undeclared-dependency/error_alias_near_names_in_required_type.rs`,
  `tests/ui/lowering/undeclared-dependency/self_error_in_nested_definitions.rs`).
- **`Self::Error` with two candidate traits:** when a second abstract-type trait declares an
  `Error`, the import cannot be chosen, so rustc's `E0220` on `__Context__` stays
  (`tests/ui/lowering/undeclared-dependency/self_error_two_traits.rs`).
- **An optional reference to an unsized type named by a path:** `#[cgp_auto_getter]` over
  `Option<&Path>` generates a bound on the unsized `Option<Path>`, and the compiler's `E0277` lands
  on the attribute naming `[u8]`, with notes naming `Path` and `Option`
  (`tests/ui/lowering/ill-formed-generated-type/option_unsized_path.rs`). The getter macros reject
  an optional reference to a slice or a trait object at expansion, since its shape shows the
  referent is unsized, but a type named by a path has a size only the compiler knows.
- **A consumer method on an unbounded type parameter, with no one bound to name:** a method two
  consumer traits declare keeps rustc's `E0599`, since either bound would let the call resolve, and
  a method of a consumer trait with a parameter keeps it too, since a bound written from the call's
  arguments would be a guess
  (`tests/ui/hidden/unsatisfied-dependency/generic_fn_two_consumers_one_method.rs`,
  `tests/ui/hidden/unsatisfied-dependency/generic_fn_missing_bound_on_generic_consumer.rs`).
- **A wrong provider or forwarding entry with no one fix:** a provider whose impls differ from its
  wiring at two arguments keeps the `[CGP-E002]` text rewrite, since no single argument is the one
  to change, and a forwarding entry for a component with a type parameter keeps rustc's two errors
  and their `trivial_bounds` suggestion, which does not fix the program, since the entry names no
  value for the parameter
  (`tests/ui/checks/check-trait-failure/providers/provider_for_other_context_and_input.rs`,
  `tests/ui/checks/check-trait-failure/missing-wiring/generic_component_forwarding_missing_key.rs`).
- **A generic component's provider trait in `#[uses]` with no arguments:** `#[uses(AreaCalculator)]`
  for `CanCalculateArea<Shape>` reads as `[CGP-E037]`, but the program wrote no argument for
  `Shape`, so the help names the consumer trait bare, `#[uses(CanCalculateArea)]`, which still needs
  the argument the program means
  (`tests/ui/lowering/wrong-component-half/uses_provider_trait_generic_bare.rs`). Written with the
  component's own arguments, the same mistake gets a complete help.

When a lowering error's cause is visible to the macro, fixing it in `cgp` beats teaching the tool to
reconstruct it. The getter rejection above is one case; a cyclic `#[use_type]` routing is another,
which `#[use_type]`
[rejects at macro time](../../cgp/implementation/asts/attributes/use_type.md#ground_specs), so
nothing reaches the compiler for the tool to reshape.

## Errors no anchor or classifier reaches

These errors keep the compiler's output because nothing in the tool starts from them:

- **Two orphan registrations in one crate:** each `#[default_impl]` caret sits on its attribute and
  each impl on its key, so neither caret picks a registration, and both keep rustc's `E0210` naming
  `__Components__` (`tests/ui/wiring/orphan-rule/two_orphan_registrations.rs`).
- **`delegate_components!` on a foreign type:** rustc's `E0117` says the type is not local, and its
  `E0210` beside it names `__Context__`
  (`tests/ui/wiring/orphan-rule/orphan_registration_beside_foreign_table.rs`).
- **A lifetime requirement on a check entry:** an error detail borrowed through a wrapper that needs
  `'static` details, or a provider bounded on `FieldsRef<'b>` for every lifetime and checked for an
  enum with a lifetime, fails with a bare `E0477` on the check entry. The resolver walks trait
  obligations, and a lifetime requirement gives it no chain to the bound that demands `'static`
  (`tests/ui/checks/ordinary-trait-bound/borrowed_detail.rs`,
  `tests/ui/data/extensible-data/fields_ref_for_all_lifetimes.rs`). An enum with a lifetime
  parameter dispatched by reference through `UseDispatch` fails the same way, with an `E0477` for
  each type that borrows (`tests/ui/data/extensible-data/dispatch_borrowing_enum_by_ref.rs`).
- **A conflict with a namespace another crate joins or inherits:** a local key wired on an upstream
  context that joins a namespace, or registered into an upstream namespace and the parent it
  inherits, overlaps a blanket impl in the other crate. rustc names that impl only in a note, so the
  decision on the conflict finds no local entry to compare with, so each `E0119` keeps rustc's text
  (`tests/ui/wiring/conflicting-wiring/upstream_namespace_join_overlap.rs`,
  `tests/ui/wiring/namespace-override-conflict/upstream_namespace_inheritance_overlap.rs`).
- **A check that carries a generic parameter:** `check_components! { <T> App<T> { … } }` keeps
  rustc's headline over the renamed notes, whose `help` still names the missing field. The resolver
  solves under an empty parameter environment, where the solver does not prove a wiring lookup that
  names the check's own `T`, so a walk would report a wired component as missing. It declines any
  seed holding a type parameter
  (`tests/ui/checks/check-trait-failure/generic/generic_check_context.rs`, and the same seed from a
  generic wrapper impl, `tests/ui/checks/check-trait-failure/generic/generic_wrapper_impl.rs`, and
  from an overflow, `tests/ui/wiring/wiring-cycle/generic_check_cycle.rs`). Checking or calling one
  instantiation resolves as usual.
- **A method's own `where` bound:** a generic method bounded by `where Self: CanLoad<T, Output = T>`
  keeps rustc's report, since the bound-call anchor reads a path call's function and not a method's
  bound (`tests/ui/hidden/unsatisfied-dependency/method_own_bound_call.rs`,
  `tests/ui/hidden/unsatisfied-dependency/method_own_bound_output_mismatch.rs`).
- **A generic consumer called on a field access:** only typeck could type the receiver, and the
  component's parameter rides in the call
  (`tests/ui/hidden/unsatisfied-dependency/generic_consumer_field_access_receiver.rs`).
- **A call by path whose provider reads a field of the wrong type:** for
  `<App as CanShow<u8>>::show(&app, 1)`, rustc reports the mismatch on `App` in the path, and no
  anchor starts from it. rustc's `E0271` names the getter `CopyField` and the two types. A method
  call and a check of the same wiring get the `[CGP-E112]`
  (`tests/ui/hidden/unsatisfied-dependency/path_call_mistyped_field.rs`).
- **A call by path on a borrowed struct literal:** for `CanGreet::greet(&App { … })`, the headline
  says that the type which the method returns lacks the wiring, and the `help` asks to wire it. With
  the value in a variable, the output names the missing field on `App`
  (`tests/ui/hidden/unsatisfied-dependency/path_call_borrowed_struct_literal.rs`).
- **The result of a failing call that lacks a trait:** for `show(GreetName::greet(&app))`, or a
  generic function in its place, rustc reports the call's failure and the result's unmet bound. The
  tool reads both as the first, so the second shows once the call is fixed
  (`tests/ui/hidden/unsatisfied-dependency/failing_call_result_unmet_bound.rs`).
- **A `Symbol!` digit tag in a direct field read:** `pair.get_field(PhantomData::<Symbol!("0")>)` on
  a tuple struct keeps rustc's `E0277`, whose labels list the `Index<0>` and `Index<1>` tags the
  struct implements; the same tag reached through a check is a missing field with an `Index<0>` help
  (`tests/ui/checks/check-trait-failure/fields/symbol_tag_on_tuple_struct.rs`).
- **An unconstrained parameter the structural codes do not word:** a blanket entry keyed by its own
  parameter, and a `#[default_impl]` of a provider struct with a type parameter, at a path key or
  with a second parameter, keep rustc's `E0207`s, whose suggestions (adding the parameter to the
  context, or removing it) do not compile
  (`tests/ui/wiring/unconstrained-generic/entry_generic_blanket_key.rs`,
  `tests/ui/wiring/unconstrained-generic/default_impl_unregistrable_provider_struct.rs`).
- **A provider called by its own path, or an inner provider two traits could import:** a provider
  body calling another provider directly without its requirement keeps rustc's `E0277` on the
  generated `__Context__`, and an unimported inner provider whose function two provider traits
  declare, neither of them the impl's, keeps rustc's `E0599` with its consumer-trait bounds, where
  the `#[use_provider]` import is the fix (the tool drops its provider-trait bounds, which name
  `__Context__`)
  (`tests/ui/lowering/undeclared-dependency/missing_use_provider_concrete_qualifier.rs`,
  `tests/ui/lowering/undeclared-dependency/missing_use_provider_shared_method_name.rs`). A provider
  trait bounding an inner provider without its context argument keeps rustc's `E0107` with no fix
  named (the tool drops its help, which adds the generated `__Context__`)
  (`tests/ui/lowering/wrong-component-half/provider_trait_in_inner_bound.rs`).
- **A wiring name the tool cannot settle or does not reach:** a key that two components share the
  name of, or that two consumer traits could be guessed from, and a type nested in a value's generic
  arguments (`UseDelegate<Missing>`) keep rustc's `E0425`s, whose suggestions of a similarly named
  item or a type parameter do not fit a wiring entry
  (`tests/ui/wiring/unresolved-wiring-name/ambiguous_component_names.rs`,
  `tests/ui/wiring/unresolved-wiring-name/value_nested_type_not_declared.rs`). So do a key that no
  rule explains (`tests/ui/wiring/unresolved-wiring-name/key_names_nothing.rs`), an undeclared
  provider with arguments or under a header that names its context
  (`tests/ui/wiring/unresolved-wiring-name/provider_not_declared_other_shapes.rs`), the entries of a
  namespace (`tests/ui/wiring/unresolved-wiring-name/namespace_names_not_declared.rs`), a type in a
  tuple of an `@`-path (`tests/ui/wiring/unresolved-wiring-name/path_segment_shapes.rs`), and a
  trait that is not a consumer trait as a key, or any trait in another place, whose `E0782` suggests
  `dyn` (`tests/ui/wiring/unresolved-wiring-name/trait_in_wiring.rs`).
- **An overflow beside a name that does not resolve:** the tool drops the `E0275` that follows from
  an entry, for each type that the entry is for. Where another entry, or a joined namespace, can
  wire the component for one of these types, it keeps the overflow on each instance. It does not
  tell the types apart, so an overflow on `Shop<u8>` stays beside an entry of `Shop<u32>`
  (`tests/ui/wiring/unresolved-wiring-name/name_on_generic_context_beside_entry.rs`). An overflow
  also stays after a key or a provider that the entry names through a module, as
  `parts::GreetHallo`, and after a type inside a provider's arguments
  (`tests/ui/wiring/unresolved-wiring-name/names_out_of_reach_called.rs`).
- **A header without the provider trait's own lifetime:** for `impl Reader` where the trait is
  `Reader<'a>`, rustc's `E0726` stands on the whole `#[cgp_impl]` attribute, since the macro writes
  the arguments of the trait. Its suggestion edits the attribute into `#'_, [cgp_impl(…)]`, which is
  no Rust, and nothing names the trait. The fix is `impl<'a> Reader<'a>`
  (`tests/ui/wiring/unresolved-wiring-name/provider_header_trait_lifetime_left_out.rs`).
- **A misused `#[cgp_impl]` that names its context, or that a macro writes:** the decisions on
  `[CGP-E032]`, `[CGP-E034]`, and `[CGP-E037]` know the impl by the context parameter that the macro
  inserts. A header such as `impl<Context> CanGreet for Context` lacks it, so rustc's errors on the
  generated code stay. They stay as well for a provider that is an alias or is not declared, and for
  a header from a `macro_rules!` macro
  (`tests/ui/lowering/wrong-component-half/consumer_trait_in_provider_impl_shapes.rs`,
  `tests/ui/lowering/wrong-component-half/consumer_trait_in_provider_impl_from_macro.rs`,
  `tests/ui/lowering/wrong-component-half/consumer_trait_in_inner_bound_shapes.rs`,
  `tests/ui/lowering/wrong-component-half/uses_provider_trait_shapes.rs`).
- **A provider impl a macro writes without `#[cgp_provider]`:** the `[CGP-E039]` covers only an impl
  whose trait reference the program wrote, so an impl a `macro_rules!` macro writes falls to the
  `[CGP-E002]` text rewrite, which calls the impl's parameter a context, over rustc's list of
  `IsProviderFor` implementors
  (`tests/ui/lowering/provider-impl-without-macro/provider_impl_from_macro_rules.rs`). A provider
  whose `IsProviderFor` impl covers fewer contexts than its provider-trait impl falls to the same
  text rewrite
  (`tests/ui/lowering/provider-impl-without-macro/provider_impl_with_partial_marker.rs`), and so
  does a provider that is a tuple, a primitive, or an alias
  (`tests/ui/lowering/provider-impl-without-macro/provider_impl_without_macro_self_types.rs`). A
  check of such a provider for arguments that its impl does not take gets the text rewrite too, with
  the list
  (`tests/ui/lowering/provider-impl-without-macro/provider_impl_without_macro_beside_near_failures.rs`).
  For a provider wired without its default argument, as `ShowAs` for `ShowAs<u8>`, a check that only
  lacks the macro stays as well, with the same rewrite
  (`tests/ui/lowering/provider-impl-without-macro/provider_impl_without_macro_default_argument.rs`).
- **A data operation's tag with a computed index:** the data-call anchor reads a const argument only
  when it is a literal, bare or in braces, since evaluating a constant from inside the emitter could
  report into the diagnostic it is rewriting. A `build_field` set twice through `Index<{ 0 + 1 }>`
  therefore keeps rustc's `E0271` on the builder's `Mapper`, where `Index<1>` reads
  ``[CGP-E050] field `1` of `Pair` is already set``
  (`tests/ui/data/extensible-data/build_field_twice_computed_tag.rs`).
- **A misspelled tag that the data-call anchor does not read:** on the builder of a struct with one
  field, rustc reports the tag as an `E0308` that compares the two tags. The anchor names the
  missing field for a method call. A call through the trait's path, as
  `BuildField::build_field(builder, …)`, keeps rustc's error, and so does a tag that the program
  gives to a macro, since the error is then at the macro's call. For a tuple struct, the tag
  `Symbol!("0")` has the name of the field's position, so the tool finds no missing field
  (`tests/ui/data/extensible-data/misspelled_last_field_in_unread_calls.rs`).
- **A merged field of another type:** a `build_from` whose source holds a field with another type
  than the target states both types, on the `Value` of `BuildField` for the generated type
  `__PartialPerson<IsNothing, IsNothing>`. It does not name the field
  (`tests/ui/data/extensible-data/build_from_mistyped_field.rs`).
- **An ordinary trait bound on a builder:** a builder step runs its function on the partial record,
  so a trait that only the struct implements does not serve it. The headline states the bound on the
  generated type, as `` `__PartialApp<IsPresent, IsNothing>: Local<Http>` ``. Nothing says that an
  impl for `App` alone does not cover its builder
  (`tests/ui/data/extensible-data/builder_step_bound_on_builder.rs`).
- **A consumer method out of scope on an unbounded type parameter:** rustc's "no method named"
  `E0599` goes only to the data-call and the dispatch-call anchors. The second reads a type
  parameter's missing bound for a trait in scope alone. The error therefore keeps its bound on the
  consumer trait, which the module does not import (the tool drops the bound on the provider trait,
  which names `__Context__`)
  (`tests/ui/hidden/unsatisfied-dependency/generic_fn_consumer_not_in_scope.rs`).
- **A blanket-trait bound on a struct named only in a type:** `pub holder: Holder<App>` for a
  `Holder<T: GetName>` has no expression to read `App` from and no span on `App`'s definition, so
  the error keeps rustc's `E0277`, which states the missing field in a `help` under the bound
  (`tests/ui/hidden/unsatisfied-dependency/cgp_fn_struct_bound_in_type.rs`).

- **A builder step's method call:** the call-site anchor types the partial record a chain builds and
  walks the step on it. A `UseDyn` component called in a step names the trait object's bound over
  the partial record's generated type. Its help says that dyn providers are not supported on a
  partial context (`tests/ui/data/extensible-data/builder_step_use_dyn_on_partial.rs`). Chains that
  end in different partial records, and an initializer whose function needs wiring, keep rustc's
  `E0599` (`tests/ui/data/extensible-data/builder_chains_diverge.rs`,
  `tests/ui/data/extensible-data/initializer_step_without_error_type.rs`).
- **A composite's body that calls a step outside its chains:** rustc's `E0599` on the step's input
  stays, with its help that writes the bound into the `#[use_builder]` chain. The output never says
  that the chain lacks the step
  (`tests/ui/lowering/undeclared-dependency/cgp_builder_body_undeclared_step.rs`).
- **A composite's body that calls the chain's first step twice:** the second call keeps rustc's
  `E0599`, whose suggestions do not fix the body
  (`tests/ui/lowering/undeclared-dependency/cgp_builder_body_repeats_a_step.rs`).
- **An impl beside `#[cgp_auto_dispatch]` that `[CGP-E023]` does not cover:** an impl for a number,
  a tuple, a reference, a type parameter, or an enum behind an associated type, an impl of another
  crate's trait or of a trait without a method, several impls that one macro call writes, and a
  trait with its impl that a macro called twice writes keep rustc's `E0119`, which names neither the
  macro nor a fix. So does an impl whose own bound names the macro's hidden walk, and a provider
  impl for `UseDispatch` beside `#[derive_dispatch]`'s
  (`tests/ui/wiring/conflicting-wiring/auto_dispatch_impls_for_other_types.rs`,
  `tests/ui/wiring/conflicting-wiring/auto_dispatch_impl_for_projected_type.rs`,
  `tests/ui/wiring/conflicting-wiring/auto_dispatch_impl_of_foreign_trait.rs`,
  `tests/ui/wiring/conflicting-wiring/auto_dispatch_trait_without_methods.rs`,
  `tests/ui/wiring/conflicting-wiring/auto_dispatch_impls_by_one_macro.rs`,
  `tests/ui/wiring/conflicting-wiring/auto_dispatch_traits_by_two_macro_calls.rs`,
  `tests/ui/wiring/conflicting-wiring/auto_dispatch_impl_bounded_by_walk.rs`,
  `tests/ui/wiring/conflicting-wiring/derive_dispatch_impl_beside_use_dispatch.rs`).
- **A getter's owned return that `[CGP-E071]` does not cover:** a tuple, and a type that depends on
  a parameter, keep rustc's `E0277` at the attribute, which names no getter. Beside a `String`, the
  error of a generic return is worded as the `String`'s and lost
  (`tests/ui/uncataloged/implicit-arguments/getter_traits_tuple_return.rs`,
  `tests/ui/uncataloged/implicit-arguments/getter_traits_generic_returns.rs`,
  `tests/ui/uncataloged/implicit-arguments/getter_trait_generic_beside_concrete.rs`).
- **A mistake in a `#[handle_error]` or `#[handle_log]` body that the tool does not read:** a `?` in
  an `async` function or on a closure's result, a `?` that one macro writes in a constant and in a
  method, a `?` in a function that names its `Result` through an associated type, a source that is a
  type parameter or its associated type, a `.wrap_error()` on such a source, and a log field that is
  a struct's field, that a pattern takes from a parameter, or whose type is an associated type of a
  concrete one keep rustc's errors
  (`tests/ui/uncataloged/handle-error-bodies/handle_error_async_bodies.rs`,
  `tests/ui/uncataloged/handle-error-bodies/question_mark_on_unread_operand.rs`,
  `tests/ui/uncataloged/handle-error-bodies/question_mark_in_constant_and_method.rs`,
  `tests/ui/uncataloged/handle-error-bodies/question_mark_behind_associated_type.rs`,
  `tests/ui/uncataloged/handle-error-bodies/question_mark_declared_in_other_ways.rs`,
  `tests/ui/uncataloged/handle-error-bodies/question_mark_on_several_sources.rs`,
  `tests/ui/uncataloged/handle-error-bodies/handle_error_wrap_error_on_other_receivers.rs`,
  `tests/ui/uncataloged/log-fields/log_field_projected_values.rs`,
  `tests/ui/uncataloged/log-fields/log_field_unread_values.rs`).
- **A composite's body that calls on `self` a method its `where` clause bounds an output by:**
  rustc's `E0599` on `__Context__` stays, without its help. The output never says that the method
  belongs to the chain's output, such as `WithConfig`
  (`tests/ui/lowering/undeclared-dependency/cgp_builder_where_bound_called_on_self.rs`).

## Errors needing new classes or walks

These errors are reshaped in part or not at all, and stating their cause needs a class, a walk, or a
reading of the compiler's state the tool does not have:

- **A misspelled name in the body of a misused `#[cgp_impl]`:** the `[CGP-E032]` drops the body's
  errors by their spans, so the typo appears only once the header is fixed
  (`tests/ui/lowering/wrong-component-half/consumer_trait_in_provider_impl_body_typo.rs`).
- **The key of an `@`-path entry in `[CGP-E043]`:** the message quotes the source at the key, and
  the macro gives a path key the span of its whole call. The message then reads
  ``wired for `delegate_components! { … }` ``
  (`tests/ui/wiring/unresolved-wiring-name/value_not_declared_key_shapes.rs`).
- **A component whose key is private in a dependency:** no path imports the key, and the tool does
  not say so. The header and a wiring key keep rustc's `E0425`, and a segment of an `@`-path reads
  as a type that is not declared
  (`tests/ui/wiring/unresolved-wiring-name/component_key_private.rs`).
- **A qualified key in a structural code:** `[CGP-E019]` and its neighbours print a key's type by
  its own name, so `std::io::Error` reads `Error`, and only the caret tells it from a local `Error`
  (`tests/ui/wiring/unconstrained-generic/entry_generic_qualified_key.rs`).
- **Providers that overlap in `#[check_providers]`:** for `GreetWith<T>` beside `GreetWith<u8>`,
  rustc's `E0119` stays, which names the generated check trait
  (`tests/ui/wiring/conflicting-wiring/check_providers_that_overlap.rs`). A provider that a macro of
  the program names twice by one argument gets a `[CGP-E015]` that blames a repeated entry
  (`tests/ui/wiring/conflicting-wiring/check_providers_by_one_argument.rs`).
- **Two mistakes of one kind that one macro call writes:** the call wires two paths of one context
  twice each, or registers two foreign keys. Both errors stand at one place, and rustc's messages do
  not tell the two apart. The tool words both as the first and drops the second as a repeat, so it
  shows only once the first is fixed
  (`tests/ui/wiring/conflicting-wiring/conflicts_by_one_macro_call.rs`,
  `tests/ui/wiring/orphan-rule/orphan_registrations_by_one_macro_call.rs`).
- **A `for` loop over a trait written by hand in the form of a namespace:** the tool knows such a
  trait by an entry for a component or a path, so it takes one with entries for types alone for an
  ordinary trait. A loop whose key skips its variable then gets the `[CGP-E019]` of an entry, whose
  help says to remove the loop's variables. The fix is to write the variable in the key
  (`tests/ui/wiring/unconstrained-generic/for_loop_hand_written_table.rs`).
- **A type that is no component's key beside another key of the same entry:** in
  `[NotAKey, ShowerComponent]: [u8, u16, u32]`, each parameter holds a check of both, and the error
  does not say which of them it is about. The tool leaves rustc's `E0277` on the generated
  `CanUseComponent` bound, where an entry for `NotAKey` alone gets `[CGP-E062]`. A table with
  `#[check_providers]` over such a type keeps the `E0277` too
  (`tests/ui/checks/check-trait-failure/checks/check_of_non_component_beside_others.rs`).
- **A check entry whose key is an associated type:** for `<u8 as HasKey>::Key` that stands for a
  component, the tool's `[CGP-E002]` names the provider, and the missing field stands only in
  rustc's note below. For `T::Key`, rustc's `E0277` on the generated `CanUseComponent` bound stays
  (`tests/ui/checks/check-trait-failure/checks/check_of_associated_type.rs`).
- **A bare `Error` in a struct of a `#[cgp_module]`:** beside a `Self::Error` in a function of the
  module, the tool reports the function's use as `[CGP-E035]`, whose import on the module fixes
  both. The struct's use keeps rustc's `E0425` with its suggestion to import `std::error::Error`
  (`tests/ui/lowering/undeclared-dependency/error_alias_beside_self_error_in_module.rs`).
- **An undeclared call that the tool does not recognize:** a call in a component's default method, a
  method of an ordinary trait, a call on the context through a guard such as `RefCell`'s, and the
  constant of a trait (`Self::LIMIT`) keep rustc's `E0599`, which names the generated `__Context__`
  and not the missing `#[uses]`
  (`tests/ui/lowering/undeclared-dependency/undeclared_calls_outside_impls.rs`,
  `tests/ui/lowering/undeclared-dependency/undeclared_method_of_plain_trait.rs`,
  `tests/ui/lowering/undeclared-dependency/undeclared_call_through_guard.rs`,
  `tests/ui/lowering/undeclared-dependency/undeclared_trait_constant.rs`).
- **An undeclared trait called by its own path:** for `CanGreet::greet(self)` in a `#[cgp_fn]` or a
  provider, rustc's `E0277` stays, on the bound `__Context__: CanGreet`. It never names the missing
  `#[uses(CanGreet)]`. In a provider, a call as `<Self as CanShow<u8>>::show(…)` is marked on the
  attribute instead of the code
  (`tests/ui/lowering/undeclared-dependency/undeclared_trait_called_by_its_own_path.rs`).
- **A bound that an `impl Trait` argument lacks:** for `context: &impl HasPort`, the help of the
  `[CGP-E129]` asks for the bound `impl HasPort: CanGreet`, which a signature cannot write. The fix
  is `impl HasPort + CanGreet`
  (`tests/ui/hidden/unsatisfied-dependency/generic_fn_impl_trait_argument.rs`).
- **A component's method called on another parameter than the context:** `guest.greet()` in a
  provider or a `#[cgp_fn]` whose `Guest` lacks the bound keeps rustc's `E0599`. Its last suggestion
  writes `Guest: CanGreet`, and the one before it, `Guest::greet()`, does not fix the call
  (`tests/ui/lowering/undeclared-dependency/undeclared_consumer_on_other_parameter.rs`).
- **An undeclared trait called on a value that is not the context:** for a component's method on a
  `String`, or on the result of a getter, rustc's `E0599` names the type that lacks the trait. Its
  last suggestion, `String::greet()`, does not compile
  (`tests/ui/lowering/undeclared-dependency/undeclared_calls_on_unread_receivers.rs`).
- **A provider called through the parameter of a nested function:** for `Inner::area(…)` in a
  function inside a provider's method, rustc's `E0599` stays. It suggests the consumer trait as the
  bound, where the provider trait with a context belongs
  (`tests/ui/lowering/undeclared-dependency/undeclared_calls_in_nested_fn.rs`).
- **A `[CGP-E030]` or a `[CGP-E031]` whose help is not the fix:** the type of a value counts as an
  inner provider when a `#[cgp_fn]` calls through its own parameter, or when the provider's own type
  names the component's parameter, as `ShowAs<Value>`. When several traits declare the function and
  the module has none of them in scope, the first consumer trait is named, and nothing says that
  another one fits too. In a definition inside a function that imports the trait under another name,
  the help writes the declared name, which is not in scope
  (`tests/ui/lowering/undeclared-dependency/missing_use_provider_value_parameter_in_fn.rs`,
  `tests/ui/lowering/undeclared-dependency/missing_use_provider_value_parameter_of_provider.rs`,
  `tests/ui/lowering/undeclared-dependency/undeclared_items_chosen_by_scope.rs`,
  `tests/ui/lowering/undeclared-dependency/undeclared_trait_imported_inside_function.rs`).
- **A mistake in a provider that names its own context:** in `impl<Context> Greeter for Context`, an
  undeclared requirement keeps rustc's `E0277`, whose suggestion writes a `HasField` bound out, and
  an unimported `Self::Error` keeps its `E0220`
  (`tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_explicit_context.rs`,
  `tests/ui/lowering/undeclared-dependency/self_error_explicit_context.rs`).
- **An abstract type without an import to name:** a type that no abstract-type trait declares keeps
  rustc's `E0220` on `__Context__`
  (`tests/ui/lowering/undeclared-dependency/self_type_without_abstract_type.rs`).
- **A use of `Self` in a type of a `#[cgp_module]`:** the module's attribute is the place for the
  import, `#[use_type(HasErrorType.Error)]`, and the type is then written as the bare `Error`. For
  `pub why: Self::Error` in a struct, rustc's `E0223` suggests paths on the struct's own type, and
  for a type alias, its `E0433` says that `Self` is not available. Neither names the import
  (`tests/ui/lowering/undeclared-dependency/self_error_in_module_types.rs`).
- **A requirement that the report leaves out:** for two providers that one macro writes, in one call
  or in two, a `[CGP-E036]` names the first alone. With two calls, the caret can be on the second
  one, and under threads it differs between runs. For `#[extend(HasErrorType<Error = String>)]` it
  leaves out the `String`. A provider written with `#[cgp_new_provider]` over `__Context__` gets a
  help that this attribute does not take
  (`tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_by_one_macro.rs`,
  `tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_by_two_macro_calls.rs`,
  `tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_with_equality.rs`,
  `tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_plain_provider.rs`).
- **A requirement for a trait whose error has its own message:** a provider that lacks a component's
  `Send`, `Iterator`, or `Display` keeps rustc's `E0277`, such as "`__Context__` cannot be sent
  between threads safely". The output never names `#[uses(Send)]`. Beside another requirement, a
  `[CGP-E036]` lists the trait, and the error stays
  (`tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_of_standard_traits.rs`).
- **A requirement that the report writes wrongly:** a `[CGP-E036]` writes the requirement
  `Fn(&u8) -> u8` as `Fn<(&u8,)>`, whose declaration in `#[uses]` does not compile. For two traits
  of one name, it lists the name twice, and nothing tells the two modules apart. The same holds for
  two types of one name in the arguments of a trait. For a provider that leaves a lifetime
  anonymous, as `Keeper<'_, K>`, the help writes `TagFor<&K>`, and does not ask for a name. For one
  that calls its own lifetime `'b`, beside a requirement `for<'b>`, the help writes both as `'b`,
  which does not compile
  (`tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_under_anonymous_lifetime.rs`,
  `tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_under_shared_lifetime_name.rs`,
  `tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_of_callable.rs`,
  `tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_of_two_same_names.rs`).
- **Mismatches that follow from a missing import:** an `async` method or an associated type over
  `<Self as HasErrorType>::Error`, in a provider without the import, gets an `E0271` beside the
  `[CGP-E036]` that names it. The error is on the future of the method, or on the provider's
  `Output`, and names `__Context__`. The import clears it
  (`tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_beside_mismatches.rs`).
- **A type of a requirement over every lifetime:** a provider names
  `<Self as HasView<'static>>::View` without the declaration of `for<'b> HasView<'b>`. rustc's error
  that the type is not well-formed stays beside the `[CGP-E036]`, whose declaration clears both
  (`tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_beside_types_over_lifetimes.rs`).
- **An unmet bound on the context that is no provider's requirement:** the error on a bound that a
  type in a signature needs stays as rustc wrote it, on the generated `__Context__`. So does one on
  a type that a provider writes, alone or beside a `[CGP-E036]`, and one on `&Self` that the
  component requires. The bound of a type that stands in several places gives an error for each
  (`tests/ui/lowering/undeclared-dependency/unmet_bound_on_generated_context.rs`,
  `tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_beside_other_bound.rs`,
  `tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_beside_near_bounds.rs`,
  `tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_beside_near_lifetimes.rs`,
  `tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_beside_inner_lifetimes.rs`,
  `tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_beside_own_binder.rs`,
  `tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_beside_near_ill_formed_types.rs`,
  `tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_in_nested_definitions.rs`).
- **A misspelled `#[use_type]` import without a near miss:** the name gets no help when the trait
  declares several types or none
  (`tests/ui/lowering/unresolved-imported-type/use_type_unknown_assoc_no_candidate.rs`,
  `tests/ui/lowering/unresolved-imported-type/use_type_unknown_assoc_by_path.rs`).
- **A matcher where a handler or an enum belongs:** a value matcher wired as a `Handler` names its
  expansion, `MatchWithHandlers<Product![ExtractFieldAndHandle<…>, …]>`, as the type that is not a
  provider, and one applied to a struct ends at a bound on the internal `HasFieldHandlers` trait.
  Neither says which construct the program wrote wrong
  (`tests/ui/checks/check-trait-failure/handlers/matcher_wired_to_handler.rs`,
  `tests/ui/checks/check-trait-failure/handlers/value_matcher_on_struct.rs`).
- **One implicit field read as two types:** two methods of one provider read `count` as `u32` and as
  `u64`, and rustc's `E0284` and `E0282` on the provider name `__Context__` without saying that the
  methods disagree (`tests/ui/uncataloged/implicit-arguments/implicit_conflicting_types.rs`).
- **A dispatcher wired as the entry for the type it dispatches:** the `[CGP-E020]` help names the
  provider whose requirement closes the loop (`EvalAdd`), while the fix is a wrapper provider for
  the dispatcher's own entry, which the walk cannot infer
  (`tests/ui/wiring/wiring-cycle/dispatcher_cycle.rs`).
- **Two fields of the wrong type in one provider:** the walk takes one associated type of another
  type from each impl, a field before any other. The first field is reported alone, and the other
  mistake shows in the next run
  (`tests/ui/checks/check-trait-failure/field-types/two_mistyped_fields.rs`).
- **A cycle through a plain blanket trait across two contexts:** the walk reads a plain bound on
  another type as a leaf, so the cycle is not named: merged with a missing field, it is reported as
  that bound, `Outer: Linked`, beside the field
  (`tests/ui/wiring/wiring-cycle/cross_context_cycle_reuse.rs`), and on its own the overflow keeps
  rustc's wording (`tests/ui/wiring/wiring-cycle/cross_context_cycle_reuse_distinct.rs`).
- **A turbofish type declared in a `#[handle_error]` body:** the `E0425` "cannot find type" lands on
  a type the body declares, because the macro copies the turbofish into a bound outside the body,
  and nothing in the output says so
  (`tests/ui/lowering/out-of-scope-generated-name/turbofish_type_declared_in_body.rs`). The
  attribute's [known issues](../../cgp/reference/attributes/handle_error.md#known-issues) record the
  defect.
- **An open import that omits a `#[generics]` default:** the `E0107` on the pin and on the signature
  names the alias's parameters, `Context`, `T`, and `V`, but its `help:` adds `V` to the `#[cgp_fn]`
  attribute and the opened name, and `T, V` to the signature, where the fix is the trait's argument,
  `Tags<u8>`; the `E0277` that follows asks the misplaced argument to implement the module's
  abstract-type trait (`tests/ui/lowering/module-type-parameters/cgp_module_open_omits_default.rs`).
  The open import's [known issues](../../cgp/reference/attributes/use_type.md#known-issues) record
  the limit.
- **A dyn provider that fails at its conversion:** an `AsDyn::<P>::new()` converted to a context's
  dyn type, where `P` needs a field the context lacks, keeps rustc's `E0277` on `P: Notifier<App>`,
  required for `AsDyn<P>` to implement the dyn-compatible trait; the missing field appears only in a
  `help:` note on the provider, as a truncated `HasField` bound, where a `#[check_providers]` check
  gets `[CGP-E002]` with the field as its root cause
  (`tests/ui/checks/check-trait-failure/use-site/as_dyn_conversion_unsatisfied_provider.rs`). The
  attribute's [known issues](../../cgp/reference/attributes/derive_dyn.md#known-issues) record the
  limit.
- **A first payload without a dispatched trait that has an associated type:** the macro takes the
  type through a hidden helper trait, which the enum then lacks too. The output names the payload,
  and beside it the bound on `__CgpDispatchType__HasUnit__Unit` as a second root cause, so the
  headline states neither
  (`tests/ui/hidden/unsatisfied-dependency/auto_dispatch_first_payload_missing_impl_associated_type.rs`).
- **A payload that is wired to `UseDispatch` like the enum that holds it:** where it gives an
  associated type another type, the message names `UseContext`, and no `help` follows. The provider
  of the inner enum's first variant gives the type, and nothing names it
  (`tests/ui/checks/check-trait-failure/dispatch/dispatch_nested_enum_associated_type_mismatch.rs`).
- **An empty enum dispatched for a trait with an associated type:** the tree ends at the hidden
  helper's bound on the empty variant list,
  `` `Sum![]: __CgpDispatchType__Summarizer__Summary<App, UseContext>` ``, without a `[CGP-E001]`
  headline. Nothing in the output says that the enum has no variant to take the type from
  (`tests/ui/checks/check-trait-failure/dispatch/dispatch_empty_enum_associated_type.rs`).
- **A concrete error in a `#[handle_error]` signature:** a `Result<u32, String>` return under
  `raise_error!` keeps rustc's `E0308`, "expected `String`, found associated type", which names the
  abstract `Error` and never the return type that fixes the body
  (`tests/ui/uncataloged/handle-error-bodies/handle_error_concrete_error_return.rs`).
- **`.wrap_error()` in a closure whose parameter has no written type:** the tool does not read the
  receiver, so rustc's `E0308` "expected associated type, found `ParseIntError`" stays. Nothing
  names `.raise_and_wrap_error`
  (`tests/ui/uncataloged/handle-error-bodies/handle_error_magic_calls_in_closures.rs`).
- **Two log fields that are not `LogValue`s in one call:** for two fields of one type, rustc reports
  one `E0277` at the call's caret, and for two types one each. The tool keeps them, since an error
  does not say which field it stands for (`tests/ui/uncataloged/log-fields/log_field_shapes.rs`,
  `tests/ui/uncataloged/log-fields/log_fields_of_two_types.rs`). Two calls that one macro of the
  program writes count as one call (`tests/ui/uncataloged/log-fields/log_fields_by_one_macro.rs`).
- **A `[CGP-E071]` whose help does not fit:** the help writes every getter with `&self` alone, also
  one that takes `&mut self` or a value of another type. For getter traits that one macro call
  writes, each error names the getters of all
  (`tests/ui/uncataloged/implicit-arguments/getter_traits_other_receivers.rs`,
  `tests/ui/uncataloged/implicit-arguments/getter_traits_by_one_macro.rs`).
- **A `[CGP-E072]` whose step is not the one to call first:** the tool takes the first bound that
  explains the step. That can be one of the composite's own `where` clause, of another chain, or of
  another composite whose call stands at the same place. A repeated first step is reported on
  `__Context__` when a bound of the composite's own gives `Self`. An output that the chain leaves
  unnamed shows as `__Chain0Step0__`
  (`tests/ui/lowering/undeclared-dependency/cgp_builder_where_bounds_name_outputs.rs`,
  `tests/ui/lowering/undeclared-dependency/cgp_builder_where_bound_gives_self.rs`,
  `tests/ui/lowering/undeclared-dependency/cgp_builder_body_with_two_chains.rs`,
  `tests/ui/lowering/undeclared-dependency/cgp_builder_steps_by_one_macro.rs`,
  `tests/ui/lowering/undeclared-dependency/cgp_builder_unnamed_outputs.rs`).
- **A failure lost beside a rejected derive:** the tool drops the failure of a call on an enum that
  never had the derive, when it shares its name with a rejected one, or when one macro writes both.
  It shows once the derive's error is fixed. A failure with another cause stays whole, with a help
  that asks for the derive that failed
  (`tests/ui/data/extensible-data/auto_dispatch_rejected_derive_same_name.rs`,
  `tests/ui/data/extensible-data/auto_dispatch_rejected_derive_by_macro.rs`,
  `tests/ui/data/extensible-data/rejected_derive_beside_other_cause.rs`).
- **A `[CGP-E080]` to a `[CGP-E082]` whose help is not the fix:** the error of any type parameter
  counts as the context's, so a `?` into `Other::Error` or in a nested function gets the help of a
  magic method. A raise bound on another type counts as the context's too. In an arm of the
  program's own `match`, an untyped raise names that one's source. Calls of the raise and wrap
  traits by hand are worded as magic methods, and an untyped `.raise_and_wrap_error()` as
  `.raise_error()`, whose help would lose the message. For a concrete context, a `[CGP-E082]` speaks
  of an abstract `Error` that is a concrete type. For functions that one macro writes twice, each
  error names the first one's source. The type of an error that borrows from an argument is written
  as `Misread<'_>`, whose `'_` does not compile in any of the helps, and a bound over every lifetime
  does not count as declaring it
  (`tests/ui/uncataloged/handle-error-bodies/foreign_error_with_lifetime.rs`,
  `tests/ui/uncataloged/handle-error-bodies/question_mark_into_other_error_types.rs`,
  `tests/ui/uncataloged/handle-error-bodies/question_mark_in_nested_fn.rs`,
  `tests/ui/uncataloged/handle-error-bodies/question_mark_on_several_sources.rs`,
  `tests/ui/uncataloged/handle-error-bodies/raise_and_wrap_called_by_hand.rs`,
  `tests/ui/uncataloged/handle-error-bodies/handle_error_bodies_by_one_macro.rs`,
  `tests/ui/uncataloged/handle-error-bodies/handle_error_for_concrete_context.rs`,
  `tests/ui/lowering/undeclared-dependency/untyped_raise_in_match.rs`,
  `tests/ui/lowering/undeclared-dependency/untyped_raise_and_wrap.rs`).
- **A `[CGP-E083]` whose help is not the fix:** the shorthand `?who` is written over the field's
  key, and does not compile when the variable has another name. For an associated type of a
  parameter or an `impl Trait`, the help writes a bound that does not compile the function. For a
  module's own type, it asks for a bound that `?item` does not need. A `Vec<T>` gets no help
  although `T` is bounded by `Debug`. Beside a field that the tool cannot read, the error of that
  field is worded as the other's and lost. When one macro of the program writes two log calls, the
  message can name a field of the other call (`tests/ui/uncataloged/log-fields/log_field_values.rs`,
  `tests/ui/uncataloged/log-fields/log_field_types.rs`,
  `tests/ui/uncataloged/log-fields/log_fields_in_other_hosts.rs`,
  `tests/ui/uncataloged/log-fields/log_field_unread_values.rs`,
  `tests/ui/uncataloged/log-fields/log_two_calls_by_one_macro.rs`).
- **A `UseDyn` field of the provider trait:** `Arc<dyn Greeter<App>>` keeps rustc's two `E0038`s
  before the tool's error for the `UseDyn` bound. Each `E0038` suggests a `&self` argument that does
  not compile. Only the tool's error names `DynGreeter<App>`, in its help
  (`tests/ui/lowering/dyn-incompatible-trait/use_dyn_field_of_provider_trait.rs`).
- **An entry for one type at two places of a generic context:** the tool counts an entry of
  `<T> Pair<T, T>` as one of `Pair<u8, u16>`, since it compares each argument alone. The `help` for
  the second can then name a near miss that its wiring does not have
  (`tests/ui/checks/unregistered-namespace-path/near_miss_in_a_table_of_one_argument.rs`).
- **A provider whose header takes an associated type of the impl's own parameter:** for a header
  such as `Shower<Self::Value>`, the check of another type keeps the `[CGP-E002]` with the
  compiler's notes. They name both types for a type of the context, and only the header's own form
  for `(T, T::Value)`. A type that no parameter decides, as `<App as HasValue>::Value`, gets the
  `[CGP-E127]`, and so does a header that differs in another place too
  (`tests/ui/checks/check-trait-failure/providers/provider_for_associated_type_of_parameter.rs`).
- **A provider with an impl for another instance of its type:** `Say<u8>` is wired, and only
  `Say<u16>` implements the provider trait. The tool looks for an argument of the trait that the
  impl does not take, so it finds none, and the `[CGP-E002]` keeps the compiler's notes, which name
  both instances. A table that has its entries for another instance gets the `[CGP-E114]`
  (`tests/ui/checks/check-trait-failure/providers/provider_for_another_instance.rs`).
- **A provider that asks for its own component in its own table:** the compiler makes the same
  lookup when a provider's own impl does not match, so the tool takes the bound for such a wrong
  turn. It names no cause, and rustc's error stays, whose notes name the bound. A bound on any other
  key gets the `[CGP-E114]`
  (`tests/ui/checks/check-trait-failure/missing-wiring/provider_asks_for_its_own_component.rs`).
- **Path entries beside another blanket entry:** `@cgp.core.log` entries on a context that joins no
  namespace, beside a bare-key `for` loop over `DefaultImpls1<Component>`, read as unwired without
  the namespace help, since a namespace join would overlap the loop's blanket entry
  (`tests/ui/hidden/unsatisfied-dependency/log_paths_beside_default_impls_loop.rs`).
- **A borrowing enum under `#[cgp_auto_dispatch]`:** a call on an enum that borrows its payload's
  data keeps rustc's `E0521`, whose note names the `'static` lifetime that the macro's bound
  implies. Nothing names the fix, a receiver borrowed for a lifetime the trait declares
  (`tests/ui/uncataloged/macro-defects/auto_dispatch_borrowing_enum.rs`).

## What good presentation looks like

The bar is the one the check-trait-failure family meets: lead with the cause as one plain sentence,
name the decoded construct, give a short dependency path, and never let a misleading `rustc`
heuristic outrank the real cause. For the shapes above, that means naming the construct the program
wrote in place of the machinery it expands to, and keeping only suggestions that compile. The
[CGP-side tooling notes](../../cgp/errors/checks/check-trait-failure.md#how-cargo-cgp-presents-it)
describe the same extraction from the catalog side and are the reference to build against.
