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
  `tests/ui/lowering/undeclared-dependency/error_alias_in_provider_body.rs`).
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
  `__Components__` (`tests/ui/wiring/orphan-rule/two_orphan_registrations.rs`). One such
  registration beside a legal one for `Box<Local>` or `dyn LocalTrait` keeps it too, since the tool
  counts both (`tests/ui/wiring/orphan-rule/orphan_registration_beside_boxed_registration.rs`).
- **An orphan registration for a type with a type parameter inside it:** the tool has no wording for
  such a key, so an impl such as `impl<T> AppNamespace<()> for Vec<T>` keeps rustc's `E0117`
  (`tests/ui/wiring/orphan-rule/hand_written_orphan_registrations.rs`).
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
- **A `Symbol!` digit tag in a direct field read:** `pair.get_field(PhantomData::<Symbol!("0")>)` on
  a tuple struct keeps rustc's `E0277`, whose labels list the `Index<0>` and `Index<1>` tags the
  struct implements; the same tag reached through a check is a missing field with an `Index<0>` help
  (`tests/ui/checks/check-trait-failure/fields/symbol_tag_on_tuple_struct.rs`).
- **An unconstrained parameter the structural codes do not word:** a lifetime of a context's entry
  that the provider uses, a blanket entry keyed by its own parameter, and a `#[default_impl]` of a
  generic provider struct at a path key or with a second parameter keep rustc's `E0207`s, whose
  suggestions (adding the parameter to the context, or removing it) do not compile
  (`tests/ui/wiring/unconstrained-generic/entry_lifetime_not_in_key.rs`,
  `tests/ui/wiring/unconstrained-generic/entry_generic_blanket_key.rs`,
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
- **An overflow beside an undeclared provider:** the tool drops the `E0275` that follows from an
  entry by the context as the entry writes it. One on `App<u32>` therefore stays beside an entry of
  `App<T>` (`tests/ui/wiring/unresolved-wiring-name/value_not_declared_generic_context.rs`). When
  a macro writes the entry for two contexts, the overflow of one of them stays
  (`tests/ui/wiring/unresolved-wiring-name/values_wired_by_one_macro.rs`,
  `tests/ui/wiring/unresolved-wiring-name/paths_wired_by_one_macro.rs`).
- **An overflow after a key that is not imported:** the tool expects an overflow only from an
  entry's value. A call on the context therefore keeps its `E0275` beside the `[CGP-E041]`
  (`tests/ui/wiring/unresolved-wiring-name/component_not_imported_called.rs`).
- **A key whose only parameter is a lifetime:** the header derives the key without the lifetime, and
  rustc's `E0726` suggests `impl Reader<'_><'a>`. Nothing says that the attribute should name the
  key (`tests/ui/wiring/unresolved-wiring-name/provider_header_lifetime_key.rs`).
- **A generic provider whose header names the consumer trait:** a call that fails for that alone
  stays beside the `[CGP-E032]`, since the tool compares the provider's name without its arguments
  (`tests/ui/lowering/wrong-component-half/consumer_trait_in_generic_provider_impl.rs`).
- **A misused `#[cgp_impl]` that names its context, or that a macro writes:** the decisions on
  `[CGP-E032]`, `[CGP-E034]`, and `[CGP-E037]` know the impl by the context parameter that the macro
  inserts. A header such as `impl<Context> CanGreet for Context` lacks it, so rustc's errors on the
  generated code stay. They stay as well for a provider that is an alias or is not declared, and for
  a header from a `macro_rules!` macro
  (`tests/ui/lowering/wrong-component-half/consumer_trait_in_provider_impl_shapes.rs`,
  `tests/ui/lowering/wrong-component-half/consumer_trait_in_provider_impl_from_macro.rs`,
  `tests/ui/lowering/wrong-component-half/consumer_trait_in_inner_bound_shapes.rs`,
  `tests/ui/lowering/wrong-component-half/uses_provider_trait_shapes.rs`).
- **A provider header whose derived key is another struct:** a component with `name: AreaKey<Shape>`
  leaves the name `AreaCalculatorComponent` free, and the program may give it to a struct of its
  own. A header `impl AreaCalculator<Square>` then reaches that struct. When the struct takes a
  parameter, rustc's `E0107` says so and stays. A second error names `AreaKey<Square>` inside an
  `IsProviderFor` bound, and nothing says that the attribute should name that key
  (`tests/ui/wiring/unresolved-wiring-name/provider_header_names_another_struct.rs`).
- **A provider impl a macro writes without `#[cgp_provider]`:** the `[CGP-E039]` covers only an impl
  whose trait reference the program wrote, so an impl a `macro_rules!` macro writes falls to the
  `[CGP-E002]` text rewrite, which calls the impl's parameter a context, over rustc's list of
  `IsProviderFor` implementors
  (`tests/ui/lowering/provider-impl-without-macro/provider_impl_from_macro_rules.rs`). A provider
  whose `IsProviderFor` impl covers fewer contexts than its provider-trait impl falls to the same
  text rewrite
  (`tests/ui/lowering/provider-impl-without-macro/provider_impl_with_partial_marker.rs`), and so
  does a provider that is a tuple, a primitive, or an alias
  (`tests/ui/lowering/provider-impl-without-macro/provider_impl_without_macro_self_types.rs`). For a
  provider with arguments, the impl is `[CGP-E039]`, and a failing check of it stays beside the
  report
  (`tests/ui/lowering/provider-impl-without-macro/provider_impl_without_macro_generic_provider.rs`).
- **A data operation's tag with a computed index:** the data-call anchor reads a const argument only
  when it is a literal, bare or in braces, since evaluating a constant from inside the emitter could
  report into the diagnostic it is rewriting. A `build_field` set twice through `Index<{ 0 + 1 }>`
  therefore keeps rustc's `E0271` on the builder's `Mapper`, where `Index<1>` reads
  ``[CGP-E050] field `1` of `Pair` is already set``
  (`tests/ui/data/extensible-data/build_field_twice_computed_tag.rs`).
- **A misspelled tag on the builder of a struct with one field:** only one `BuildField` impl
  applies, so rustc reports the tag as an `E0308` that compares two characters. The tool's note
  shows both names, and the headline states no cause. The data-call anchor finds the missing field,
  but takes an `E0308` only for the state of a field or a variant, since a mismatched argument is
  usually a plain type error
  (`tests/ui/data/extensible-data/build_field_misspelled_last_field.rs`).
- **A builder step on a struct without fields:** the tool knows a builder by its marker parameters,
  and the builder of such a struct has none. The step's error names the generated type
  `__PartialApp` and its unmet `UpdateField` bound, where a struct with another field reads
  ``missing field `config` on `App` ``
  (`tests/ui/data/extensible-data/builder_step_on_struct_without_fields.rs`).
- **A builder step on an optional builder:** a step needs its field unset, and `to_optional` holds
  every field as optional. The headline names the `Mapper` of `UpdateField` on the generated type
  `__PartialApp`, where a field that is set reads ``field `port` of `App` is already set``
  (`tests/ui/data/extensible-data/builder_step_on_optional_builder.rs`).
- **A missing field on an enum:** a provider that reads a field of a context which is an enum makes
  the tool panic. The emitter contains the panic, so rustc's error stays, with a note that asks the
  user to report a bug in the tool. The code that offers the `Index` of a tuple field asks the
  compiler for the fields of the one variant that a struct has, before it checks the kind of the
  type (`tests/ui/checks/check-trait-failure/fields/enum_context_field.rs`).
- **A dispatched payload that is a reference to a type of the crate:** the `help` treats it as a
  foreign type. The payload struct that it writes, `pub struct Square(pub &Square);`, lacks a
  lifetime and takes the name of the type inside. It also says that an impl for `&Square` conflicts
  with the macro's blanket impl, where an impl for `&'static Square` compiles
  (`tests/ui/hidden/unsatisfied-dependency/auto_dispatch_borrowed_payload_missing_impl.rs`).
- **A dispatched payload that is a dispatched enum itself:** where the inner enum gives an
  associated type another type than the first variant, the `help` says to make the inner enum's
  impl give the required one. `#[cgp_auto_dispatch]` writes that impl, and takes the type from the
  inner enum's own first variant, which the `help` does not name
  (`tests/ui/hidden/unsatisfied-dependency/auto_dispatch_nested_enum_associated_type_mismatch.rs`).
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
- **A composite's body out of order that the tool does not recognize:** a step passed as a value,
  the chain's first step called twice, and a body under a renamed `#[cgp_builder]` keep rustc's
  `E0599`, whose suggestions do not fix the body
  (`tests/ui/lowering/undeclared-dependency/cgp_builder_steps_called_in_other_forms.rs`,
  `tests/ui/lowering/undeclared-dependency/cgp_builder_body_repeats_a_step.rs`,
  `tests/ui/lowering/undeclared-dependency/cgp_builder_under_renamed_macro.rs`).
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
  an `async` function or on a closure's result, a `?` in a function that names its `Result` through
  an associated type, a source that is a type parameter or its associated type, a `.wrap_error()` on
  such a source, a log field that is a struct's field, that a pattern takes from a parameter, or
  whose type is an associated type of a concrete one, and every mistake under a renamed host macro
  keep rustc's errors
  (`tests/ui/uncataloged/handle-error-bodies/handle_error_async_bodies.rs`,
  `tests/ui/uncataloged/handle-error-bodies/question_mark_on_unread_operand.rs`,
  `tests/ui/uncataloged/handle-error-bodies/question_mark_behind_associated_type.rs`,
  `tests/ui/uncataloged/handle-error-bodies/question_mark_declared_in_other_ways.rs`,
  `tests/ui/uncataloged/handle-error-bodies/question_mark_on_several_sources.rs`,
  `tests/ui/uncataloged/handle-error-bodies/handle_error_wrap_error_on_other_receivers.rs`,
  `tests/ui/uncataloged/handle-error-bodies/handle_error_under_renamed_macro.rs`,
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
- **The fix of `[CGP-E070]` on another impl's attribute:** the tool looks for the attribute to edit
  in the source above the impl. When the impl's own stands inside `cfg_attr`, the search takes the
  provider attribute of an earlier impl, or one that a comment spells, and the fix names the
  component there (`tests/ui/wiring/unresolved-wiring-name/derived_component_earlier_attribute.rs`,
  `tests/ui/wiring/unresolved-wiring-name/derived_component_commented_attribute.rs`).
- **The fix of `[CGP-E070]` for a key imported under another name:** a `use` that renames the key
  counts as an import of it, so the fix names the key by the name that the module lacks
  (`tests/ui/wiring/unresolved-wiring-name/provider_header_key_in_scope.rs`).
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
- **An unused parameter of a `cgp_namespace!` entry:** `<T> GreeterComponent: GreetHello` reads as
  the `[CGP-E018]` of a `#[default_impl]`, which the program does not have. The entry lowers to an
  impl of the same shape, and the stage of `[CGP-E018]` runs before the one of `[CGP-E019]`. The
  fix is to remove `<T>` from the entry
  (`tests/ui/wiring/unconstrained-generic/namespace_entry_unused_generic.rs`). For a redirect, the
  message also names the generated `RedirectLookup` as the provider
  (`tests/ui/wiring/unconstrained-generic/namespace_redirect_unused_generic.rs`).
- **A const parameter of a registered provider struct:** the `[CGP-E018]` of `ShowPadded<N>` asks
  for its impl without `N`, which cannot be written. The tool looks for type parameters alone in the
  provider, so it takes `N` as unused there. The fix is to register one value, such as
  `ShowPadded<8>` (`tests/ui/wiring/unconstrained-generic/default_impl_const_parameter.rs`). The
  `[CGP-E019]` of an entry asks for a concrete type in place of a const parameter, where a value
  belongs (`tests/ui/wiring/unconstrained-generic/entry_generic_kinds.rs`).
- **A lifetime parameter of a registered provider struct:** the `[CGP-E018]` of `ShowRef<'a>` asks
  for its impl without `'a`, for the same reason as with a const parameter. The fix is to register
  one lifetime, such as `ShowRef<'static>`. A `cgp_namespace!` entry whose provider alone uses its
  lifetime gets this message too
  (`tests/ui/wiring/unconstrained-generic/default_impl_lifetime_parameter.rs`).
- **A bound on the entry itself:** a hand-written entry whose bound asks for its own `Delegate`
  keeps rustc's `E0207`, since the tool counts a bound that rustc leaves out
  (`tests/ui/wiring/unconstrained-generic/entry_bound_on_itself.rs`).
- **Entries that a program's own macro writes:** they share one caret. The tool does not recognize a
  conflict between two of them, and one with an entry elsewhere can name another context that the
  macro wires (`tests/ui/wiring/conflicting-wiring/entries_wired_by_one_macro.rs`).
- **A repeated entry under `#[check_providers]`:** rustc's `E0119` stays, which names the generated
  check trait and puts both carets on the table
  (`tests/ui/wiring/conflicting-wiring/check_providers_entry_twice.rs`).
- **A check entry that conflicts with another impl than its own copy:** the tool reads the check at
  the caret alone. For two entries that only overlap, such as `ShowerComponent: T` and
  `ShowerComponent: u8`, the `[CGP-E015]` says that one of them is listed twice
  (`tests/ui/wiring/conflicting-wiring/check_entries_that_overlap.rs`). It says the same of an entry
  whose check trait the program also implements by hand
  (`tests/ui/wiring/conflicting-wiring/check_entry_beside_impl_by_hand.rs`).
- **A repeated entry beside other checks at one place:** the tool reads the first check at the
  caret. For an entry of a list of parameters, the `[CGP-E015]` can name a parameter that is listed
  once. When one macro of the program's own writes the tables of several contexts, one `[CGP-E015]`
  names the first context, and the errors on the others are dropped
  (`tests/ui/wiring/conflicting-wiring/check_entries_at_one_place.rs`).
- **A repeated entry under a renamed `delegate_and_check_components!`:** the tool knows the macro by
  the name in its call. Under another name, a `[CGP-E015]` that blames `check_components!` follows
  the `[CGP-E010]` on the same entry
  (`tests/ui/wiring/conflicting-wiring/check_entry_twice_renamed_macro.rs`).
- **A `for` loop that `[CGP-E017]` cannot report:** a loop whose key skips its variable keeps
  rustc's `E0207`s when the key is a generic type such as `Wrap<U>`, or when the loop is in a
  `cgp_namespace!` body (`tests/ui/wiring/unconstrained-generic/for_loop_unreported_keys.rs`). It
  also keeps them when the first entry of the loop uses the variable and a later one skips it, since
  the tool reads the first entry alone
  (`tests/ui/wiring/unconstrained-generic/for_loop_several_keys.rs`).
- **A `for` loop over a namespace with entries for types alone:** the tool knows a program's
  namespace by an entry for a component or a path, so it takes this one for an ordinary trait. A
  loop whose key skips its variable then gets the `[CGP-E019]` of an entry, whose help says to
  remove the loop's variables. The fix is to write the variable in the key
  (`tests/ui/wiring/unconstrained-generic/for_loop_table_of_types.rs`).
- **A check entry that is no component:** `check_components!` over a type that keys no provider
  trait keeps rustc's `E0277` on the generated `CanUseComponent` bound. Nothing says that the entry
  is no component's key (`tests/ui/checks/check-trait-failure/checks/check_of_non_component.rs`).
- **A bare `Error` beside `Self::Error` in one provider:** the tool rewords `Self::Error` as
  `[CGP-E035]`, whose import fixes both uses. That report explains the component's requirement, so
  the emitter never looks for the bare `Error`, and rustc's `E0425` stays with its suggestion to
  import `std::error::Error`
  (`tests/ui/lowering/undeclared-dependency/error_alias_beside_self_error.rs`).
- **An undeclared call that the tool does not recognize:** a function passed as a value
  (`.map_err(Self::raise_error)`), a call in a component's default method, a method of an ordinary
  trait, a receiver that only type checking could tell, a body under a renamed macro
  (`cgp_impl as provider_impl`), and a trait that the impl bounds another type by keep rustc's
  `E0599`, which names the generated `__Context__` and not the missing `#[uses]`
  (`tests/ui/lowering/undeclared-dependency/undeclared_trait_passed_as_function.rs`,
  `tests/ui/lowering/undeclared-dependency/undeclared_calls_outside_impls.rs`,
  `tests/ui/lowering/undeclared-dependency/undeclared_method_of_plain_trait.rs`,
  `tests/ui/lowering/undeclared-dependency/undeclared_uses_trait_receivers_in_impl.rs`,
  `tests/ui/lowering/undeclared-dependency/undeclared_items_under_renamed_macros.rs`,
  `tests/ui/lowering/undeclared-dependency/undeclared_trait_bounded_on_another_type.rs`).
- **A `[CGP-E030]` or a `[CGP-E031]` whose help is not the fix:** a `#[cgp_fn]` body's call on a
  `String` or on a clone of another parameter counts as a call on the context. A component's own
  parameter, or one of a nested function, counts as an inner provider. A trait that is not in scope
  can be named in place of the imported one of the same method. A trait imported under another name
  is written by its own, which the module lacks. A trait that another crate makes public under two
  names is written by the one on the shorter path, whichever the module imports. Of two calls that a
  macro writes at one place, the last one decides for both. `Self::method(self, value)` leaves the
  type of `value` for the reader. A `[CGP-E031]` writes the provider trait by the name of its
  declaration, which a crate can make public under another name alone
  (`tests/ui/lowering/undeclared-dependency/undeclared_uses_trait_receivers_in_fn.rs`,
  `tests/ui/lowering/undeclared-dependency/missing_use_provider_component_parameter.rs`,
  `tests/ui/lowering/undeclared-dependency/undeclared_calls_in_nested_fn.rs`,
  `tests/ui/lowering/undeclared-dependency/undeclared_trait_shared_name_noted.rs`,
  `tests/ui/lowering/undeclared-dependency/undeclared_calls_by_one_macro.rs`,
  `tests/ui/lowering/undeclared-dependency/undeclared_trait_called_by_path.rs`,
  `tests/ui/lowering/undeclared-dependency/undeclared_trait_shared_by_components.rs`,
  `tests/ui/lowering/undeclared-dependency/undeclared_trait_renamed_import.rs`,
  `tests/ui/lowering/undeclared-dependency/undeclared_trait_two_public_names.rs`,
  `tests/ui/lowering/undeclared-dependency/missing_use_provider_reexported_names.rs`).
- **A mistake in a provider that names its own context:** in `impl<Context> Greeter for Context`, an
  undeclared requirement keeps rustc's `E0277`, whose suggestion writes a `HasField` bound out, and
  an unimported `Self::Error` keeps its `E0220`
  (`tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_explicit_context.rs`,
  `tests/ui/lowering/undeclared-dependency/self_error_explicit_context.rs`).
- **An abstract type outside a method, or without an import to name:** `Self::Error` in a provider's
  associated type or `where` clause keeps rustc's `E0220` on `__Context__`, and so does a type that
  no abstract-type trait declares
  (`tests/ui/lowering/undeclared-dependency/self_error_outside_methods.rs`,
  `tests/ui/lowering/undeclared-dependency/self_type_without_abstract_type.rs`).
- **An import that the program cannot write:** a `[CGP-E035]` on `Self::Freight` names the trait of
  the abstract type by its declaration. A crate can make that trait public under another name alone,
  which the import then needs
  (`tests/ui/lowering/undeclared-dependency/self_type_reexported_trait.rs`).
- **A requirement that the report leaves out:** a `[CGP-E036]` drops the impl's later errors on the
  context, also those of another bound, which show once the first is fixed. For two providers that
  one macro writes, in one call or in two, it names the first alone. With two calls, the caret can
  be on the second one, and under threads it differs between runs. For
  `#[extend(HasErrorType<Error = String>)]` it leaves out the `String`. A provider written with
  `#[cgp_new_provider]` over `__Context__` gets a help that this attribute does not take
  (`tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_beside_other_bound.rs`,
  `tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_by_one_macro.rs`,
  `tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_by_two_macro_calls.rs`,
  `tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_with_equality.rs`,
  `tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_plain_provider.rs`).
- **A requirement that the report writes wrongly:** a `[CGP-E036]` lists a requirement over every
  lifetime beside another one, and leaves out its `for<'b>`. The help `#[uses(CanBorrow<'b>)]` then
  names a lifetime that the provider does not declare. A trait that the component requires in two
  places, such as a `where` clause and `#[extend]`, is named twice in the message and the help
  (`tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_beside_every_lifetime.rs`,
  `tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_order.rs`).
- **Errors that follow from a missing import:** a provider that writes
  `<Self as HasErrorType>::Error` in a signature without the import gets the `[CGP-E036]` that names
  it, and two of rustc's errors beside it, on a type that is not well-formed and on a stricter impl.
  Both name `__Context__`, and the import clears all three
  (`tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_beside_qualified_type.rs`).
- **An unmet bound on the context that is no provider's requirement:** the error on a requirement
  over every lifetime, and one on a bound that a type in a signature needs, stay as rustc wrote
  them, on the generated `__Context__`
  (`tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_lifetimes.rs`,
  `tests/ui/lowering/undeclared-dependency/unmet_bound_on_generated_context.rs`).
- **A misspelled `#[use_type]` import without the right help:** a use in an associated type keeps
  rustc's help, which respells the use and leaves the import wrong. A name without a near miss gets
  no help when the trait declares several types or none. A trait imported under another name keeps
  rustc's help too, and so does one that its crate makes public under a new name alone. When the
  trait has a method that returns an `impl Trait` or is an `async fn`, the tool panics on it and
  leaves rustc's help on every misspelled import of the crate. A qualified path that a macro writes
  gets a help about an import that is not there
  (`tests/ui/lowering/unresolved-imported-type/use_type_unknown_assoc_outside_methods.rs`,
  `tests/ui/lowering/unresolved-imported-type/use_type_unknown_assoc_no_candidate.rs`,
  `tests/ui/lowering/unresolved-imported-type/use_type_unknown_assoc_by_path.rs`,
  `tests/ui/lowering/unresolved-imported-type/qualified_path_unknown_assoc_by_macro.rs`,
  `tests/ui/lowering/unresolved-imported-type/use_type_unknown_assoc_renamed_trait.rs`,
  `tests/ui/lowering/unresolved-imported-type/use_type_unknown_assoc_reexported_trait.rs`,
  `tests/ui/lowering/unresolved-imported-type/use_type_unknown_assoc_beside_returned_impl.rs`).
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
- **A growing lookup reached from elsewhere:** the walk names the first obligation that a later one
  repeats with other types, which is not always the one that grows. When the checked component only
  requires the growing one, `[CGP-E021]` names the component's provider as the larger type, and its
  help names no provider
  (`tests/ui/wiring/wiring-cycle/growing_lookup_below_another_component.rs`). When the check is for
  another type of the same component, the help says to replace that type's provider, which is sound
  (`tests/ui/wiring/wiring-cycle/growing_lookup_from_another_type.rs`).
- **A field of the wrong type beside a missing one:** the walk searches a provider's impl for a
  mismatch only once every trait that it asks for is there, so the missing field is reported alone,
  and the other mistake shows in the next run
  (`tests/ui/checks/check-trait-failure/field-types/mistyped_field_beside_missing_field.rs`,
  `tests/ui/lowering/wrong-component-half/consumer_trait_in_provider_impl_two_needs.rs`).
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
- **A log field whose type leaves out a lifetime of the function:** for a parameter such as
  `names: &[&str]` or `nick: Option<&str>`, the tool panics on a check of its own. rustc's error
  stays, with a note that asks to report a bug in the tool. No fixture shows it, since the note
  names a line of the tool's source.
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
  `__Context__` when a bound of the composite's own gives `Self`. A step in a nested function counts
  as the composite's. An output that the chain leaves unnamed shows as `__Chain0Step0__`
  (`tests/ui/lowering/undeclared-dependency/cgp_builder_where_bounds_name_outputs.rs`,
  `tests/ui/lowering/undeclared-dependency/cgp_builder_where_bound_gives_self.rs`,
  `tests/ui/lowering/undeclared-dependency/cgp_builder_body_with_two_chains.rs`,
  `tests/ui/lowering/undeclared-dependency/cgp_builder_steps_by_one_macro.rs`,
  `tests/ui/lowering/undeclared-dependency/cgp_builder_steps_in_other_functions.rs`,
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
- **A fix for one instance of a generic context:** the tool reads the wiring of `Store<u8>` from
  every table of the struct `Store`. The `help` for `Store<u8>` can therefore name a near miss that
  only `Store<u16>` wires, or ask for an `open` statement that only the entries of `Store<u16>`
  need. The route of an error raiser and the delegate of a hand-written impl can come from the other
  instance too. A call on `Store<u16>`, wired by a hand-written impl, keeps rustc's `E0599` where
  `delegate_components!` wires the component on `Store<u8>`
  (`tests/ui/checks/unregistered-namespace-path/near_miss_in_another_instance.rs`,
  `tests/ui/checks/check-trait-failure/dispatch/entries_without_open_in_another_context.rs`,
  `tests/ui/checks/check-trait-failure/errors/raise_provider_in_several_contexts.rs`,
  `tests/ui/hidden/unsatisfied-dependency/hand_delegates_in_several_contexts.rs`,
  `tests/ui/hidden/unsatisfied-dependency/hand_delegates_beside_macro_wiring.rs`).
- **An empty table that the context names by an associated type:** a provider that looks a key up in
  `Self::Table` reads as if the table were wired as a provider. The `[CGP-E115]` says that the table
  is no provider, where an entry for the key is missing. Its `help` can credit the table with a
  component that the real provider provides
  (`tests/ui/checks/check-trait-failure/providers/table_from_associated_type.rs`).
- **A context that is required over every lifetime:** a provider that requires
  `for<'a> View<'a>: CanGreet` keeps the lifetime in the context, and the requirements below have
  theirs erased, so the tool does not take the two for one type. A `View` without the wiring reads
  as "not a provider", `[CGP-E115]`, where an entry is missing
  (`tests/ui/checks/check-trait-failure/resolution/every_lifetime_context_unwired.rs`). Any other
  cause below such a context is right, and the chain shows the context's own wiring as a step.
- **A pinned `Delegate` on a provider's own table:** a provider that requires its own table to map a
  key to one provider, where the table maps it to another, keeps rustc's `E0271`. The tool takes a
  lookup on a provider with an impl of its own for a dead end. The same mismatch on the context's
  table gets a `[CGP-E005]` headline
  (`tests/ui/checks/check-trait-failure/types/delegate_type_mismatch.rs`).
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
