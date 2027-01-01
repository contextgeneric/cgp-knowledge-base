# Usability issues

This document lists the errors whose cause `cargo-cgp` prints but buries, and the faults of the
tool's own messages. A buried cause is one that a careful reader could find in the output, so the
work on such an error is to state it better. A fault is a false statement, advice that fails, or
an error that the tool loses beside another one. A cause that the output lacks for another reason
is a [hidden root cause](hidden-root-cause.md).

An entry is here for one of three reasons, by [what the tool is
for](https://github.com/contextgeneric/cargo-cgp/blob/main/AGENTS.md#what-the-tool-is-for): its
error is semantic, it is a mistake in a wiring table that is hard to read, or the output is worse
than rustc's own. [Left to rustc](#left-to-rustc) names the kinds of mistake that are no work for
the tool. [The index](README.md) says when an entry may be worked on.

Each entry names the fixtures that show it, under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui), and an entry
without one says so. Most of their headers have the quality `usability`. A few have `acceptable`
or `local`, since the fixture was written for something else and shows the entry beside it. When a
message reaches the bar, the header changes to `acceptable`, and the entry goes.

## Checks

- **A check that carries a generic parameter:** `check_components! { <T> App<T> { … } }` gets a
  `[CGP-E002]`, which says that the provider trait is not implemented. The missing field stands only
  in a `help` below it. The resolver solves under an empty parameter environment, where the solver
  does not prove a wiring lookup that names the check's own `T`, so a walk would report a wired
  component as missing. It declines any seed that holds a type parameter
  (`tests/ui/checks/check-trait-failure/generic/generic_check_context.rs`). The same seed comes from
  a generic wrapper impl (`tests/ui/checks/check-trait-failure/generic/generic_wrapper_impl.rs`) and
  from an overflow (`tests/ui/wiring/wiring-cycle/generic_check_cycle.rs`). A check or a call of one
  instantiation resolves as usual. For a component that is named like one of CGP's own, such as
  `Runner`, `Handler`, or `Logger`, not even the `[CGP-E002]` comes, and rustc's `E0277` with the
  `IsProviderFor` bound stays, since [the name
  map](../implementation/reshapes/text-rewrite.md#component-markers) then knows two components. No
  fixture shows that one.
- **A lifetime requirement on a check entry:** an error detail borrowed through a wrapper that
  needs `'static` details, or a provider bounded on `FieldsRef<'b>` for every lifetime and checked
  for an enum with a lifetime, fails with a bare `E0477` on the check entry. The resolver walks
  trait obligations, and a lifetime requirement gives it no chain to the bound that demands
  `'static` (`tests/ui/checks/ordinary-trait-bound/borrowed_detail.rs`,
  `tests/ui/data/extensible-data/fields_ref_for_all_lifetimes.rs`). An enum with a lifetime
  parameter that `UseDispatch` dispatches by reference fails in the same way, with an `E0477` for
  each type that borrows (`tests/ui/checks/enum-dispatch/dispatch_borrowing_enum_by_ref.rs`).
- **A check entry whose key is an associated type:** for `<u8 as HasKey>::Key` that stands for a
  component, the tool's `[CGP-E002]` names the provider, and the missing field stands only in
  rustc's note below. For `T::Key`, rustc's `E0277` on the generated `CanUseComponent` bound stays
  (`tests/ui/checks/check-tables/check_of_associated_type.rs`).
- **An unwired component whose parameters cannot be `()`, checked without any:** for two parameters
  or a lifetime, rustc's text stays, as
  `` the trait bound `Unwired: CanUseComponent<JoinerComponent>` is not satisfied ``. It names
  neither the missing entry nor the missing parameters. With one type parameter, the message is
  `[CGP-E113]`, and once the component is wired, it is `[CGP-E060]`
  (`tests/ui/checks/check-tables/two_parameters_checked_without_any.rs`).
- **A type that is no component's key beside another key of the same entry:** in
  `[NotAKey, ShowerComponent]: [u8, u16, u32]`, each parameter holds a check of both, and the tool
  does not tell which of them the error is about. It leaves rustc's `E0277` on the generated
  `CanUseComponent` bound, where an entry for `NotAKey` alone gets `[CGP-E062]`. An incremental
  compilation marks each check with its item, so the tool finds the one that failed and gives the
  `[CGP-E062]`. The error therefore depends on the build, and cargo's `dev` profile is incremental
  by default. A table with `#[check_providers]` over such a type keeps the `E0277` too
  (`tests/ui/checks/check-tables/check_of_non_component_beside_others.rs`).
- **Providers that overlap in `#[check_providers]`:** for `GreetWith<T>` beside `GreetWith<u8>`,
  rustc's `E0119` stays, which names the generated check trait
  (`tests/ui/checks/check-tables/check_providers_that_overlap.rs`). A provider that a macro of the
  program names twice by one argument gets a `[CGP-E015]` that blames a repeated entry
  (`tests/ui/checks/check-tables/check_providers_by_one_argument.rs`).
- **A parameter that a check lists twice:** for `ShowerComponent: [u8, u8]`, the `help` of the
  `[CGP-E015]` asks to remove one of the two `ShowerComponent: u8` entries, which the table does
  not have. The headline and the carets are right. No fixture shows this.
- **Two check tables for contexts whose paths end alike,** as `a::Ctx` and `b::Ctx`, or `Gen<u8>`
  and `Gen<u16>`: a `[CGP-E016]` says that both tables check `Ctx`, and its `help` asks to merge
  them first. The two only share the name of their check trait, so naming one with
  `#[check_trait(...)]` is the fix. No fixture shows this.

## Wired providers

- **A wrong provider with no one fix:** a provider whose impls differ from its wiring at two
  arguments keeps the `[CGP-E002]` text rewrite, since no single argument is the one to change
  (`tests/ui/checks/check-trait-failure/providers/provider_for_other_context_and_input.rs`,
  `tests/ui/checks/check-trait-failure/providers/own_trait_over_component_marker.rs`).
- **A forwarding entry for a component with a type parameter:** a table that lacks the key keeps
  rustc's two errors and their `trivial_bounds` suggestion, which does not fix the program. The
  entry names no value for the parameter, so the tool has no check to start from
  (`tests/ui/checks/check-trait-failure/missing-wiring/generic_component_forwarding_missing_key.rs`).
- **A provider with an impl for another instance of its type:** `Say<u8>` is wired, and only
  `Say<u16>` implements the provider trait. The tool looks for an argument of the trait that the
  impl does not take, so it finds none, and the `[CGP-E002]` keeps the compiler's notes, which name
  both instances. A table that has its entries for another instance gets the `[CGP-E114]`
  (`tests/ui/checks/check-trait-failure/providers/provider_for_another_instance.rs`). A provider
  that also lacks its macro has the same gap beside its `[CGP-E039]`
  (`tests/ui/lowering/provider-impl-without-macro/provider_impl_without_macro_beside_near_failures.rs`).
- **A provider whose header takes an associated type of the impl's own parameter:** for a header
  such as `Shower<Self::Value>`, the check of another type keeps the `[CGP-E002]` with the
  compiler's notes. They name both types for a type of the context, and only the header's own form
  for `(T, T::Value)`. A type that no parameter decides, as `<App as HasValue>::Value`, gets the
  `[CGP-E127]`, and so does a header that differs in another place too
  (`tests/ui/checks/check-trait-failure/providers/provider_for_associated_type_of_parameter.rs`).
- **A provider that asks for its own component in its own table:** the compiler makes the same
  lookup when a provider's own impl does not match, so the tool takes the bound for such a wrong
  turn. It names no cause, and rustc's error stays, whose notes name the bound. A bound on any other
  key gets the `[CGP-E114]`
  (`tests/ui/checks/check-trait-failure/missing-wiring/provider_asks_for_its_own_component.rs`).
- **The advice to clone a field whose type the provider itself asks to be `Copy`:** the abstract
  type has no bound, the provider asks for `where Scalar: Copy` and reads a field as `Scalar`, and
  the context binds the type to `String`. The `[CGP-E131]` proposes `#[implicit(CloneField)]`,
  which leaves the provider's own bound unmet. No fixture shows it.
- **A matcher where a handler or an enum belongs:** a value matcher wired as a `Handler` names its
  expansion, `MatchWithHandlers<Product![ExtractFieldAndHandle<…>, …]>`, as the type that is not a
  provider, and one applied to a struct names bounds on the internal `HasFieldHandlers` traits.
  Neither says which construct the program wrote wrong
  (`tests/ui/checks/check-trait-failure/handlers/matcher_wired_to_handler.rs`,
  `tests/ui/checks/check-trait-failure/handlers/value_matcher_on_struct.rs`).
- **A need of a request type behind a second trait:** the provider asks for `Login: HasOwner`, whose
  blanket impl requires the getter `Login: HasUser`. The chain ends at `HasOwner`, and the headline
  has rustc's ``Login: HasField<Symbol!("user")>``, not a missing field `user`. A `#[cgp_fn]` on the
  request that reads a `u64` field as a `&str` is the same case. The headline says that
  `u64: AsRef<str>` is not satisfied, and nothing names the field.
  [The walk](../implementation/typed-resolution/walk.md#which-obligations-the-walk-follows) does not
  follow a blanket impl there
  (`tests/ui/checks/check-trait-failure/fields/request_field_behind_second_trait.rs`).
- **Plain bounds in another order than the program's:** an impl that has two or more bounds with
  an associated type, as `HasNext<Next = u8>`, can list its other bounds in another order. The
  provider with `#[uses(IsA, IsB, IsC, HasNext<Next = u8>, HasLast<Last = u8>)]` gives its missing
  bounds as `IsB`, `IsC`, `IsA`. The compiler swaps each constraint on an associated type with a
  clause at the front, where the implicit `Sized` bounds of the impl's type parameters stand
  first. The causes themselves are right. No fixture shows it.
- **Two fields of the wrong type in one provider:** the walk takes one associated type of another
  type from each impl, a field before any other. The first field is reported alone, and the other
  mistake shows in the next run
  (`tests/ui/checks/check-trait-failure/field-types/two_mistyped_fields.rs`).
- **A dyn provider that fails at its conversion:** an `AsDyn::<P>::new()` converted to a context's
  dyn type, where `P` needs a field that the context lacks, keeps rustc's `E0277` on
  `P: Notifier<App>`. The missing field appears only in a `help:` note on the provider, as a
  truncated `HasField` bound, where a `#[check_providers]` check gets the field as its root cause
  (`tests/ui/checks/check-trait-failure/use-site/as_dyn_conversion_unsatisfied_provider.rs`). The
  attribute's [known issues](../../cgp/reference/attributes/derive_dyn.md#known-issues) record the
  limit.
- **Path entries that no lookup reaches, where the context cannot join `DefaultNamespace`:** the
  component reads as unwired, and nothing says that its entry at the path is out of reach. The
  help to join the namespace is left out because the join would conflict. This holds beside a
  bare-key `for` loop over `DefaultImpls1<Component>`
  (`tests/ui/hidden/unsatisfied-dependency/log_paths_beside_default_impls_loop.rs`), beside the
  join of a namespace that does not inherit it
  (`tests/ui/hidden/unsatisfied-dependency/log_paths_in_namespace_without_default.rs`), and beside
  the key of a component that `DefaultNamespace` has an entry for
  (`tests/ui/checks/unregistered-namespace-path/path_entry_beside_registered_key.rs`).
- **Two missing components whose `help`s conflict:** the tool chooses each `help` for its own
  component, without comparing them. Suppose that one component needs `namespace DefaultNamespace;`,
  and that the error type is not bound either. The second `help` then proposes `type Error = ..;`,
  which conflicts with the join (`E0119`), because the namespace redirects the error type too. An
  `open` statement for a component that registers a path conflicts in the same way. Beside the join,
  the error type needs its path, as `type @cgp.core.error.error_type_provider::Error = ..;`. No
  fixture shows the conflict.
- **An entry for one type at two places of a generic context:** the tool counts an entry of
  `<T> Pair<T, T>` as one of `Pair<u8, u16>`, since it compares each argument alone. The `help` for
  the second can then name a near miss that its wiring does not have
  (`tests/ui/checks/unregistered-namespace-path/near_miss_in_a_table_of_one_argument.rs`).
- **An `#[implicit(in server)]` argument whose source has a concrete type:** the bound names no
  parameter, so rustc reports it at the definition. For a missing field, its first error names the
  field, and two `E0308`s follow. For an owned field that is not `Copy`, the `E0277` on
  `String: Copy` names neither the field nor a fix, and asks for `trivial_bounds`. An owned
  `#[implicit]` field in a direct impl on a context gives that `E0277` too, where a call gets a
  `[CGP-E001]` with both fixes. No fixture shows these.

## Calls

- **A method's own `where` bound:** for a generic method bounded by
  `where Self: CanLoad<T, Output = T>`, the bound-call anchor finds no cause, since it reads a
  path call's function and not a method's bound. A missing field gives a `[CGP-E002]` on the
  provider, and stands only in a `help` below it
  (`tests/ui/hidden/unsatisfied-dependency/method_own_bound_call.rs`). An `Output` of another type
  keeps rustc's `E0271`
  (`tests/ui/hidden/unsatisfied-dependency/method_own_bound_output_mismatch.rs`).
- **A call by path whose provider reads a field of the wrong type:** for
  `<App as CanShow<u8>>::show(&app, 1)`, rustc reports the mismatch on `App` in the path, and no
  anchor starts from it. rustc's `E0271` names the getter `CopyField` and the two types. A method
  call and a check of the same wiring get the `[CGP-E112]`
  (`tests/ui/hidden/unsatisfied-dependency/path_call_mistyped_field.rs`).
- **A missing field behind a bound on a concrete context:** for `where App: CanGreet` on a function
  or a struct, for the type `Holder<App>` of a `struct Holder<C: CanGreet>`, and for
  `<App as CanGreet>::greet(&app)`, the tool gives a `[CGP-E002]` on the provider. The field stands
  only in a label below it, as `HasField<Symbol!("name")>`. A method call, a call of a function with
  the bound, and a check of the same wiring name the field. No fixture shows it.
- **A missing field of a context whose type the tool cannot read:** for `greet_all(&server.app)`,
  the tool cannot type the access. The error is then a `[CGP-E002]` on the provider, or rustc's own
  on the bound. Either one has the field only in a label or a `help` below the headline
  (`tests/ui/hidden/unsatisfied-dependency/bound_on_field_of_other_struct.rs`,
  `tests/ui/hidden/unsatisfied-dependency/bound_call_inside_other_call.rs`).
- **A struct that holds the context in its type, blamed for its wiring:** `App` lacks a field, and
  `impl<T: CanGreet> Show for Held<T>` passes the bound on. For a variable `held` of the type
  `Held<App>`, `show(held)` gives a `[CGP-E001]` on missing wiring of `GreeterComponent` on
  `Held<App>`, with a `help` to wire it there. Both are false, since only `App` needs the trait.
  With `show(Held(app))`, the tool names the field. No fixture shows it.
- **The result of a failing provider's method that lacks a trait:** for
  `show(GreetName::greet(&app))`, rustc reports the call's failure and the result's unmet bound. The
  tool reads both as the first, so the second shows once the call is fixed
  (`tests/ui/hidden/unsatisfied-dependency/failing_call_result_unmet_bound.rs`).
- **A call with a number that has no suffix, of a provider for one type:** for `app.show(5)` and a
  provider written as `impl Shower<u32>`, the tool finds no cause, and rustc's `E0599` stays. Its
  first note names the `HasField` bound of the missing field. With `5u32`, or with a provider for
  any type, the call gets the `[CGP-E001]`. The walk holds a
  [placeholder](../implementation/typed-resolution/expression-typer.md#unknown-parameters) for the
  type of the number, which matches no impl for `u32`. No fixture shows it.
- **A call after a plain bound that fails alike:** `App: HasArea` fails in one function, for a
  `#[cgp_auto_dispatch]` trait that a struct lacks. In a later function, the call of a component
  whose provider needs `HasArea` keeps rustc's `E0599`, which names the bound in a note. With the
  two functions in the other order, the call gets its `[CGP-E001]`. The [cache of the
  walk](../implementation/cached-dependency-resolution.md#known-issues) has the reason. No fixture
  shows it.

## Builders and extensible data

- **A builder step's method call:** the call-site anchor types the partial record that a chain
  builds and walks the step on it. A `UseDyn` component called in a step names the trait object's
  bound over the partial record's generated type. Its help says that dyn providers are not supported
  on a partial context (`tests/ui/data/extensible-data/builder_step_use_dyn_on_partial.rs`). Chains
  that end in different partial records, and an initializer whose function needs wiring, keep
  rustc's `E0599` (`tests/ui/data/extensible-data/builder_chains_diverge.rs`,
  `tests/ui/data/extensible-data/initializer_step_without_error_type.rs`).
- **A step that the context cannot run:** where a field is not set, the `[CGP-E051]` advises each
  step of the program that sets it, also one that reads a field which this context lacks. The call
  of that step then names the missing field. No fixture shows it.
- **A builder step called by path on a builder in a field:** for
  `BuildSize::build_size(setup.builder)`, the tool cannot type the access, and rustc's two errors
  stay. Both name the unset field, in a bound on the generated type
  (`tests/ui/data/extensible-data/builder_step_of_builder_in_field.rs`).
- **An ordinary trait bound on a builder:** a builder step runs its function on the partial record,
  so a trait that only the struct implements does not serve it. The headline states the bound on the
  generated type, as `` `__PartialApp<IsPresent, IsNothing>: Local<Http>` ``. Nothing says that an
  impl for `App` alone does not cover its builder
  (`tests/ui/data/extensible-data/builder_step_bound_on_builder.rs`).
- **A merged field of another type:** a `build_from` whose source holds a field with another type
  than the target states both types, on the `Value` of `BuildField` for the generated type
  `__PartialPerson<IsNothing, IsNothing>`. It does not name the field
  (`tests/ui/data/extensible-data/build_from_mistyped_field.rs`).
- **A second cause beside a rejected derive:** a failure that has another cause than the rejected
  `#[derive(CgpData)]` stays whole, with a help that asks for the derive that failed
  (`tests/ui/data/extensible-data/rejected_derive_beside_other_cause.rs`).

## Dispatch

- **A first payload without a dispatched trait that has an associated type:** the macro takes the
  type through a hidden helper trait, which leads to the same payload. The output states the missing
  trait twice as a root cause, as the bound `Square: HasUnit`, `[CGP-E117]`, and as the payload,
  `[CGP-E130]`, so the headline states neither. The chain also names the helper,
  `__CgpDispatchType__HasUnit__Unit`
  (`tests/ui/hidden/unsatisfied-dependency/auto_dispatch_first_payload_missing_impl_associated_type.rs`).
- **A payload that is wired to `UseDispatch` like the enum that holds it:** where it gives an
  associated type another type, the message names `UseDispatch` and has no `help`. The provider of
  the inner enum's first variant gives the type, and nothing names it
  (`tests/ui/checks/enum-dispatch/dispatch_nested_enum_associated_type_mismatch.rs`).
- **A step of a dispatch marked as shown for another context:** a step such as ``[CGP-E105] the
  dispatch of `compute` to the variant `Ink` `` does not name its context. Where two contexts
  dispatch one enum and both fail at that variant, the second block has a `(*)` at the step, as if
  the first had drawn what lies below. The first drew the wiring of its own context. The cause of
  each block is right. No fixture shows it.
- **A dispatched trait with two underscores in its name:** for `area` of `Has__Area`, the step in
  the chain reads ``the dispatch of `Area__area` ``. No fixture shows it.
- **An empty enum dispatched for a trait with an associated type:** the tree ends at the hidden
  helper's bound on the empty variant list,
  `` `Sum![]: __CgpDispatchType__Summarizer__Summary<App, UseContext>` ``, without a `[CGP-E001]`
  headline. Nothing in the output says that the enum has no variant to take the type from
  (`tests/ui/checks/enum-dispatch/dispatch_empty_enum_associated_type.rs`).
- **A call on a borrowing enum:** under `#[cgp_auto_dispatch]` and under `UseDispatch`, it keeps
  rustc's `E0521` or `E0597`. The note names the `'static` lifetime that the macro's bound
  implies, and nothing says that dispatch by reference asks for it
  (`tests/ui/checks/enum-dispatch/auto_dispatch_borrowing_enum.rs`). [The
  class](../../cgp/errors/checks/enum-dispatch.md#an-enum-that-borrows) has what to write.
- **An impl beside a dispatch macro that `[CGP-E023]` does not cover:** an impl of a
  `#[cgp_auto_dispatch]` trait for a type parameter keeps rustc's `E0119`, which names neither the
  macro nor a fix (`tests/ui/wiring/dispatch-overlap/auto_dispatch_impl_for_type_parameter.rs`).
  So does a provider impl for `UseDispatch` beside `#[derive_dispatch]`'s
  (`tests/ui/wiring/dispatch-overlap/derive_dispatch_impl_beside_use_dispatch.rs`).

## Cycles and long lookups

- **Two namespaces that inherit from each other:** the definitions alone compile under the pinned
  nightly, so `cargo cgp check` prints nothing for them
  (`tests/ui/wiring/namespace-inheritance-cycle/namespace_inheritance_cycle.rs`). A context that
  joins one and is checked or called gets a `[CGP-E020]`. It names neither namespace, and its `help`
  asks for another provider, although the context names none
  (`tests/ui/wiring/namespace-inheritance-cycle/namespace_inheritance_cycle_joined.rs`). An entry in
  one of the namespaces gets a `[CGP-E011]`, which says that the parent already covers the component
  (`tests/ui/wiring/namespace-inheritance-cycle/namespace_inheritance_cycle_with_entry.rs`).
- **A cycle through a plain blanket trait across two contexts:** the walk reads a plain bound on
  another type as a leaf, so the cycle is not named. Merged with a missing field, it is reported as
  that bound, `Outer: Linked`, beside the field
  (`tests/ui/wiring/wiring-cycle/cross_context_cycle_reuse.rs`), and on its own the overflow keeps
  rustc's wording (`tests/ui/wiring/wiring-cycle/cross_context_cycle_reuse_distinct.rs`).
- **A cause of a later round:** where a lookup grows, a cause of a larger type is left out when an
  earlier type lacks the same trait. It can still be another mistake, such as a bound on a second
  type that only the larger one leads to. Where the lookup grows in two branches, a cause that only
  the third round or a later one of the second branch has is left out too. Both show once the growth
  is fixed, and a note says that the lookup grows. No fixture shows it.
- **A growing provider below another provider of the same trait:** `ShowPair` provides
  `CanShow<Pair>` by requiring `CanShow<u8>`, and the entry for `u8` is a `Repeat<()>` that
  requires `Repeat<Repeat<()>>`. The `[CGP-E021]` says that the lookup grows by `CanShow<u8>`, and
  its `help` asks to replace `ShowPair`, which is right. A check of `CanShow<u8>` alone names
  `Repeat<()>`, and so does one of another trait whose provider requires it. No fixture shows it.
- **A lookup that grows inside a trait object:** a provider of `CanShow<dyn Fn(T)>` that requires
  `CanShow<dyn Fn(Vec<T>)>` keeps rustc's `E0275`, whose advice to raise the recursion limit does
  not help. The tool compares a trait object as a whole, so it does not [see the
  growth](../implementation/typed-resolution/endless-lookups.md#the-signs-of-growth). The same
  lookup over `fn(T)` gets the `[CGP-E021]`. No fixture shows it.
- **An overflow at a use whose requirement the tool does not read:** a cycle and a growing lookup
  [are
  explained](../implementation/typed-resolution/endless-lookups.md#the-requirement-behind-an-overflow)
  where rustc's message names a consumer trait without parameters on a type with a table, at a
  method call, and at a check. At any other use, rustc's `E0275` stays. No fixture shows these:
  - **a bound on a whole type:** for `struct Server<C: CanGreet>(C)`, the type `Server<App>` in a
    field, a signature, or a `let`, as ``whether `Server<App>` is well-formed``. The value
    `Server(App)` gives this error beside the explained one.
  - **a conversion or a hidden type:** a cast to `dyn CanGreet`, as
    `Box<App>: CoerceUnsized<Box<dyn CanGreet>>`, and a function that returns `impl CanGreet`
  - **a trait with parameters away from a method call,** as `App: CanShow<u8>` for `run(&App)`
  - **an instance of a generic table away from a method call,** as `Shop<u8>` with a table for every
    `Shop<T>`, and `Shop<T>` itself in a generic function
  - **a type with the lifetime `'static`,** as `where View<'static>: CanGreet`
  - **a bound on a plain trait** whose blanket impl leads to the context, as `&App: Show`
  - **the future of an `async` method,** which the message names without its trait, as
    ``whether `impl Future<Output = ()>` is well-formed``. An awaited call beside a misspelled name
    shows four such errors, on the future and on the types around it.
- **An endless lookup below something that is no consumer trait:** the call of a `#[cgp_fn]` or of a
  `#[cgp_module]` function that requires a looping component, and an entry of `#[check_providers]`,
  keep rustc's `E0275`. So does an associated type of a looping trait, as
  `<App as HasErrorType>::Error == _`, which at a call stands beside the explained error. The tool
  finds the reason, and has [a
  headline](../implementation/typed-resolution/endless-lookups.md#the-message-of-an-endless-lookup)
  for a consumer trait alone. No fixture shows it.
- **An abstract type of the context as its last field:** a struct that ends in
  `<App as HasDatabaseType>::Database` gives several `E0275`s, and none says that the size of `App`
  and the type of the field depend on each other. [The guide on abstract types in
  fields](../../cgp/guides/abstract-types-in-fields.md) has the rule and the ways around. No fixture
  shows it.

## Wiring conflicts

- **A conflict with a namespace that another crate joins or inherits:** a local key wired on an
  upstream context that joins a namespace, or registered into an upstream namespace and the parent
  it inherits, overlaps a blanket impl in the other crate. rustc names that impl only in a note, so
  the decision on the conflict finds no local entry to compare with, and each `E0119` keeps rustc's
  text (`tests/ui/wiring/conflicting-wiring/upstream_namespace_join_overlap.rs`,
  `tests/ui/wiring/namespace-override-conflict/upstream_namespace_inheritance_overlap.rs`).
- **Two mistakes of one kind that one macro call writes:** the call wires two paths of one context
  twice each, or registers two foreign keys. Both errors stand at one place, and rustc's messages do
  not tell the two apart. The tool words both as the first and drops the second as a repeat, so it
  shows only once the first is fixed
  (`tests/ui/wiring/conflicting-wiring/conflicts_by_one_macro_call.rs`,
  `tests/ui/wiring/orphan-rule/orphan_registrations_by_one_macro_call.rs`).
- **`delegate_components!` on a foreign type:** rustc's `E0117` says that the type is not local,
  and its `E0210` beside it names `__Context__`
  (`tests/ui/wiring/orphan-rule/orphan_registration_beside_foreign_table.rs`).
- **A `[CGP-E012]` for a loop:** the message says that the table "joins" the source of a bare-key
  loop, which joins nothing, and it leaves out the arguments of both sources. Two loops over
  `DefaultImpls1<ShowerComponent>` and `DefaultImpls1<LeaverComponent>` read "joins both
  `DefaultImpls1` and `DefaultImpls1`". No fixture shows the second case.
- **Two tables that overlap:** the message names the later table alone. An entry for one key in
  `Gen<u8>` and in `<T> Gen<T>` reads `` `Gen<T>` wires component `LeaverComponent` twice ``,
  although each table wires it once. No fixture shows this.
- **A `[CGP-E022]` whose `help` cannot work:** it asks to key the entry on a component of this
  crate, which does nothing for a path, since a path is foreign also when it holds such a
  component. For a type in `DefaultImpls1<ShowerComponent>`, it asks to register from the crate
  that defines `DefaultImpls1`, which is CGP's own, and the header leaves the component out
  (`tests/ui/wiring/orphan-rule/default_impl_foreign_type_key.rs`). [The orphan
  rule](../../cgp/errors/wiring/orphan-rule.md) has what works for each key.
- **An orphan that is no registration, beside one:** `#[cgp_impl(UseDefault)]` for a provider
  trait of another crate gets an `E0210` of its own. When the crate also has one orphan
  registration, the tool words both errors as that registration. No fixture shows this.
- **A blanket entry with a second parameter:** for `<T, U> T: Wrap<U>`, rustc's `E0207`s stay, whose
  suggestions do not compile. A key that is a bare parameter has no form that `[CGP-E019]` can name
  (`tests/ui/wiring/unconstrained-generic/entry_generic_blanket_key.rs`).
- **A key that names its parameter in a projection alone,** as `Vec<<T as HasUnit>::Unit>`:
  rustc's `E0207` stays, whose suggestions to remove `T` or to add it to `App` do not fit. The
  compiler does not let a projection bind a parameter, and the tool counts the key as using it. So
  do a loop with such a key, and a bound such as `P: Iterator<Item = <T as HasUnit>::Unit>`. No
  fixture shows these.
- **A parameter of the whole table:** for `<T> App { GreeterComponent: GreetWith<T>, … }`, where
  `App` takes no parameter, the `[CGP-E019]` says that the entry binds `T`, and asks to remove it
  from the entry's parameters. The table binds it, and every other entry has the fault too. No
  fixture shows this.
- **An entry that a namespace bounds:**
  `<T: DefaultNamespace<App>> GreeterComponent: GreetWith<T>` gets the `[CGP-E017]` of a `for`
  loop, which the program does not have. The caret is on the right parameter. No fixture shows
  this.
- **A qualified key in a structural code:** `[CGP-E019]` and its neighbours print a key's type by
  its own name, so `std::io::Error` reads `Error`, and only the caret tells it from a local `Error`
  (`tests/ui/wiring/unconstrained-generic/entry_generic_qualified_key.rs`).
- **A `for` loop over a trait written by hand in the form of a namespace:** the tool knows such a
  trait by an entry for a component or a path, so it takes one with entries for types alone for an
  ordinary trait. A loop whose key skips its variable then gets the `[CGP-E019]` of an entry, whose
  help says to remove the loop's variables. The fix is to write the variable in the key
  (`tests/ui/wiring/unconstrained-generic/for_loop_hand_written_table.rs`).

## Names in the wiring

- **A key that the tool cannot settle:** two components share the name, or two consumer traits could
  be meant by it, and the tool does not guess
  (`tests/ui/wiring/unresolved-wiring-name/ambiguous_component_names.rs`), no rule explains it
  (`tests/ui/wiring/unresolved-wiring-name/key_names_nothing.rs`), or it has the name of a component
  that a dependency hides together with its traits
  (`tests/ui/wiring/unresolved-wiring-name/component_key_hidden_with_its_traits.rs`). Each keeps
  rustc's `E0425`, whose suggestion of a similarly named item or a type parameter does not fit a
  wiring entry.
- **A name in a place that the tool does not read:** a type nested in a value's generic arguments,
  as `UseDelegate<Missing>`
  (`tests/ui/wiring/unresolved-wiring-name/value_nested_type_not_declared.rs`), a type in a tuple
  of an `@`-path (`tests/ui/wiring/unresolved-wiring-name/path_segment_shapes.rs`), an entry or a
  `type` statement of `cgp_namespace!`
  (`tests/ui/wiring/unresolved-wiring-name/namespace_names_not_declared.rs`), the key of a
  statement with arguments, as `type Value<NameTag> = String;`, and an undeclared provider with
  arguments, under a header that names its context, or under `#[cgp_provider]`
  (`tests/ui/wiring/unresolved-wiring-name/provider_not_declared_other_shapes.rs`) keep rustc's
  `E0425`. So does an entry of `check_components!`. Its suggestion is right for a misspelled key
  there. For a key that a dependency keeps private, rustc says only that the name is not found,
  and can suggest another component of a similar name. No fixture shows this.
- **A misspelled context of a check:** rustc marks the key and not the context, because the macro
  gives the context the place of the key. The edit that rustc suggests would replace the key with
  the similar type.
  `check_components! { Ap { GreeterComponent } }` gives this error alone, which no fixture shows.
  Under `delegate_and_check_components!`, it follows the error on the context itself
  (`tests/ui/wiring/unresolved-wiring-name/misspelled_context_checked.rs`). A table with
  `#[check_providers]` has the error on the context.
- **A misspelled provider under a path:** for `@app.GreeterComponent: GreetHelo` and
  `@ShowerComponent.u8: ShowAnny`, the `[CGP-E043]` has no `help`, since the tool looks for a
  similar provider only under a component's own key. rustc's suggestion of the similar struct,
  which is right, is dropped with the rest of its text. No fixture shows it.
- **A component that two modules lack in a path:** each module needs its own import, and only the
  first is reported, since a type of one name in the paths is reported once. The second shows once
  the first is fixed. A key is reported in each module, and so is the short name in a `type`
  statement. No fixture shows it.
- **One misspelled component in a key and in a path:** in
  `open GreeterComponet; @GreeterComponet.u8: Hello`, the first name gets a `[CGP-E042]`, and the
  second a `[CGP-E044]` on an undeclared type. No fixture shows it.
- **An edit of a misspelled key that does not help:** the edit from `GreeterComponet` to
  `GreeterComponent` on `Shop<T>` is offered beside an entry of `Shop<u32>` that wires
  `GreeterComponent` already, and then gives a `[CGP-E010]`
  (`tests/ui/wiring/unresolved-wiring-name/name_on_generic_context_beside_entry.rs`). It is also
  offered where a struct of the module hides the component behind a glob, or where only the body
  of a function declares it. No fixture shows these two.
- **A wrong key that a macro of the program joins from two places,** as `type wrong::$key = T;`:
  the caret covers a part of the key alone, so the tool does not find the statement, and rustc's
  text on the marker trait stays. No fixture shows it.
- **A key guessed from a consumer trait, beside the right key:** in
  `GreeterComponent: GreetHello, CanGreetComponent: GreetHello`, the `help` on the second key says
  to name `GreeterComponent` instead, which wires the component twice and gives a `[CGP-E010]`. The
  second entry has to go. No fixture shows it.
- **A component that only an indirect dependency exports:** a segment of an `@`-path that names it
  gets a `[CGP-E044]`, which says that the type is not declared. A key and a header keep rustc's
  `E0425`. Nothing says which crate has the component. No fixture shows it.
- **A trait in the place of a type:** a trait that is not a consumer trait as a key, or any trait in
  another place, keeps rustc's `E0782`, which suggests `dyn`
  (`tests/ui/wiring/unresolved-wiring-name/trait_in_wiring.rs`).
- **A call of a component without an entry, beside a key that does not resolve:** the key can stand
  for any key, so the compiler does not settle a lookup in that table. rustc's `E0599` stays, which
  names the provider of the unresolved entry and a type error
  (`tests/ui/wiring/unresolved-wiring-name/unwired_component_beside_unresolved_key.rs`).
- **An overflow beside a name that does not resolve:** the tool drops the `E0275` that follows from
  the name, and it stays in two cases. One is [a use whose requirement the tool does not
  read](#cycles-and-long-lookups), such as the type `Server<App>`, or an abstract type with an
  unresolved key in a field or a signature. The call of a provider's function, as
  `GreetHello::greet(&app)`, and the definition of a provider with a bound on another context are
  such uses as well. The other case is a second mistake: a provider below that of the use lacks
  something, such as a field. The overflow then does not name that mistake. At a check, the error on
  the name stands alone. No fixture shows these.

## Types in a message

These come from the passes that [work on names in a message's
text](../implementation/post-processing.md), where nothing says which type a name stands for. No
fixture shows them:

- **Two abstract types whose keys have one name,** as `m::HasFooType` and `n::HasBarType` that both
  declare `Scalar`: a message shows a key through the private module that `#[cgp_type]` writes,
  which a program cannot name. An example is
  `` missing wiring for `__has_bar_type::ScalarTypeProviderComponent` and `OtherComponent` on `App` ``.
  The path of a redirect shows it too, and so does the `[CGP-E006]` on a type bound to its own key.
  The key should read `n::ScalarTypeProviderComponent`, as other components of one name do. The
  names of the types, their traits, and the `help` are right.
- **Two types with one name of CGP's encoding:** the program's `a::Field` and `b::Field` both
  print as `Field`, so a `[CGP-E004]` reads "field `item` on `App` has type `Field`, but `Field`
  is required". Two types of any other name keep `a::` and `b::`. The names are the ones that
  [always lose their qualifier](../implementation/path-strips.md#ambiguous-names), of which
  `Field` and `Index` are likely in a program.
- **A path with a raw or a non-ASCII name:** where a strip shortens it, half a name is left, as
  `móField` for `módulo::Field` and `r#Field` for `r#async::Field`. It shows for the same names,
  and for a path rooted at `cgp`.
- **A program's own list types:** its `Either<String, Void>`, with a `Void` of its own, reads
  `Sum![String]`, in rustc's messages and in the tool's.
- **A missing field on a type that lacks the derive:** `need(&App)` asks for a field `zed`, `App`
  has no `#[derive(HasField)]`, and another struct of the program has it. rustc then lists that
  struct's impls, and the tool reads them as the context's. It says "missing field `zed` on
  `App`", and adding the field does not help. The walk explains most such failures first.

## Faults on local mistakes

The mistakes behind these entries are local, and the tool's report is worse than rustc's. The
simplest repair is often to leave the error to rustc.

### Missing declarations

- **A `[CGP-E031]` for the type of a value:** the tool takes such a parameter for an inner provider
  when a `#[cgp_fn]` calls through its own parameter, or when the provider's own type names the
  component's parameter, as `ShowAs<Value>`. The help then imports a provider, where an ordinary
  bound is the fix
  (`tests/ui/lowering/undeclared-dependency/missing_use_provider_value_parameter_in_fn.rs`,
  `tests/ui/lowering/undeclared-dependency/missing_use_provider_value_parameter_of_provider.rs`).
- **A `[CGP-E031]` that names the wrong thing:** in an impl whose header names the consumer trait,
  `Self::make()` gets a report on "the inner provider `__Context__`", with an import of it, beside
  the `[CGP-E032]`. Where a macro writes calls on two inner providers at one place, each error
  names the last one, so the other is lost until the next run. When the provider's own component
  has a function of the called name, the `help` imports its trait, also where the arguments fit
  another component's function alone. It also names a provider trait that the module does not
  import, which leads to an `E0405`. No fixture shows these.
- **A `[CGP-E030]` for one of several traits:** two components declare the function, and the
  module has neither trait in scope. The tool names the first consumer trait as the one that is
  missing, although the program can mean the other. rustc lists both
  (`tests/ui/lowering/undeclared-dependency/undeclared_items_chosen_by_scope.rs`). With both
  traits in scope, the `help` declares the first one too, which no fixture shows.
- **A name that means another item in the module:** a `[CGP-E030]`, `[CGP-E035]`, or `[CGP-E036]`
  writes a trait or a type by its plain name where the module has none for it, although that name
  can stand for another item there. A provider with `#[uses(HasName)]` is then told to declare
  `HasName`, where the component requires `other::HasName`. The import that a `[CGP-E035]` advises
  leads to an `E0576` in this case. Two calls that need `CanTake<first::Mark>` and
  `CanTake<second::Mark>` on one line share one report. No fixture shows these.
- **A `[CGP-E036]` with too little or wrong advice:** for `#[extend(HasErrorType<Error = String>)]`
  it leaves out the `String`, so the import that it names leads to an `E0271`
  (`tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_with_equality.rs`). A provider
  written with `#[cgp_new_provider]` over `__Context__` gets a help that this attribute does not
  take (`tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_plain_provider.rs`). For
  two traits of one name, or two types of one name in the arguments of a trait, it lists the name
  twice without the modules that rustc names
  (`tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_of_two_same_names.rs`).
- **A misspelled import that is not there:** for an `E0576` on a path that a macro of the program
  writes, each `#[use_type(…)]` before it in the file counts, also one of another definition or in
  a comment. The `help` then asks to rename the type in that import, and rustc's own edit, which
  is right, is gone. No fixture shows this.

### Component halves and provider impls

- **A provider trait called unimplemented, though its impl is there:** the `[CGP-E039]` covers only
  an impl whose trait reference the program wrote, for a struct, an enum, or a union by its own
  name. The other impls without `#[cgp_provider]` get the `[CGP-E002]` text rewrite, which says
  that the provider trait is not implemented, where only the marker is missing. It calls the impl's
  parameter a context, over rustc's list of `IsProviderFor` implementors. This happens to an impl
  that a `macro_rules!` macro writes
  (`tests/ui/lowering/provider-impl-without-macro/provider_impl_from_macro_rules.rs`), one whose
  `IsProviderFor` impl covers fewer contexts
  (`tests/ui/lowering/provider-impl-without-macro/provider_impl_with_partial_marker.rs`), and a
  provider that is a tuple, a primitive, or an alias
  (`tests/ui/lowering/provider-impl-without-macro/provider_impl_without_macro_self_types.rs`). A
  check of a provider wired without its default argument, as `ShowAs` for `ShowAs<u8>`, gets it too
  (`tests/ui/lowering/provider-impl-without-macro/provider_impl_without_macro_default_argument.rs`).
  So does an impl of an ordinary trait that has `IsProviderFor` as its supertrait.
- **A `[CGP-E037]` for a component with a type parameter:** `#[uses(AreaCalculator)]` for
  `CanCalculateArea<Shape>` has no argument for `Shape`, so the help names the consumer trait bare,
  `#[uses(CanCalculateArea)]`, which does not compile either
  (`tests/ui/lowering/wrong-component-half/uses_provider_trait_generic_bare.rs`).
- **A `help` for a wrong component half that does not fit:** the `[CGP-E032]`, `[CGP-E034]`, and
  `[CGP-E037]` copy the arguments as the program has them. So `impl CanGreet<u8>` gets
  `impl Greeter<u8>` for a component without parameters, and a header that leaves a lifetime out
  gets `impl Reader<>`. A `#[uses(Reader)]` without the lifetime gets `#[uses(CanRead<Reader>)]`.
  A `[CGP-E033]` asks to put `#[cgp_component]` on a trait that cannot take it, such as `Display`,
  or the one that a `#[cgp_fn]` generates. A `[CGP-E037]` speaks of `#[uses]` for each bound on
  the context. For `#[extend(Greeter)]`, its `help` turns a supertrait into a hidden requirement,
  and on a component it leads to an error, since a component does not take `#[uses]`. No fixture
  shows these.
- **A `[CGP-E038]` for a misspelled provider:** for `pub struct GreetHello;` and
  `#[cgp_impl(GreetHelo)]`, the report says to declare `GreetHelo` with `new`, and drops rustc's
  edit to `GreetHello`. The advice makes a second provider, and leaves the wired one without its
  impl. Two impls of one undeclared provider each get the advice, and following both gives an
  `E0428`. No fixture shows either.

### Keys of a provider header

- **A `[CGP-E041]` with a path that fails, for a component of a dependency:** the tool takes the
  shortest public path without asking whether a program can write it. The path can end in `_`,
  after a `pub use … as _`. It can lack the `r#` of a module, or start with the library's own name
  where the manifest renames the library. For a header through a module, the `help` names the trait
  in the module of the key's shortest path, which can lack the trait. No fixture shows this.
- **A `[CGP-E070]` for a header that a macro writes:** where the key takes a type that the macro
  gets as an argument, the help writes the type of one call, as `DrawerComponent<Square>`. In the
  macro's body, that attribute fits no other call
  (`tests/ui/wiring/unresolved-wiring-name/provider_headers_by_macro_calls.rs`). Where the macro
  also takes the provider as an argument, a `#[use_provider(...)]` below the `#[cgp_impl]` is
  taken for the provider's attribute. No fixture shows that one.
- **A `[CGP-E070]` for an attribute under a `cfg_attr`:** a `cgp_impl` there comes back with its
  `cfg_attr`, which lacks its last parenthesis. For a `cgp_new_provider`, the `help` writes
  `#[cgp_provider(…)]`, which declares no struct, so following it gives an `E0425`. No fixture
  shows these.

### Getters, module types, and rewritten bodies

- **A `[CGP-E071]` over two abstract types of one name:** a getter that returns the `Name` of two
  traits is told to declare `Self::Name: Copy` twice, which gives an `E0221`. No fixture shows it.
- **A `[CGP-E074]` with the context of another value:** a definition takes a `Slot<Peer>`, and its
  body builds a `Slot::Empty` for its own context. The tool takes the one context that the
  signature gives, and writes `Slot::<Peer>`, which leads to an `E0308`. The fix is
  `Slot::<Self>`. No fixture shows this.
- **A `[CGP-E080]` to a `[CGP-E082]` that does not fit the body:** a raise bound on another type
  than the context counts as the context's, so the help leaves out the type that the call needs
  (`tests/ui/uncataloged/handle-error-bodies/question_mark_on_several_sources.rs`). Calls of the
  raise and wrap traits by hand are worded as magic methods
  (`tests/ui/uncataloged/handle-error-bodies/raise_and_wrap_called_by_hand.rs`). For a concrete
  context, a `[CGP-E082]` speaks of an abstract `Error` that is a concrete type
  (`tests/ui/uncataloged/handle-error-bodies/handle_error_for_concrete_context.rs`). Two more
  cases have no fixture. A declared `&'static str` counts for a `&str`, so the advised
  `.raise_error()?` gives an `E0521`. A mismatch in an argument of `wrap_error`, called by its
  path, is lost beside the `[CGP-E082]`.
- **A `[CGP-E083]` on an abstract type:** the `help` leaves out the arguments of its trait, as
  `HasItemType<Item: LogValue>` for `HasItemType<u8>`, and names the trait by its declaration
  where the module imports it under another name. Neither compiles. No fixture shows these.
- **A name that a macro made in a headline:** a `[CGP-E083]` can name the type
  `Held<<__Context__ as HasUserType>::User>`, and a `[CGP-E072]` the output `__Chain0Step0__` of a
  step that the chain leaves unnamed
  (`tests/ui/lowering/undeclared-dependency/cgp_builder_unnamed_outputs.rs`).
- **A `help` that leaves out the `r#` of a name:** it writes `?type` for a log field `r#type`,
  `fn type(&self)` for a getter, and `type::State::<App>` for a type of the module `r#type`. None
  of them parses. No fixture shows these.

### Errors that are lost or repeated

- **A type error of the program's own beside a misused `#[cgp_impl]`:** an `E0308` that names
  `__Context__`, as for `let width: u8 = self;`, is dropped with a `[CGP-E032]` or a `[CGP-E034]` in
  that impl, since nothing tells it from one that the mistake causes. It shows once the trait is
  corrected. No fixture shows this.
- **A second mistake behind a wrong header:** a check of a provider with a `[CGP-E032]` is dropped
  when the header, once it is right, seems to take the checked type. An array or an associated
  type in the header counts for every type, as `impl CanShow<[u8; 2]>` for a check of `[u16; 2]`.
  A bound on a type inside an argument is not read, as in `impl<T: Copy> CanShow<Vec<T>>` for a
  type that is not `Copy`. The mistake shows once the header is corrected. No fixture shows these.
- **A `?` lost around a failed call:** in `count(app.greet())?`, where `count` returns `usize`, the
  `?` is wrong by itself. When `app.greet()` fails for a CGP reason, the tool takes the error on the
  `?` for its consequence and drops it, so it shows only in the next run. No fixture shows this.
- **A failure that repeats a rejected derive:** a bound on a data trait itself, as `T: HasFields`,
  keeps its `E0277` beside the derive's error. So does a check of an enum whose
  `#[derive(CgpRecord)]` says "expected `struct`", since only the error on a variant is known as a
  derive's. No fixture shows these.
- **A failure lost beside a rejected derive:** the tool drops the failure of a call on an enum
  that never had the derive, when one macro writes it and a rejected one, or when the two share a
  name in two blocks of one function or in two `const _` items. The same happens to an enum that
  derives `ExtractField` alone, and so lacks `HasFields` too. It shows once the derive's error is
  fixed (`tests/ui/data/extensible-data/auto_dispatch_rejected_derive_by_macro.rs`).
- **A repeat of rustc's that depends on another error:** rustc reports a name that does not resolve
  twice when it is nested in a wiring value, as `UseDelegate<Missing>`. The tool [merges the
  two](../implementation/emitter/merging.md#errors-that-rustc-repeats) only when the program also
  has an error after name resolution that no stage takes. Without one, both show
  (`tests/ui/wiring/unresolved-wiring-name/value_nested_type_not_declared.rs`).
- **Two definitions that one macro writes:** they share a place in the source, so the report on one
  speaks of the other. A `[CGP-E036]` for two providers names the first alone
  (`tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_by_two_macro_calls.rs`). A
  `[CGP-E071]` names the getters of all traits, and drops the type of a second getter of the same
  name (`tests/ui/uncataloged/implicit-arguments/getter_traits_by_one_macro.rs`). A `[CGP-E072]` can
  name a step of the other composite's chain
  (`tests/ui/lowering/undeclared-dependency/cgp_builder_steps_by_one_macro.rs`). Each `[CGP-E080]`
  to `[CGP-E082]` names the first function's source
  (`tests/ui/uncataloged/handle-error-bodies/handle_error_bodies_by_one_macro.rs`).

## Left to rustc

These mistakes are inside one definition, so the tool leaves the error, or the part of it that a
present message does not cover, as rustc wrote it. They are no open work, and their fixtures have
the quality `local`:

- **A dependency that a body does not declare,** in a form that `[CGP-E030]` or `[CGP-E031]` does
  not read, such as a call by the trait's own path, a constant, a method of an ordinary trait, a
  call through the guard of a `RefCell`, on another parameter than the context, or in a nested
  function.
- **An abstract type that is not imported,** where no requirement names its trait, where two traits
  declare the name, in a type of a `#[cgp_module]`, or in a name that a macro's argument gives.
- **A requirement that a provider does not declare,** when it comes from the component of its
  inner provider, in a header that names its own context, for `Send`, `Iterator`, or `Display`, on
  another type than the context, for a lifetime, or in a form that no attribute can hold, and any
  other bound on the generated `__Context__` beside it.
- **The wrong half of a component,** in a header or a bound that names its context, that a macro
  of the program writes, or that has further arguments; in a header that leaves out the argument
  of its component; for a provider that is an alias or a primitive; and for the inner provider of
  a `#[cgp_fn]`.
- **A call of a provider whose impl has a report,** which goes with the fix of the impl: an
  `E0599` beside a `[CGP-E039]`
  (`tests/ui/lowering/provider-impl-without-macro/provider_impl_without_macro_called.rs`), and an
  `E0308` beside a `[CGP-E032]`, where a body calls the provider by its path.
- **A call on a type parameter without a bound,** where several traits could give the method, or
  where the bound needs an argument that the call does not fix.
- **A step that a `#[cgp_builder]` body calls outside its chain,** and a method that belongs to a
  chain's output and is called on `self`.
- **A mistake in a `#[handle_error]` or `#[handle_log]` body** on a value whose type the tool does
  not read, such as an awaited call, a field of a struct, a source that is a type parameter, or
  the untyped parameter of a closure, and a signature that names a concrete error where the body
  raises the abstract one.
- **A use of a module type that is not open,** other than an `E0308` between two values: a field
  that is read, a variant, a method, a pattern, an alias of the module, and a value where an
  import fixes the abstract type.
- **A wrong tag or type in one call or field,** such as `Symbol!("0")` for a tuple field, a
  misspelled or a computed tag, one implicit field read as two types, or a `UseDyn` field of the
  provider trait.
- **An import or a signature that a macro cannot lower,** such as an open import that omits a
  default or leaves a module type closed, a turbofish type that the body declares, and an optional
  reference to an unsized type.
- **A header or a registration** that lacks a lifetime of the provider trait, a `#[default_impl]`
  of a provider with a type parameter that the key does not fix, and an orphan registration by a
  type or a component's key beside another one in the crate.

## What good presentation looks like

The bar is the one that the check-trait-failure family meets: lead with the cause as one plain
sentence, name the decoded construct, give a short dependency path, and never let a misleading
`rustc` heuristic outrank the real cause. For the shapes above, that means naming the construct
that the program wrote in place of the machinery it expands to, and keeping only suggestions that
compile. [Check-trait
failure](../../cgp/errors/checks/check-trait-failure.md#how-cargo-cgp-presents-it) shows the form.
