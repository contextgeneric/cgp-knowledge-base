# CGP error catalog

This directory explains the compiler errors of CGP code that a macro accepted, by the kind of
mistake. Each document covers one class: the mistake, the message that rustc prints, whether that
message holds the root cause and where, how `cargo-cgp` presents it, and the fix. When you have an
error, start from [the table by code](#the-classes-by-code).

The catalog has these readers, which decide what a class holds:

- **An agent that debugs CGP code** has to recognize the class from the message. The
  [debugging guide](../guides/debugging.md) has the method, from the first line to the fix.
- **An author of a tool** such as [`cargo-cgp`](../../cargo-cgp/README.md) has to know which classes
  hide the cause, and where it is otherwise.
- **A sub-agent that reads a long error** returns the class, whether the cause is present, and its
  position, as the [error-extraction
  sub-skill](https://github.com/contextgeneric/cgp-skills/blob/main/cgp/references/error-extraction.md)
  asks.

[The writing guide](writing-guide.md) has the rules for these documents.

## Scope

A class here explains an error to its readers, and is no request that `cargo-cgp` word it.
[What the tool is for](../../cargo-cgp/README.md#what-the-tool-is-for) says which errors it
explains.

This catalog covers only **compilation failures that occur after CGP codegen**: input a macro
*accepts* and lowers to Rust that then fails to type-, trait-, or borrow-check. The catalog is the
canonical documentation for the failures that the UI fixtures of
[`cargo-cgp`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/README.md) pin: each
documented class is backed by a `cargo-cgp` fixture, and the fixtures cross-link back to the class
they exercise. Because a `cargo-cgp` fixture snapshots the raw compiler output *and* the tool's
reshaped output side by side, each class here can describe both: the raw diagnostic as a fallback,
and how `cargo-cgp` presents it. [What needs a class](writing-guide.md#what-needs-a-class) says
which failure gets a new one.

Errors a macro raises by **rejecting its input** do not belong here. When a macro refuses malformed
or unsupported input and returns a spanned `syn::Error` during expansion, that diagnostic is a
property of the macro's parser, and it stays in the macro's
[implementation document](../implementation/README.md), described there and pinned by an
`assert_macro_rejects` case in `cgp-macro-tests`. A limitation of a macro is documented with the
macro as well, also when the *compiler* produces the error while checking the macro's output.

One nuance follows the
[acceptable / problematic split](writing-guide.md#handling-the-acceptable--problematic--rejection-split):
whether a failure is a CGP *defect*. An **acceptable** failure is one CGP leaves to the compiler,
because the check needs a view of the whole program or because [a macro checks only what its
desugaring needs](../implementation/writing-guide.md#documenting-failure-modes). Its documentation
lives here in full where it has a class, and otherwise with the macro. A **problematic** failure is
a CGP *defect*: the desugaring goes wrong on input that the macro has to handle; the observable
error a user hits is cataloged here like any other class, but the explanation of *why it is a defect
and what the fix would be* stays under the owning macro's `## Known issues`, cross-linked both ways.
(This is orthogonal to the *output quality* (`acceptable`, `usability`, `hidden`, or `local`) that
the backing fixture's header records in `cargo-cgp`; the fixture's directory mirrors its class
here.)

## Which compiler the raw diagnostic describes

**Each class's *raw diagnostic* section describes plain `cargo check` on stable `rustc`, because a
CGP project compiles with that: `cgp` pins a stable toolchain.** A
fixture's `.rust.stderr` is also plain `cargo check` output, but it is blessed under the nightly
that `cargo-cgp` pins, since the UI suite runs in that repository, and the two compilers do not
print the same thing. The nightly omits intermediate provider-trait blocks that stable prints, so a
cascade prints fewer blocks, and it adds notes that name a buried leaf stable leaves out. It can
also lead with a different bound: for an unregistered namespace path, stable's primary error is the
`PathCons<…>: DefaultNamespace<App>` lookup, while the nightly's is the
`RedirectLookup<…>: IsProviderFor<_, App>` above it.

So a class document states a raw shape as stable prints it, and a claim about a `.rust.stderr`
describes it only as the nightly prints it. When the two differ in a way a reader could trip on, the
class says so. To check a raw-diagnostic claim, compile the fixture on stable; to check a claim
about a snapshot, read the snapshot.

## Hidden and surfaced causes

The single most important distinction in this catalog is whether the compiler **surfaces** or
**hides** the root cause of an unsatisfied dependency, because the two produce completely different
diagnostics from the very same mistake. CGP wiring is resolved lazily, so a provider whose impl-side
dependency the context cannot meet is wired without complaint and only fails when the wiring is
exercised. *How* it is exercised decides what the user sees.

When the failure is forced through a **check trait** (`check_components!` asserting
`CanUseComponent`, which walks through [`IsProviderFor`](../reference/traits/is_provider_for.md))
the compiler evaluates the provider's `where` clause and reports the real unmet bound, naming the
missing `HasField`, abstract type, or transitive dependency. The root cause is **surfaced**: the
concrete missing bound is named in the diagnostic (for a single-component check, in the compiler's
`help:` note), and a `required for …` note chain traces the dependency path from it back to the
check. These errors are cataloged under [checks/](checks/).

A consumer-trait bound on a called function is such a direct obligation too, so its `E0277` also names
the leaf.

When the same broken wiring is instead exercised by **calling the consumer-trait method directly**
on the context, the compiler sees a blanket impl of the consumer trait alongside the other candidate
impls, cannot commit to one, and falls back to a heuristic that reports only "the method exists but
its trait bounds were not satisfied", naming the consumer and provider traits but *not* descending
into the dependency that actually failed. The root cause is **hidden**: it is absent from the
output, not merely buried. Because these errors report nothing about the true cause, mixing them
with the surfaced classes would mislead a reader into looking for a root cause that is not there.
They are isolated under [hidden/](hidden/), and recovering their root cause requires either
re-checking the wiring to promote the error into a surfaced one, or the compiler-internal
introspection `cargo-cgp` performs through `rustc_driver` (which is how, on a pinned nightly with
the next-generation solver, it already surfaces causes that stable Rust hides).

## The verbosity problem

A second recurring difficulty is volume: a single mistake deep in a dependency graph surfaces at
*every* provider that transitively needs it, so the compiler prints one error per affected provider
even though there is only one thing to fix. If a `FooProvider` needs a `foo` field, a `BarProvider`
depends on `Foo`, and a `BazProvider` depends on `Bar`, then a missing `foo` field produces three
separate failures naming `FooProvider`, `BarProvider`, and `BazProvider`. The count of errors
reflects the depth of the graph, not the number of mistakes.

Because of this, **the documents here never record verbatim error output.** Reproducing a
multi-screen cascade would bloat the catalog and rot the moment a diagnostic shifts. Instead each
document summarizes the *kind* of message a class produces, states whether the root cause appears
anywhere in it, and pins the *position* where it appears when it does: very often near the last or
second-to-last error in a cascade, since the innermost failing bound is reported after the outer
ones. Recording the position is what lets a tool, or an agent, jump to the cause instead of reading
the noise. The [authoring conventions](writing-guide.md#class-documents) make this rule precise.

## The classes by code

Find the code of the error in this table, and take the rows of the code from the top. The first row
whose search finds a line of the error leads to its class. Where a row has no search, or shares it
with the row below, compare the signs with the message, and look at the place of the caret.

- **The searches** are patterns for `grep -n`, over the output of `cargo check` on stable `rustc`.
  [The debugging guide](../guides/debugging.md#grep-for-the-suspected-line) says how to capture
  that output.
- **One mistake can give errors of several codes.** Fix one, and compile again.
- **`__Context__`** is the name that the macros give the context of a definition.
- **A step on the way:** an `E0277` on a component's own trait, as `App: CanGreet` or
  `GreetHello: Greeter<App>`, can have none of these lines. It repeats an error beside it, so read
  that one.

[Rules behind rustc's codes](rust-codes.md) says what several classes share, such as which code an
unknown name gets.

| Code | Sign | Search | Class |
| --- | --- | --- | --- |
| `E0038` | ``the trait `DynFetcher` is not dyn compatible`` | – | [Dyn-incompatible generated trait](lowering/dyn-incompatible-trait.md) |
| `E0091` | a type parameter "is never used": `Context`, on a type of a module, or one of `#[generics(...)]` | – | [Module type parameter mismatch](lowering/module-type-parameters.md) |
| `E0107` | "missing generics for struct `…Component`", on a provider's header | `generics for struct` | [Unresolved wiring name](wiring/unresolved-wiring-name.md) |
| `E0107` | a trait gets one generic argument too many, or "missing generics for trait" | `trait takes` or `generics for trait` | [Wrong component half](lowering/wrong-component-half.md) |
| `E0107` | ``missing generics for type alias``, for a type of a module | `generics for type alias` | [Module type use](lowering/module-type-uses.md) |
| `E0107` | wrong arguments for a type that `#[use_type]` opens | – | [Module type parameter mismatch](lowering/module-type-parameters.md) |
| `E0117`, `E0210` | "only traits defined in the current crate", or a parameter that "must be used as an argument to some local type" | – | [Orphan-rule violation](wiring/orphan-rule.md) |
| `E0119` | `__CheckApp<…>` or `__CanUseApp<…>`, or the name in `#[check_trait(...)]` | ``^error.*trait `__C`` | [Mistakes in a check table](checks/check-tables.md#checks-that-conflict) |
| `E0119` | a caret on the name of a `#[cgp_auto_dispatch]` trait, or a provider trait for `UseDispatch` | – | [An impl beside a dispatch macro](wiring/dispatch-overlap.md) |
| `E0119` | `DelegateComponent<_>` for a context, so without a concrete key | `^error.*DelegateComponent<_>` | [Overlapping namespace forwarding](wiring/namespace-forwarding-conflict.md) |
| `E0119` | a concrete key, and both carets on entries of yours: one key twice, or a path that covers a longer one | – | [Conflicting wiring](wiring/conflicting-wiring.md) |
| `E0119` | a concrete key, and one caret on a namespace or its join, or `ChildNs<_>` for a component or a path | – | [Namespace override conflict](wiring/namespace-override-conflict.md) |
| `E0119` | the same, for namespaces that inherit from each other | – | [Namespace inheritance cycle](wiring/namespace-inheritance-cycle.md) |
| `E0186` | a method has a `&self` in the trait, "but not in the impl", beside an `E0107` | – | [Wrong component half](lowering/wrong-component-half.md) |
| `E0207` | an unconstrained `__Context__`, beside an `E0107` | ``parameter `__Context__` `` | [Wrong component half](lowering/wrong-component-half.md) |
| `E0207` | a parameter of an entry, of a `#[default_impl]` provider, or of a `#[cgp_computer]` function "is not constrained" | – | [Unconstrained generic](wiring/unconstrained-generic.md) |
| `E0220` | ``associated type `Error` not found for `__Context__` ``, or for `Self` | – | [Undeclared dependency](lowering/undeclared-dependency.md) |
| `E0223`, `E0433` | `Self::Error`, or `Self`, in a type of a `#[cgp_module]` | – | [Undeclared dependency](lowering/undeclared-dependency.md) |
| `E0271` | `<__Context__ as HasErrorType>::Error ==`, on a `#[cgp_impl]` | `^error.*<__Context__ as` | [Undeclared dependency](lowering/undeclared-dependency.md) |
| `E0271` | `<__PartialPerson<…> as UpdateField<…>>::Mapper ==`, or `FromVariant<…>>::Value ==` | `^error.*__Partial` or `as FromVariant<` | [Extensible data](data/extensible-data.md) |
| `E0271` | a note on `__CgpDispatchWalk__…`, for a payload with another associated type | `__CgpDispatch` | [A variant that dispatch cannot serve](checks/enum-dispatch.md) |
| `E0271` | `<CheckedAdd as Computer<…>>::Output ==`, for a `#[cgp_computer]` function | `as Computer<.*::Output ==` | [Check-trait failure](checks/check-trait-failure.md#function-with-another-error-type) |
| `E0271` | "expected `IntoIter<u16>` to be an iterator that yields `u8`" | `to be an iterator` | [Unsatisfied ordinary trait bound](checks/ordinary-trait-bound.md) |
| `E0271` | `<… as HasField<…>>::Value ==`, or an abstract type that differs from the one a provider fixes | – | [Check-trait failure](checks/check-trait-failure.md) |
| `E0275` | "overflow evaluating the requirement", at a `cgp_namespace!`, or at a check of a context that joins it | `__Key__` | [Namespace inheritance cycle](wiring/namespace-inheritance-cycle.md) |
| `E0275` | the same at a field of a context, and at its wiring | – | [a context's field of its own abstract type](../guides/abstract-types-in-fields.md), or of [a module's projection](../reference/macros/cgp_module.md#known-limitations) |
| `E0275` | the same at a check of a component | – | [Wiring cycle](wiring/wiring-cycle.md) |
| `E0277` | ``the size for values of type `Self` cannot be known``, on `#[cgp_module]` | `` values of type `Self` `` | [Module type parameter mismatch](lowering/module-type-parameters.md) |
| `E0277` | ``the size for values of type `[u8]` cannot be known``, on a getter macro | `values of type` | [Ill-formed generated type](lowering/ill-formed-generated-type.md) |
| `E0277` | `__Context__: HasName`, on a `#[cgp_impl]` or a `#[cgp_fn]`, or the same on the name that your definition gives the context | ``^error.*`__Context__`` | [Undeclared dependency](lowering/undeclared-dependency.md) |
| `E0277` | `UnitArea: IsProviderFor<…>`, on a `#[cgp_impl]`, with a help that names another key | `^error.*IsProviderFor<.*__Context__` | [Unresolved wiring name](wiring/unresolved-wiring-name.md) |
| `E0277` | `` `std::fmt::Error` is not the key of an abstract type ``, on a `type` statement | `not the key of an abstract type` | [Unresolved wiring name](wiring/unresolved-wiring-name.md#a-type-statement-for-another-key) |
| `E0277` | `PathCons<…>: DefaultNamespace<App>`, a path, a component, or a type that another namespace lacks, as `GreeterComponent: AppNamespace<App>`, or `Item: DefaultImpls1<…>` for a type without a default | ``is not implemented for `PathCons`` or `^error.*DefaultImpls` | [Unregistered namespace path](checks/unregistered-namespace-path.md) |
| `E0277` | a bound on a partial type, as `__PartialPerson<…>: UpdateField<…>`, or on `FromVariant` | `^error.*__Partial` or `^error.*FromVariant<` | [Extensible data](data/extensible-data.md) |
| `E0277` | `(dyn … + 'static): DynGreeter<App>`, for a `UseDyn` field that holds another dyn type | ``^error.*bound `(dyn`` | [Check-trait failure](checks/check-trait-failure.md), or beside an `E0038`, [Dyn-incompatible generated trait](lowering/dyn-incompatible-trait.md) |
| `E0277` | a note on `__CgpDispatchWalk__…`, or for an enum without variants a bound on `__CgpDispatchType__…` | `__CgpDispatch` | [A variant that dispatch cannot serve](checks/enum-dispatch.md) |
| `E0277` | a `help:` that `HasFields` is not implemented, for a type without its derive | ``trait `HasFields` is not implemented`` | [Extensible data](data/extensible-data.md) |
| `E0277` | `String: Copy`, with `UseType<String>` in the first note, or `UseType<String>: ScalarTypeProvider<App>` | ``required for `UseType<`` | [Check-trait failure](checks/check-trait-failure.md#abstract-type-without-its-bound), for an abstract type whose type misses a bound |
| `E0277` | `String: Copy`, with `CopyField` in the first note | `^error.*: Copy` | [Check-trait failure](checks/check-trait-failure.md#field-read-by-value), for a field that is read by value |
| `E0277` | `App: CanUseComponent<…>`, `GreetHello: Greeter<App>`, or a consumer trait that a called function requires, with the missing bound in a `help:` | `HasField<.*is not implemented` for a missing field, or `DelegateComponent<.*is not implemented` for a component without an entry | [Check-trait failure](checks/check-trait-failure.md), or for a type that is no key, [a mistake in the check](checks/check-tables.md#an-entry-that-is-no-component) |
| `E0277` | the same, with an inner and an outer provider in the chain | – | [Higher-order provider layer failure](checks/higher-order-provider-layer.md) |
| `E0277` | many such blocks at once, for components that need each other | – | [Verbose dependency cascade](checks/verbose-cascade.md) |
| `E0277` | the same beside an `E0119` on a key of the same component | – | [Conflicting wiring](wiring/conflicting-wiring.md) |
| `E0277` | `GreetHello: IsProviderFor<…>`, on a plain `impl` of a provider trait | `^error.*IsProviderFor<` | [Provider impl without the macro](lowering/provider-impl-without-macro.md) |
| `E0277` | `GreetPerson: IsProviderFor<…>`, at a check, with "expected `Person`, found `Robot`", or "found `()`" | `^error.*IsProviderFor<` | [Check-trait failure](checks/check-trait-failure.md#provider-for-other-arguments), for other arguments, or for [a check without parameters](checks/check-tables.md#an-entry-without-parameters) |
| `E0277` | any other bound in the headline, as `f64: Eq`, or a bound on an empty list, as `Nil: ComposeProviders` | – | [Unsatisfied ordinary trait bound](checks/ordinary-trait-bound.md) |
| `E0284` | ``cannot infer type for type parameter `Context` declared on the type alias`` | – | [Module type use](lowering/module-type-uses.md) |
| `E0284` | ``type annotations needed for `((), __PartialPerson<_, …>)` `` | `^error.*__Partial` | [Extensible data](data/extensible-data.md) |
| `E0308` | the tags of two fields or variants, labelled with a length, a character, or a number | `PhantomData<` | [Extensible data](data/extensible-data.md) |
| `E0308` | an associated type of a module's trait against the type behind it | `associated type` | [Module type use](lowering/module-type-uses.md) |
| `E0308` | "expected `&InnerCalculator`, found `&__Context__`", beside an `E0107` | ``found `&__Context__` `` | [Wrong component half](lowering/wrong-component-half.md) |
| `E0309` | an associated type "may not live long enough", on `#[cgp_module]` | – | [Module type parameter mismatch](lowering/module-type-parameters.md) |
| `E0369` | `==` on the result of an extraction, whose type names `__PartialShape<…>` | `^error.*__Partial` | [Extensible data](data/extensible-data.md) |
| `E0392` | a parameter in `#[generics(...)]` "is never used" | – | [Module type parameter mismatch](lowering/module-type-parameters.md) |
| `E0405`, `E0422` | a trait in an attribute of a `#[cgp_module]`, or an opened type, is not in scope | – | [Out-of-scope generated name](lowering/out-of-scope-generated-name.md) |
| `E0423`, `E0532` | ``a type alias named `Fee` exists in another namespace``, on a tuple struct of a module | `type alias named` | [Module type use](lowering/module-type-uses.md) |
| `E0425` | a bare `Error` or another abstract type | ``type `Error` `` for that type | [Undeclared dependency](lowering/undeclared-dependency.md) |
| `E0425` | the `…Component` of a consumer trait, or of a trait that is no component, beside an `E0107` or an `E0119` | – | [Wrong component half](lowering/wrong-component-half.md) |
| `E0425` | a key, a provider, or a type of a wiring entry, the context of a table, or the `…Component` of a provider trait | – | [Unresolved wiring name](wiring/unresolved-wiring-name.md) |
| `E0425` | a parameter of `#[impl_generics]` alone in a signature, a type that a body declares, in a turbofish of `#[handle_error]`, or an opened type | – | [Out-of-scope generated name](lowering/out-of-scope-generated-name.md) |
| `E0428` | `__CheckApp` or `__CanUseApp`, or the name in `#[check_trait(...)]` | ``the name `__C`` | [Mistakes in a check table](checks/check-tables.md#two-tables-of-one-name) |
| `E0428` | a name "is defined multiple times" | – | [Conflicting wiring](wiring/conflicting-wiring.md) |
| `E0433` | "use of undeclared type", on a parameter of `#[impl_generics]` before a `::`, or on `Box` without `std` | – | [Out-of-scope generated name](lowering/out-of-scope-generated-name.md) |
| `E0477` | an enum that borrows, dispatched by reference, "does not fulfill the required lifetime" | – | [A variant that dispatch cannot serve](checks/enum-dispatch.md#an-enum-that-borrows) |
| `E0477` | the same for a bound on `FieldsRef` for every lifetime | – | [Extensible data](data/extensible-data.md) |
| `E0477` | the same for a type that a provider needs to be `'static`, as `&'a str` | – | [Unsatisfied ordinary trait bound](checks/ordinary-trait-bound.md) |
| `E0521`, `E0597` | a call on an enum that borrows, with the note "this implies a `'static` lifetime" on a dispatch macro | ``implies a `'static` lifetime`` | [A variant that dispatch cannot serve](checks/enum-dispatch.md#an-enum-that-borrows) |
| `E0576` | ``cannot find associated type `Scalr` in trait``, on an import | – | [Unresolved imported abstract type](lowering/unresolved-imported-type.md) |
| `E0599` | a variant, a function, or a method not found for a module's type, as `<__Context__ as HasShapeTypes>::Label` | `^error.*for associated type` | [Module type use](lowering/module-type-uses.md), or for an abstract type of a `#[cgp_type]` trait, an [undeclared bound](lowering/undeclared-dependency.md#uses-that-keep-rustcs-error) |
| `E0599` | a method "exists" for `&__Context__`, but its bounds "were not satisfied", or the same for a type parameter that your definition names, as `&Context` | `^error.*__Context__` or `^error.*type parameter` | [Undeclared dependency](lowering/undeclared-dependency.md) |
| `E0599` | the same on a partial type of a builder or an extractor | `^error.*__Partial` | [Extensible data](data/extensible-data.md) |
| `E0599` | the same on an enum, for a method of a `#[cgp_auto_dispatch]` trait | `__CgpDispatch` | [A variant that dispatch cannot serve](checks/enum-dispatch.md#under-cgp_auto_dispatch) |
| `E0599` | the same on a context of yours, or the method is not found | – | [Unsatisfied dependency (hidden)](hidden/unsatisfied-dependency.md) |
| `E0599` | the same on an enum or a struct that lacks its derive, as for `upcast` or `from_variant` | – | [Extensible data](data/extensible-data.md) |
| `E0609` | ``no field `name` on type `<__Context__ as HasShapeTypes>::Label` ``, or for another type of a module. An abstract type of a `#[cgp_type]` trait has no fields | `^error.*<.* as ` | [Module type use](lowering/module-type-uses.md) |
| `E0726` | "implicit elided lifetime not allowed here", on a provider's header | – | [Unresolved wiring name](wiring/unresolved-wiring-name.md) |
| `E0782` | "expected a type, found a trait", on a key | – | [Unresolved wiring name](wiring/unresolved-wiring-name.md) |

An `E0599` on a context can stand for any mistake that leaves a component without a working
provider, a cycle or a missing entry included, so check the wiring to see which class it is.

The directories group the classes by where the cause is:

- [hidden/](hidden/): the message does not hold the cause.
- [checks/](checks/): a check makes the compiler name the cause.
- [wiring/](wiring/): the entries of a table conflict, lead in a circle, or name what does not
  exist.
- [lowering/](lowering/): the code that a macro generated from a definition does not compile.
- [data/](data/): an operation on a record or an enum does not fit its state or its derives.
