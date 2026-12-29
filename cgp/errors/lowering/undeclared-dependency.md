# Undeclared dependency

A `#[cgp_fn]`, `#[cgp_impl]`, `#[cgp_component]`, or `#[cgp_builder]` definition uses a trait, an
inner provider, or an abstract type it does not declare. The generated code then relies on a bound
that the generated context or the inner provider lacks, and the compiler reports an error about that
parameter (`E0599`, `E0220`, `E0425`, or `E0277`).

## What triggers it

This class is a *lowering* failure: every dependency a CGP definition relies on must be declared in
an attribute, because the macros lower the definition into an impl over a generated context
parameter and only the declared dependencies become bounds on it. `#[cgp_fn]` lowers a function
into a blanket impl, `impl<__Context__> Describe for __Context__ where __Context__: GetName`, and
`#[cgp_impl]` lowers a provider into `impl<__Context__> Greeter<__Context__> for GreetHello`, with
`self` renamed to a `&__Context__` parameter and `Self` to `__Context__`. Three attributes write the
bounds: [`#[uses]`](../../reference/attributes/uses.md) a trait on the context,
[`#[use_provider]`](../../reference/attributes/use_provider.md) an inner provider's provider trait,
and [`#[use_type]`](../../reference/attributes/use_type.md) an abstract type together with the trait
that declares it. A dependency left out of them is used on a context that carries no bound for it.

The macros cannot catch the omission, because they do not type-check what they lower: which trait a
method belongs to, or which trait declares an associated type, is known only to the compiler. So the
omission is an
[acceptable failure](../../implementation/writing-guide.md#documenting-failure-modes)
that CGP defers to the compiler. It takes one shape for each kind of declaration.

### A trait the body calls without `#[uses]`

A body may call any trait on the context, but each trait it calls must be declared with `#[uses]`:

```rust
#[cgp_fn]
pub fn get_count(&self, #[implicit] count: &u64) -> u64 {
    *count
}

#[cgp_fn]
#[uses(GetName)]
pub fn describe(&self) -> String {
    format!("{} ({})", self.get_name(), self.get_count()) // `GetCount` is not declared
}
```

`describe` calls `get_count`, a method of the `#[cgp_fn]` trait `GetCount`, but `#[uses]` lists only
`GetName`. The same mistake arises for a consumer trait called in a `#[cgp_impl]` body, for an
associated function called on `Self` (`Self::raise_error(…)` needs `CanRaiseError`), and for a
generic trait, whose declaration must also give the arguments the call uses
(`#[uses(CanFormatPair<(u32, u64)>)]`).

An untyped `.raise_error()` in a [`#[handle_error]`](../../reference/attributes/handle_error.md) body
needs its source type declared by other means, because it does not add a bound of its own. It uses
`CanRaiseErrorWithContext`, or `CanRaiseError` in a function without a receiver, for the type the
compiler infers from the `Result`, so that type must be listed in the attribute, as in
`#[handle_error(ParseIntError)]`, named in a turbofish, as in `.raise_error::<ParseIntError>()`, or
declared through `#[uses(...)]`, as `#[uses(CanRaiseErrorWithContext<ParseIntError>)]`.

### An inner provider without `#[use_provider]`

A [higher-order provider](../../concepts/higher-order-providers.md) calls its inner provider through
the provider trait, which needs the inner parameter bounded by that trait:

```rust
#[cgp_impl(new ScaledArea<InnerCalculator>)]
impl<InnerCalculator> AreaCalculator {
    fn area(&self, #[implicit] scale_factor: f64) -> f64 {
        InnerCalculator::area(self) * scale_factor * scale_factor // not imported
    }
}
```

Without `#[use_provider(InnerCalculator: AreaCalculator)]`, the parameter `InnerCalculator` carries
no `AreaCalculator<Self>` bound, so the associated-function call cannot resolve.

### An abstract type without `#[use_type]`

An [abstract type](../../concepts/abstract-types.md) such as the context's `Error` is an associated
type of a trait the context implements, so using it needs that trait as a bound:

```rust
#[cgp_impl(new ValidateNothing)]
impl Validator {
    fn validate(&self) -> bool {
        let _e: Option<Self::Error> = None; // `HasErrorType.Error` is not imported
        true
    }
}
```

`Self::Error` names an associated type of the context, which carries no `HasErrorType` bound. A bare
`Error` is the same mistake in the form `#[use_type]` teaches: without the import, nothing rewrites
`Error` into `<Self as HasErrorType>::Error`, so the name refers to no type at all.

### A component requirement the provider does not declare

A component can require a trait of every context, and each provider must then declare it too:

```rust
#[cgp_component(Greeter)]
#[extend(HasName)]
pub trait CanGreet {
    fn greet(&self);
}

#[cgp_impl(new GreetHello)]
impl Greeter {
    fn greet(&self) {} // `HasName` is not declared, though the component requires it
}
```

The component's [`#[extend(HasName)]`](../../reference/attributes/extend.md), like a component's
`#[use_type(HasErrorType.Error)]`, its supertraits, and its own `where Self: HasName`, lowers to a
`where` clause on the provider trait, `trait Greeter<__Context__> where __Context__: HasName`. A
provider impl must satisfy that clause from its own declarations, so `GreetHello` fails even though
its body never calls `HasName`. A [`UseDefault`](../../reference/providers/use_default.md) provider
written with `#[cgp_impl(UseDefault)]` fails the same way.

### A builder step a composite's chain does not declare

A [`#[cgp_builder]`](../../reference/macros/cgp_builder.md) composite bounds each step's input by
the steps of its [`#[use_builder]`](../../reference/attributes/use_builder.md) chains, in their
order. Its body may therefore call only those steps, in that order:

```rust
#[cgp_builder]
#[use_builder(BuildConfig => WithConfig, BuildDatabase => Built)]
pub fn build_backwards(self) -> Built {
    self.build_database().build_config() // the chain starts with `BuildConfig`
}
```

The impl bounds the generated context by `BuildConfig` alone, so `build_database` on `self` lacks a
bound to resolve through. The failure appears at the composite's definition, before any call.

## The raw diagnostic

This section describes what plain `cargo check` prints on stable `rustc`, the fallback when
`cargo-cgp` is not on hand; [How cargo-cgp presents it](#how-cargo-cgp-presents-it) below covers
the readable form. This is a **surfaced** class: each shape names what is missing somewhere in its
output, but frames it as a property of the generated `__Context__` and steers toward a wrong fix.
Each shape has its own diagnostic:

- **An undeclared trait:** an [`E0599`](../error_codes/e0599.md). A method call reads "the method
  `get_count` exists for reference `&__Context__`, but its trait bounds were not satisfied", with a
  note listing the `HasField<Symbol<…>>` bounds of the called trait's blanket impl, which suggest a
  missing field. Its `help:` offers to "restrict type parameter `__Context__`" by splicing
  `: GetCount` after the `#[cgp_fn]` attribute. An associated-function call reads "no associated
  function or constant named `raise_error` found for type parameter `__Context__`", with the same
  spliced suggestion, written with `/* SourceError */` placeholders. For a generic trait, stable
  `rustc` also labels the call an associated function and suggests rewriting it as
  `__Context__::format_pair(…)`.
- **An unimported inner provider:** an `E0599` "no associated function or constant named `area`
  found for type parameter `InnerCalculator`", whose `help:` offers to restrict the parameter by
  `AreaCalculator</* __Context__ */>`, naming the generated context, or by the consumer trait
  `CanCalculateArea`, the wrong half of the component.
- **An unimported abstract type:** `Self::Error` gives one [`E0220`](../error_codes/e0220.md),
  "associated type `Error` not found for `__Context__`" in a `#[cgp_impl]` (or "for `Self`" in a
  `#[cgp_fn]`), with no help. A bare `Error` gives an [`E0425`](../error_codes/e0425.md), "cannot
  find type `Error` in this scope", whose `help:` offers to import `std::error::Error`,
  `std::fmt::Error`, `std::io::Error`, and other types named `Error`. When the component itself
  imports the type, its `#[use_type(HasErrorType.Error)]` requires `HasErrorType` of every context,
  so the provider also fails that requirement and stable adds four
  [`E0277`](../error_codes/e0277.md) blocks on `__Context__`: two on `HasErrorType`, "required by a
  bound in `Loader`", and two on the `DelegateComponent<ErrorTypeProviderComponent>` and
  `IsProviderFor<ErrorTypeProviderComponent, __Context__>` bounds behind it.
- **An undeclared requirement:** an `E0277` "the trait bound `__Context__: HasName` is not
  satisfied", with the caret on the `#[cgp_impl]` attribute and a note "required by a bound in
  `Greeter`" pointing at the component's `#[extend(HasName)]`. A `help:` or the caret's label names
  the bound behind the trait: a `HasField<Symbol<4, Chars<'n', …>>>` for a `#[cgp_auto_getter]`
  trait, which suggests a missing field, or `DelegateComponent<NameGetterComponent>` for a
  `#[cgp_getter]` component. The error can repeat, once for each place the compiler checks the
  bound.
- **An untyped raise in a `#[handle_error]` body:** one `E0277` block for each magic method, "the
  trait bound `__Context__: CanRaiseErrorWithContext<_>` is not satisfied" in a function with a
  receiver, with the caret on the magic method's name and the source type left as `_`. Its help
  points at the component's `#[cgp_component]` and labels the unmet
  `DelegateComponent<ErrorRaiserWithContextComponent>`, `IsProviderFor`, and provider-trait
  requirements. A function without a receiver names `CanRaiseError<_>` and `ErrorRaiserComponent`
  instead.
- **An undeclared composite step:** an `E0599` "no method named `build_database` found for type
  parameter `__Context__`", whose `help:` offers to restrict `__Context__` by `BuildDatabase`,
  spliced after the `#[cgp_builder]` attribute. A call on an intermediate output names that
  output's parameter instead, such as `WithConfig`. Its help then writes the bound into the
  `#[use_builder]` chain.

## Where the root cause is

The root cause is **present in every shape but misframed**: the output names the trait or the type
the definition uses, never the declaration it lacks. The undeclared trait appears in the `E0599`'s
"restrict type parameter `__Context__`" help, the abstract type in the `E0220` headline, and the
required trait in the `E0277` headline, each as a property of `__Context__`, a name the author never
wrote. The helps around them point at wrong fixes: a missing field (the `HasField` notes), an edit
spliced into the macro attribute (`#[cgp_fn]: GetCount`, which is not valid syntax), a bound written
with `/* … */` placeholders, or an import of `std::error::Error`. A bare `Error` without a
requirement of the component names only the type, not the trait that declares it.

The reliable landmark is the generated name. A headline or a help that mentions `__Context__`
(including the help that restricts an inner provider's parameter by
`AreaCalculator</* __Context__ */>`) places the error in a CGP definition whose declarations are
incomplete. For the undeclared requirement, the "required by a bound in" note also names the
component and points at the attribute that requires the trait, which is the dependency to copy into
the provider.

## How cargo-cgp presents it

`cargo-cgp` reshapes each shape into one error that names what was used and not declared, carries
the declaration to write in a `help`, and keeps `rustc`'s own code. The codes are defined in the
[cargo-cgp error-code catalog](../../../cargo-cgp/error-code.md) (summarized in
[cargo-cgp-codes.md](../error_codes/cargo-cgp-codes.md)):

- **`[CGP-E030]`** for an undeclared trait, with the trait written with the arguments the call uses:
  ``the trait `CanFormatPair<(u32, u64)>` is used but not declared as a dependency``, and
  ``help: declare it as a dependency with `#[uses(CanFormatPair<(u32, u64)>)]` ``. The arguments
  are read from the written argument types or the declared types of the parameters passed. An
  argument it cannot read stays as the trait's own parameter, and the help says to replace it:
  "with the type the call uses in place of `SourceError`". The headline then names the trait alone.
  Each of these messages writes a trait by the name that the module imports it by. Without that name
  in scope at the definition, there is no help.
- **`[CGP-E031]`** for an unimported inner provider, with a generic component's parameters written
  from the call (`AreaCalculator<Shape>`):
  ``the inner provider `InnerCalculator` is used but not imported``, and
  ``help: import it with `#[use_provider(InnerCalculator: AreaCalculator)]` ``. When two provider
  traits declare the called function and the impl implements neither, the import is ambiguous and
  rustc's error stays.
- **`[CGP-E035]`** for an unimported abstract type, reported once per definition for each type:
  ``the abstract type `Error` is used but not imported``, and
  ``help: import it with `#[use_type(HasErrorType.Error)]` ``. The tool rewords the `E0220` of
  `Self::Error`, and the `E0425` of a bare `Error` when a requirement of the component names the
  trait that declares it; the `E0277` blocks of that requirement are dropped, since the import
  satisfies them too. In a definition that writes the type both ways, `Self::Error` is reworded, and
  the `E0425` of the bare `Error` is dropped.
- **`[CGP-E036]`** for an undeclared requirement, reported once per provider in place of every error
  that the declaration satisfies, also those on a type that needs it, with the caret on the macro's
  call site, and the context written as `Self` in any requirement that names it:
  ``the provider trait `Greeter` requires `HasName` of the context, but the provider `GreetHello` does not declare it``,
  and ``help: declare it as a dependency with `#[uses(HasName)]` ``, or
  `#[use_type(HasErrorType.Error)]` for an abstract-type component. The help is left out when one of
  the requirements cannot be declared in the form that the message has.
- **`[CGP-E072]`** for a composite step called out of order, with the caret on the call. For a step
  called too early, the header names the step, its input in the chain, and the step that produces
  that input. The help names the producing step:
  ``help: call `build_config` first, as the chain declares``. For a step that the body calls again,
  the header says that the chain has run it, and the help removes the call:
  ``help: remove this call of `build_config` ``. The impl's `where` clauses give the chain, since
  `#[use_builder]` lowers to them.
- **`[CGP-E081]`** for an untyped raise in a `#[handle_error]` body, with the caret on the magic
  method's name:
  `` `.raise_error()` raises a source error type that `parse_level` does not declare ``. The help
  names both fixes with the receiver's error type, or `E` when the tool does not read it:
  ``help: list the type in the attribute, as `#[handle_error(ParseIntError)]`, or name it at the call, as `.raise_error::<ParseIntError>()` ``.
  For an untyped `.raise_and_wrap_error()`, both name that method. For an error that borrows, the
  help declares a bound over every lifetime instead.

A call on another type than the context keeps `rustc`'s output on purpose, such as a method call on
the parameter `value: &Value`, or `Value::describe(value)` on the parameter of a component. Its fix
is a bound on `Value`, which neither attribute can write. A call in a hand-written impl keeps it as
well, with or without `#[cgp_provider]`, since such an impl takes neither `#[uses]` nor
`#[use_provider]`. So does a hand-written impl in a composite's shape, since a `#[use_builder]`
chain does not declare its order. The other shapes the tool does not fully reshape are gaps, listed
under [Notes for tooling](#notes-for-tooling).

## Resolving it

Declare the dependency on the definition that uses it, with the attribute for its kind:

- **A trait:** add it to `#[uses(…)]`, with the arguments the call uses for a generic trait, as in
  `#[uses(GetName, GetCount)]` or `#[uses(CanRaiseError<String>)]`. For an untyped `.raise_error()`
  in a `#[handle_error]` body, list the source type in the attribute, as in
  `#[handle_error(ParseIntError)]`, or name it in a turbofish. Another method of the provider's own
  component is no dependency. Call it [through the
  provider](../../reference/macros/cgp_impl.md#syntax), as `<RunAll as Runner<Self>>::start(self)`.
  A `#[uses(CanRun)]` would ask the context for this provider again, which is a
  [cycle](../wiring/wiring-cycle.md).
- **An inner provider:** import it with `#[use_provider(InnerCalculator: AreaCalculator)]`, which
  supplies the context argument the provider trait takes first.
- **An abstract type:** import it with `#[use_type(HasErrorType.Error)]`, then write it bare
  (`Error`).
- **A component requirement:** declare the same trait on the provider, `#[uses(HasName)]` for a
  trait or `#[use_type(HasErrorType.Error)]` for an abstract-type component.
- **A composite step:** call the steps in the order that a `#[use_builder]` chain declares. Or
  declare the chain in the body's order.

A hand-written `where Self: Trait` bound declares a trait as well, but the attributes are the
idiomatic form, and `#[use_type]` also rewrites the bare type name.

## Notes for tooling

These shapes keep `rustc`'s wording or lack a help, and each needs more than the emitter has:

- **A bare `Error` that no requirement explains:** the `E0425` comes from name resolution, before
  the compiler has built the HIR or can say which traits declare an `Error`, and nothing later
  names the trait. Recognizing it would need the error's span placed inside a CGP definition from
  the source map alone, and the trait to import found once the crate's traits are known.
- **A bare `Error` in a struct of a `#[cgp_module]`:** a `[CGP-E035]` on a `Self::Error` in the
  module's functions stands for the bare uses in its impls. The struct is none of them, so its
  `E0425` keeps rustc's `std::error::Error` import suggestion, though the one import fixes both.
- **Two abstract-type traits that declare the same name:** the import is ambiguous, and the tool
  does not guess. A rewording could list the candidate imports instead.
- **A trait with a lifetime or const parameter:** the `[CGP-E030]` and `[CGP-E031]` helps write only
  type arguments, so the header stands without one.
- **A provider called by its own path:** a provider body calling another provider directly,
  `WidthArea::area(self)`, without declaring what that provider requires of the context, keeps
  rustc's `E0277` on the generated `__Context__`; the called provider is not an inner provider, so
  `[CGP-E031]` does not claim it, and nothing names the missing `#[uses(…)]`.
- **A call by the trait's own path:** `CanGreet::greet(self)` fails with an `E0277` on the bound
  `__Context__: CanGreet`. The tool looks for a method that is missing, which is an `E0599`, so
  nothing names the `#[uses(CanGreet)]`.
- **A constant of an undeclared trait:** the tool looks for the functions of a name, so
  `Self::LIMIT` and `Inner::LIMIT` keep rustc's `E0599`.
- **Several traits of one function, none of them in scope:** the `[CGP-E030]` names the first
  consumer trait, and does not say that another one fits too.
- **A value's parameter called by path:** `Value::describe(value)` in a `#[cgp_fn]`, or in a
  provider whose own type names `Value`, reads as the call of an inner provider when one provider
  trait declares the function. Its `[CGP-E031]` names an import, where the fix is a bound on
  `Value`.
- **A context that the provider names itself:** in `impl<Context> Greeter for Context`, an
  undeclared requirement keeps its `E0277` and an unimported `Self::Error` its `E0220`, since the
  tool looks for the generated `__Context__`.
- **A type of a requirement over every lifetime:** for `for<'b> HasView<'b>`, the error that
  `<Self as HasView<'static>>::View` is not well-formed stays beside the `[CGP-E036]`. One
  declaration clears both.
- **A requirement for a trait with its own message:** rustc words an unmet `Send`, `Iterator`, or
  `Display` without the bound, so the tool does not take the error for the component's requirement.
- **A requirement for a callable context:** the `[CGP-E036]` writes `Fn(&u8) -> u8` as
  `Fn<(&u8,)>`, the compiler's form, which `#[uses]` does not take, so it has no help.
- **A lifetime without a name:** a provider for `Keeper<'_, K>` has to name the lifetime before it
  can declare `TagFor<&'a K>`. The `[CGP-E036]` writes `TagFor<&K>`, without a help.
- **Two lifetimes of one name:** for a provider that calls its lifetime `'b`, the `[CGP-E036]`
  writes the requirement `for<'b> TagFor<(&'b u8, &'a u8)>` as `for<'b> TagFor<(&'b u8, &'b u8)>`.
  The binder needs another name there.
- **Two requirements that read alike:** for two traits of one name in different modules, or two
  types of one name in the arguments, the `[CGP-E036]` writes the same text twice.
- **A mismatch that follows from a missing import:** for a type of the requirement in an `async`
  method or an associated type, rustc's `E0271` stays beside the `[CGP-E036]`. It does not name the
  type that the import makes well-formed.
- **An abstract type in a type of a `#[cgp_module]`:** `Self::Error` in a struct keeps an `E0223`,
  and in a type alias an `E0433`. The macro lowers these types without the context, so `Self` is
  none there. Nothing says to import the type on the module and to write it as the bare `Error`.
- **A composite step that the chains lack:** rustc's `E0599` and its help stay when a body calls
  such a step. The help writes the bound into the `#[use_builder]` chain. The impl's clauses do not
  name the step. The output therefore never says that the chain lacks it.

The `[T]: Sized` errors that an unresolved call's result type can trail, notably in an `async` body,
are also left in place: they can land off the failing expression, where dropping them reliably
would need type information the emitter cannot obtain.

## Backing fixtures

These fixtures pin the class, one group per shape:

- [`lowering/undeclared-dependency/undeclared_uses_trait.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_uses_trait.rs):
  a `#[cgp_fn]` body calling the `#[cgp_fn]` trait `GetCount` that `#[uses]` omits; `[CGP-E030]`.
- [`lowering/undeclared-dependency/undeclared_uses_trait_in_cgp_impl.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_uses_trait_in_cgp_impl.rs):
  the provider counterpart, a `#[cgp_impl]` body calling an undeclared trait; `[CGP-E030]`.
- [`lowering/undeclared-dependency/undeclared_uses_trait_in_async_cgp_impl.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_uses_trait_in_async_cgp_impl.rs):
  the same in an `async fn` body, whose receiver reaches the call through the `let` the async
  lowering adds; `[CGP-E030]`.
- [`lowering/undeclared-dependency/undeclared_generic_trait.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_generic_trait.rs):
  a generic consumer trait called with a written argument; the help writes
  `CanFormatPair<(u32, u64)>`.
- [`lowering/undeclared-dependency/undeclared_generic_trait_parameter.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_generic_trait_parameter.rs):
  the argument is a parameter of the function, whose declared type gives `CanFormatPair<u32>`.
- [`lowering/undeclared-dependency/undeclared_generic_trait_annotated_argument.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_generic_trait_annotated_argument.rs):
  the argument is a `let` whose annotation gives `CanFormatPair<u32>`.
- [`lowering/undeclared-dependency/undeclared_uses_trait_annotated_receiver.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_uses_trait_annotated_receiver.rs):
  a `#[cgp_impl]` body calling through `let context: &Self = self;`; the annotation names the context,
  so the `[CGP-E030]` reports it.
- [`lowering/undeclared-dependency/undeclared_uses_trait_forwarded_annotated_receiver.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_uses_trait_forwarded_annotated_receiver.rs):
  the same through an untyped `let` copying the annotated one.
- [`lowering/undeclared-dependency/undeclared_uses_trait_annotated_other_type.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_uses_trait_annotated_other_type.rs):
  a `let` annotated with another type parameter, whose fix is a bound on that parameter, so `rustc`'s
  `E0599` stays.
- [`lowering/undeclared-dependency/undeclared_uses_trait_receivers_in_fn.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_uses_trait_receivers_in_fn.rs):
  a `#[cgp_fn]` body's receivers; `[CGP-E030]` for each that is the context, and `rustc`'s `E0599`
  for a `String` and a clone of another parameter.
- [`lowering/undeclared-dependency/undeclared_uses_trait_receivers_in_impl.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_uses_trait_receivers_in_impl.rs):
  the context reached through a clone, a reborrow, a closure's parameter, and a `let` annotated `&_`
  in a provider; `[CGP-E030]` for each.
- [`lowering/undeclared-dependency/undeclared_calls_on_unread_receivers.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_calls_on_unread_receivers.rs):
  calls on an `Option`, a `String`, a getter's result, and the wrapped context, in a `#[cgp_fn]` and
  a provider; `rustc`'s `E0599`s stay, without their suggestion of a call that lacks the context
  (`local`).
- [`lowering/undeclared-dependency/method_call_with_provider_trait_alone.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/method_call_with_provider_trait_alone.rs):
  a component's method called on a provider and on a context, where only the provider trait is in
  scope; `rustc`'s `E0599`s stay, and only the first, which gives the context, keeps the suggestion
  of a call through the type (`local`).
- [`lowering/undeclared-dependency/undeclared_calls_behind_pointers.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_calls_behind_pointers.rs):
  calls on the context behind an `Arc`, a `Box`, and an `Rc<Box<…>>`; `[CGP-E030]` for each.
- [`lowering/undeclared-dependency/undeclared_call_through_guard.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_call_through_guard.rs):
  a call on the context through the guard of a `RefCell`, which keeps `rustc`'s `E0599`
  (`local`).
- [`lowering/undeclared-dependency/undeclared_calls_with_other_arguments_on_one_line.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_calls_with_other_arguments_on_one_line.rs):
  two calls on one line that need the trait with different arguments; a `[CGP-E030]` for each, whose
  headline names its arguments.
- [`lowering/undeclared-dependency/undeclared_uses_trait_captured_receiver.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_uses_trait_captured_receiver.rs):
  `self` behind `&mut`, captured by a closure and called as an argument; `[CGP-E030]`.
- [`lowering/undeclared-dependency/undeclared_uses_trait_in_cgp_module.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_uses_trait_in_cgp_module.rs):
  the public and private functions of a `#[cgp_module]`; `[CGP-E030]` in each.
- [`lowering/undeclared-dependency/undeclared_trait_shared_method_name.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_trait_shared_method_name.rs):
  two CGP traits declaring `describe`, of which rustc's notes point at neither; the `[CGP-E030]`
  names the `#[cgp_fn]` trait `Describe`, the one that the module imports.
- [`lowering/undeclared-dependency/undeclared_trait_shared_name_noted.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_trait_shared_name_noted.rs):
  the same names, for a method call and for `Self::describe(self)`; the `[CGP-E030]` names the trait
  in scope. A call on a clone of another parameter keeps `rustc`'s `E0599`.
- [`lowering/undeclared-dependency/undeclared_trait_shared_by_components.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_trait_shared_by_components.rs):
  two components that declare `describe`; the `[CGP-E030]` names the one in scope, for a method call
  and for `Self::describe(self)`.
- [`lowering/undeclared-dependency/undeclared_items_chosen_by_scope.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_items_chosen_by_scope.rs):
  an import without a name, one inside the function, and an inner provider whose function two
  provider traits declare; `[CGP-E030]` and `[CGP-E031]` for the trait in scope. With neither in
  scope, the first consumer trait is named (`usability`). Only a trait with a name in scope has a
  help.
- [`lowering/undeclared-dependency/undeclared_trait_renamed_import.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_trait_renamed_import.rs):
  a trait imported as `Counted`, by which name the `[CGP-E030]` writes it.
- [`lowering/undeclared-dependency/undeclared_items_under_imported_names.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_items_under_imported_names.rs):
  names from a `use … as` and from globs, for a trait, an inner provider's trait, and an abstract
  type; `[CGP-E030]`, `[CGP-E031]`, and `[CGP-E035]`, each with the module's name.
- [`lowering/undeclared-dependency/undeclared_trait_imported_inside_function.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_trait_imported_inside_function.rs):
  a `#[cgp_fn]` inside a function that imports the trait under another name; the `[CGP-E030]` has
  the declared name, and no help.
- [`lowering/undeclared-dependency/undeclared_trait_reexported_name.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_trait_reexported_name.rs):
  a trait that another crate makes public under a new name alone; the `[CGP-E030]` has that name,
  also where the module does not import the trait, and has a help only where it does.
- [`lowering/undeclared-dependency/undeclared_trait_two_public_names.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_trait_two_public_names.rs):
  a trait that another crate makes public under two names, of which the help writes the one that the
  program imports.
- [`lowering/undeclared-dependency/undeclared_trait_default_parameter.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_trait_default_parameter.rs):
  blanket traits whose parameters have defaults; the help leaves out a last argument that equals
  one.
- [`lowering/undeclared-dependency/undeclared_trait_bounded_on_another_type.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_trait_bounded_on_another_type.rs):
  a trait called on the context while `where Friend: CanGreet` bounds a parameter by it;
  `[CGP-E030]`.
- [`lowering/undeclared-dependency/undeclared_trait_bounded_in_providers.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_trait_bounded_in_providers.rs):
  the same in providers, by a method and by a path, and for a trait with a parameter; `[CGP-E030]`.
- [`lowering/undeclared-dependency/undeclared_items_under_renamed_macros.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_items_under_renamed_macros.rs):
  `cgp_fn` and `cgp_impl` imported under other names; an undeclared item of each kind gets its code.
- [`lowering/undeclared-dependency/undeclared_calls_under_more_renamed_macros.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_calls_under_more_renamed_macros.rs):
  `cgp_module`, and `cgp_impl` over a provider that names its context, under other names;
  `[CGP-E030]`.
- [`lowering/undeclared-dependency/undeclared_lifetime_trait.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_lifetime_trait.rs):
  a consumer trait with a lifetime parameter, whose `[CGP-E030]` has no help.
- [`lowering/undeclared-dependency/undeclared_const_generic_trait.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_const_generic_trait.rs):
  a trait with a const parameter, whose `[CGP-E030]` has no help.
- [`lowering/undeclared-dependency/undeclared_trait_called_by_path.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_trait_called_by_path.rs):
  `Self::method(self, …)` in a `#[cgp_fn]` body, whose help has the type of the argument, and
  arguments that the help leaves to the reader, such as a parameter of the function.
- [`lowering/undeclared-dependency/undeclared_trait_called_by_its_own_path.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_trait_called_by_its_own_path.rs):
  `CanGreet::greet(self)` in a `#[cgp_fn]`, and `<Self as CanShow<u8>>::show(self, 1)` in a
  provider, which keep `rustc`'s `E0277` on `__Context__` (`local`).
- [`lowering/undeclared-dependency/undeclared_trait_passed_as_function.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_trait_passed_as_function.rs):
  an undeclared trait's function and an inner provider's passed as values, as in
  `.map_err(Self::raise_error)`; `[CGP-E030]`, whose help leaves the source type for the reader, and
  `[CGP-E031]`.
- [`lowering/undeclared-dependency/undeclared_function_values.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_function_values.rs):
  functions bound to a variable, passed on in a closure, and written beside a call by one macro;
  `[CGP-E030]`, and `[CGP-E031]` for an inner provider.
- [`lowering/undeclared-dependency/undeclared_trait_constant.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_trait_constant.rs):
  the constants of an undeclared trait and of an inner provider, which keep `rustc`'s `E0599`
  (`local`).
- [`lowering/undeclared-dependency/undeclared_calls_outside_impls.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_calls_outside_impls.rs):
  undeclared calls in a component's default method and in a generic function, left as `rustc` wrote
  them (`local`).
- [`lowering/undeclared-dependency/undeclared_calls_in_nested_fn.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_calls_in_nested_fn.rs):
  calls on the parameters of functions inside a provider's method, which keep `rustc`'s `E0599`s;
  for a provider's function, it suggests the consumer trait (`local`).
- [`lowering/undeclared-dependency/undeclared_calls_in_nested_fn_with_context_name.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_calls_in_nested_fn_with_context_name.rs):
  the same where the parameter has the name of the provider's context; `[CGP-E129]` for a method,
  and `rustc`'s `E0599` for a call by path.
- [`lowering/undeclared-dependency/undeclared_calls_by_one_macro.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_calls_by_one_macro.rs):
  two calls that one `macro_rules!` macro writes at one place, on the context and on another
  parameter; `[CGP-E030]` for the first alone, in either order.
- [`lowering/undeclared-dependency/undeclared_method_of_plain_trait.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_method_of_plain_trait.rs):
  methods of ordinary traits, such as `to_string` and `Self::default()`, called on the context
  without a declaration; `rustc`'s `E0599`s stay (`local`).
- [`lowering/undeclared-dependency/undeclared_uses_trait_explicit_context.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_uses_trait_explicit_context.rs):
  a `#[cgp_impl]` in the explicit-context form, `impl<Context> Greeter for Context`; `[CGP-E030]`.
- [`lowering/undeclared-dependency/undeclared_calls_in_plain_impls.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_calls_in_plain_impls.rs):
  the same calls in hand-written impls and a `#[cgp_new_provider]`, which keep `rustc`'s headline.
- [`lowering/undeclared-dependency/provider_for_concrete_context_calls_unwired.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/provider_for_concrete_context_calls_unwired.rs):
  a provider for a concrete context calling a trait its context does not wire, which is not an
  undeclared dependency and resolves to the missing wiring.
- [`lowering/undeclared-dependency/raise_error_in_cgp_fn.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/raise_error_in_cgp_fn.rs):
  `Self::raise_error("failed")` in a `#[cgp_fn]` body; the help names `SourceError` to replace.
- [`lowering/undeclared-dependency/raise_error_written_source.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/raise_error_written_source.rs):
  `Self::raise_error(LoadError)` in a provider; the help writes `CanRaiseError<LoadError>`.
- [`lowering/undeclared-dependency/raise_generic_missing_bound.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/raise_generic_missing_bound.rs):
  `Self::raise_error("failed".to_owned())` in a provider, an argument that types as `String`
  through `ToOwned`, so the help writes `CanRaiseError<String>`.
- [`lowering/undeclared-dependency/untyped_raise_without_source.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/untyped_raise_without_source.rs):
  an untyped `.raise_error()` whose source type no `#[handle_error]` list names, in a `#[cgp_fn]`
  function and in a `#[cgp_impl]` provider; `[CGP-E081]` in each host, with its caret on the magic
  method's name and a help that names `ParseIntError`.
- [`lowering/undeclared-dependency/untyped_raise_unread_source.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/untyped_raise_unread_source.rs):
  the same on a closure's result, whose type the tool does not read; `[CGP-E081]`, with the source
  written as `E` in the help.
- [`lowering/undeclared-dependency/untyped_raise_chained_calls.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/untyped_raise_chained_calls.rs):
  two untyped raises chained in one body; `[CGP-E081]` at each, whose help names its own call's
  source, `ParseFloatError` for the inner call and `E` for the outer one.
- [`lowering/undeclared-dependency/untyped_raise_in_match.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/untyped_raise_in_match.rs):
  untyped raises in the arms of the program's own `match`; the `[CGP-E081]` names the source of the
  magic method's receiver, `ParseIntError`.
- [`lowering/undeclared-dependency/untyped_raise_and_wrap.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/untyped_raise_and_wrap.rs):
  an untyped `.raise_and_wrap_error()`; the `[CGP-E081]` names that method, with its caret on the
  `.`, and the help types the call.
- [`lowering/undeclared-dependency/untyped_raise_chained_and_wrapped.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/untyped_raise_chained_and_wrapped.rs):
  the same in an arm of the program's own `match`, after another magic method, and in a function
  without a receiver; `[CGP-E081]` at each.
- [`lowering/undeclared-dependency/undeclared_trait_on_non_context_parameter.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_trait_on_non_context_parameter.rs):
  a call on a `value: &Value` parameter, left as `rustc` wrote it because `#[uses]` cannot bound
  `Value`.
- [`lowering/undeclared-dependency/undeclared_consumer_on_other_parameter.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_consumer_on_other_parameter.rs):
  the same for a component's method, in a provider and in a `#[cgp_fn]`; `rustc`'s error stays,
  whose one suggestion writes the bound (`local`).
- [`lowering/undeclared-dependency/higher_order_missing_use_provider.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/higher_order_missing_use_provider.rs):
  a higher-order provider calling its inner provider without `#[use_provider]`; `[CGP-E031]`.
- [`lowering/undeclared-dependency/missing_use_provider_other_component.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/missing_use_provider_other_component.rs):
  the same with an inner provider of another component; `[CGP-E031]`.
- [`lowering/undeclared-dependency/missing_use_provider_generic_component.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/missing_use_provider_generic_component.rs):
  the inner provider of a generic component, whose `[CGP-E031]` help writes the component's
  parameter from the call, `AreaCalculator<Shape>`.
- [`lowering/undeclared-dependency/missing_use_provider_unread_argument.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/missing_use_provider_unread_argument.rs):
  a call whose argument the tool cannot type, so the help names the parameter for the reader to
  replace; and
  [`missing_use_provider_lifetime_component.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/missing_use_provider_lifetime_component.rs),
  a component with a lifetime parameter, whose `[CGP-E031]` has no help.
- [`lowering/undeclared-dependency/missing_use_provider_with_other_arguments_on_one_line.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/missing_use_provider_with_other_arguments_on_one_line.rs):
  two calls of an inner provider on one line, with different arguments; a `[CGP-E031]` for each,
  which only the helps tell apart.
- [`lowering/undeclared-dependency/missing_use_provider_shared_method_name.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/missing_use_provider_shared_method_name.rs):
  two provider traits declaring `area`; the impl's own trait is named, and with neither the impl's
  own, rustc's `E0599` stays.
- [`lowering/undeclared-dependency/missing_use_provider_component_parameter.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/missing_use_provider_component_parameter.rs):
  `Value::describe(value)` on the component's own parameter, which keeps `rustc`'s `E0599` and its
  suggestion of a bound.
- [`lowering/undeclared-dependency/missing_use_provider_value_parameters.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/missing_use_provider_value_parameters.rs):
  the same for a function that is passed on, a parameter inside an argument of the trait, and one of
  a function in a `#[cgp_module]`; `rustc`'s `E0599`s stay.
- [`lowering/undeclared-dependency/missing_use_provider_value_parameter_in_fn.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/missing_use_provider_value_parameter_in_fn.rs):
  the same in a `#[cgp_fn]`, which gets a `[CGP-E031]` with a wrong help (`usability`).
- [`lowering/undeclared-dependency/missing_use_provider_value_parameter_of_provider.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/missing_use_provider_value_parameter_of_provider.rs):
  the same in a provider whose own type names the parameter, `ShowAs<Value>`; a `[CGP-E031]` with a
  wrong help (`usability`).
- [`lowering/undeclared-dependency/missing_use_provider_reexported_names.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/missing_use_provider_reexported_names.rs):
  a provider trait and an argument that another crate makes public under new names alone; the
  `[CGP-E031]` writes both by the names that the program imports.
- [`lowering/undeclared-dependency/missing_use_provider_in_cgp_fn.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/missing_use_provider_in_cgp_fn.rs):
  an inner provider of a `#[cgp_fn]`; `[CGP-E031]`, without a help for a generic component.
- [`lowering/undeclared-dependency/missing_use_provider_explicit_context.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/missing_use_provider_explicit_context.rs):
  a higher-order provider in the explicit-context form; `[CGP-E031]`, and `[CGP-E030]` for a call
  through the context's own name.
- [`lowering/undeclared-dependency/missing_use_provider_several_parameters.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/missing_use_provider_several_parameters.rs):
  a component with two parameters, of which the help writes those that the call fixes.
- [`lowering/undeclared-dependency/missing_use_provider_concrete_qualifier.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/missing_use_provider_concrete_qualifier.rs):
  a provider called by its own path without the requirement it has, left as rustc's `E0277`.
- [`lowering/undeclared-dependency/self_error_without_bound.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/self_error_without_bound.rs):
  `Self::Error` in a provider body; `[CGP-E035]` from the `E0220`.
- [`lowering/undeclared-dependency/self_error_in_cgp_fn.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/self_error_in_cgp_fn.rs):
  `Self::Error` in a `#[cgp_fn]` body, where the `E0220` names `Self`; `[CGP-E035]`.
- [`lowering/undeclared-dependency/self_error_in_component.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/self_error_in_component.rs):
  `Self::Error` in a component's method signature; `[CGP-E035]`.
- [`lowering/undeclared-dependency/self_error_in_other_definitions.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/self_error_in_other_definitions.rs):
  `Self::Error` in a `#[cgp_fn]` signature, a getter trait, a component's default method, and a
  `#[cgp_module]`; one `[CGP-E035]` for each definition.
- [`lowering/undeclared-dependency/self_error_in_two_providers.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/self_error_in_two_providers.rs):
  the same type in two providers, which each need the import; one `[CGP-E035]` for each.
- [`lowering/undeclared-dependency/self_error_by_one_macro.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/self_error_by_one_macro.rs):
  two providers that one `macro_rules!` macro writes; one `[CGP-E035]` at the use they share.
- [`lowering/undeclared-dependency/self_error_by_two_macro_calls.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/self_error_by_two_macro_calls.rs):
  two calls of one macro that each write such a provider; one `[CGP-E035]` for both, since the uses
  are at one place in the macro. It shows the first call.
- [`lowering/undeclared-dependency/self_type_reexported_trait.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/self_type_reexported_trait.rs):
  an abstract type whose trait another crate makes public under a new name alone; the `[CGP-E035]`
  writes the name that the program imports.
- [`lowering/undeclared-dependency/self_error_outside_methods.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/self_error_outside_methods.rs):
  `Self::Error` in a provider's associated type and `where` clause; one `[CGP-E035]` for each
  provider.
- [`lowering/undeclared-dependency/self_error_in_other_places.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/self_error_in_other_places.rs):
  the same in a provider's header, a bound on its parameter, a constant, a `#[cgp_fn]`'s `where`
  clause and `#[uses]`, and a component's own clauses; `[CGP-E035]`.
- [`lowering/undeclared-dependency/self_error_in_nested_definitions.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/self_error_in_nested_definitions.rs):
  providers and a `#[cgp_fn]` inside the method of another provider; a `[CGP-E035]` for each
  definition, and `rustc`'s `E0425` for an outer provider that writes the bare name (`local`).
- [`lowering/undeclared-dependency/self_error_in_module_types.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/self_error_in_module_types.rs):
  `Self::Error` in a struct and a type alias of a `#[cgp_module]`; `rustc`'s `E0223` and `E0433`
  stay (`local`).
- [`lowering/undeclared-dependency/self_error_explicit_context.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/self_error_explicit_context.rs):
  `Self::Error` in a provider in the explicit-context form, whose `E0220` names `Context` and stays
  (`local`).
- [`lowering/undeclared-dependency/self_type_without_abstract_type.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/self_type_without_abstract_type.rs):
  a type that no trait declares, and one that a plain trait declares; both `E0220`s stay
  (`local`).
- [`lowering/undeclared-dependency/self_error_used_twice.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/self_error_used_twice.rs):
  two uses in one provider, reported once.
- [`lowering/undeclared-dependency/two_abstract_types_in_one_impl.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/two_abstract_types_in_one_impl.rs):
  two abstract types in one provider, which need two imports; one `[CGP-E035]` for each.
- [`lowering/undeclared-dependency/self_error_two_traits.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/self_error_two_traits.rs):
  a crate declaring its own `HasErrorType` beside CGP's, so the `E0220` is left as `rustc` wrote it
  (`local`).
- [`lowering/undeclared-dependency/abstract_type_of_other_parameter.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/abstract_type_of_other_parameter.rs)
  and
  [`lowering/undeclared-dependency/abstract_type_with_parameter.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/abstract_type_with_parameter.rs):
  a type sought on an inner provider rather than the context, and one only a trait with a
  parameter of its own declares; both `E0220`s are left as `rustc` wrote them, since `#[use_type]`
  cannot import either.
- [`lowering/undeclared-dependency/error_alias_in_cgp_fn.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/error_alias_in_cgp_fn.rs)
  and
  [`lowering/undeclared-dependency/error_alias_in_provider_body.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/error_alias_in_provider_body.rs):
  a bare `Error` that no requirement explains, whose `E0425` and its `std::error::Error` import
  suggestion are left as `rustc` wrote them (`local`).
- [`lowering/undeclared-dependency/error_alias_without_use_type.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/error_alias_without_use_type.rs):
  a bare `Error` in a provider of a component that imports the type; the `E0425` becomes
  `[CGP-E035]` and the requirement's `E0277`s are dropped.
- [`lowering/undeclared-dependency/error_alias_used_twice.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/error_alias_used_twice.rs):
  the same with `Error` written twice in the provider and once in a function outside it; the
  provider's first `E0425` becomes `[CGP-E035]`, its second is dropped, and the outside one is
  left as `rustc` wrote it.
- [`lowering/undeclared-dependency/use_type_component_self_error.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/use_type_component_self_error.rs):
  the same with `Self::Error`, where the `E0220` becomes `[CGP-E035]`.
- [`lowering/undeclared-dependency/error_alias_beside_self_error.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/error_alias_beside_self_error.rs):
  the same with both `Error` and `Self::Error` in the provider; the `E0220` becomes `[CGP-E035]`,
  and the `E0425` is dropped.
- [`lowering/undeclared-dependency/error_alias_beside_self_error_in_other_definitions.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/error_alias_beside_self_error_in_other_definitions.rs):
  both forms in a `#[cgp_fn]`, a provider's method, header, and `where` clause, a component, and a
  getter trait; one `[CGP-E035]` for each definition.
- [`lowering/undeclared-dependency/error_alias_beside_self_error_in_module.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/error_alias_beside_self_error_in_module.rs):
  both forms in a `#[cgp_module]`; one `[CGP-E035]` for its functions, and `rustc`'s `E0425` for a
  struct (`local`).
- [`lowering/undeclared-dependency/error_names_that_the_import_leaves.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/error_names_that_the_import_leaves.rs):
  names beside a `Self::Error` that its import does not fix, such as `Error<u8>` and `self::Error`,
  and bare ones in other definitions; `rustc`'s errors stay (`local`).
- [`lowering/undeclared-dependency/error_alias_beside_undeclared_type.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/error_alias_beside_undeclared_type.rs):
  a bare `Error` beside a type that nothing declares; the first becomes `[CGP-E035]`, and the
  second's `E0425` is left as `rustc` wrote it.
- [`lowering/undeclared-dependency/error_alias_near_names_in_required_type.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/error_alias_near_names_in_required_type.rs):
  providers of a component that requires the type, beside `Error<u8>`, a nested function's `Error`,
  and an inner provider's; `[CGP-E035]` at each bare use, `[CGP-E036]` for a provider without one,
  and `rustc`'s errors on the other names (`local`).
- [`lowering/undeclared-dependency/abstract_type_used_by_one_provider.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/abstract_type_used_by_one_provider.rs):
  two providers of a component that requires `HasErrorType`, of which one writes `Self::Error`; that
  one gets `[CGP-E035]`, and the other `[CGP-E036]`.
- [`lowering/undeclared-dependency/supertrait_missing_uses.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/supertrait_missing_uses.rs):
  a provider omitting the `HasName` a component's `#[extend]` requires; `[CGP-E036]`.
- [`lowering/undeclared-dependency/supertrait_beside_declared_one.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/supertrait_beside_declared_one.rs):
  a component requiring `HasName` and `HasAge`, of which the provider declares `HasName`; the
  `[CGP-E036]` names `HasAge` alone.
- [`lowering/undeclared-dependency/supertrait_missing_uses_several.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_several.rs):
  a component with three requirements, all of them undeclared; one `[CGP-E036]` lists them, without
  an abstract type that a `[CGP-E035]` reports.
- [`lowering/undeclared-dependency/supertrait_missing_uses_order.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_order.rs):
  requirements in a `where` clause, as a supertrait, and in `#[extend]`, listed in that order; one
  that a component writes in all three places is listed once.
- [`lowering/undeclared-dependency/supertrait_missing_uses_explicit_context.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_explicit_context.rs):
  a provider in the explicit-context form, whose `E0277` on `Context` stays (`local`).
- [`lowering/undeclared-dependency/supertrait_missing_uses_plain_provider.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_plain_provider.rs):
  providers written with `#[cgp_new_provider]`; one that names its context `__Context__` gets a
  `[CGP-E036]`, whose help that attribute does not take (`usability`).
- [`lowering/undeclared-dependency/supertrait_missing_uses_by_one_macro.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_by_one_macro.rs):
  two providers that one `macro_rules!` macro writes; the `[CGP-E036]` names the first alone
  (`local`).
- [`lowering/undeclared-dependency/supertrait_missing_uses_by_two_macro_calls.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_by_two_macro_calls.rs):
  two calls of one macro that each write such a provider; the `[CGP-E036]` names the first alone,
  at its call (`usability`).
- [`lowering/undeclared-dependency/supertrait_missing_uses_reexported_names.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_reexported_names.rs):
  a component of another crate, whose required traits and provider trait are public under new names
  alone; the `[CGP-E036]` writes each by its public name.
- [`lowering/undeclared-dependency/undeclared_requirements_under_imported_names.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_requirements_under_imported_names.rs):
  a provider and its component's requirements, in modules that import the traits under other names;
  `[CGP-E036]`, and `[CGP-E035]` for a bare type, with those names.
- [`lowering/undeclared-dependency/supertrait_missing_uses_beside_other_bound.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_beside_other_bound.rs):
  providers whose associated type needs `HasName` of the context; the error stays, alone and beside
  a `[CGP-E036]` on another trait (`local`).
- [`lowering/undeclared-dependency/supertrait_missing_uses_beside_near_bounds.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_beside_near_bounds.rs):
  a requirement beside a bound by the same trait with another argument, by another trait of the same
  name, by a trait behind it, and by its supertrait; the `[CGP-E036]` explains the last alone
  (`local`).
- [`lowering/undeclared-dependency/supertrait_missing_uses_in_body.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_in_body.rs):
  a type in a method's body that needs the undeclared requirement too; one `[CGP-E036]`.
- [`lowering/undeclared-dependency/supertrait_missing_uses_in_nested_definitions.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_in_nested_definitions.rs):
  a provider and a `#[cgp_fn]` inside the body of another provider; a `[CGP-E036]` for each
  provider, and `rustc`'s `E0277` for the function (`local`).
- [`lowering/undeclared-dependency/supertrait_missing_uses_with_equality.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_with_equality.rs):
  a component that fixes the context's error type; the `[CGP-E036]` leaves the equality out, and its
  `E0271` stays (`usability`).
- [`lowering/undeclared-dependency/supertrait_missing_uses_lifetime_component.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_lifetime_component.rs):
  the same for a component with a lifetime parameter; `[CGP-E036]`.
- [`lowering/undeclared-dependency/supertrait_missing_uses_generic.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_generic.rs):
  the requirement is a generic trait, written `TagFor<u32>` in the header and the help.
- [`lowering/undeclared-dependency/supertrait_missing_uses_own_names.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_own_names.rs):
  a requirement and a provider with arguments of other modules, written by their own names.
- [`lowering/undeclared-dependency/supertrait_missing_uses_lifetimes.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_lifetimes.rs):
  a requirement with a lifetime, written as the provider names it, and one over every lifetime,
  written with its `for<'b>`; `[CGP-E036]` for each.
- [`lowering/undeclared-dependency/supertrait_missing_uses_beside_every_lifetime.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_beside_every_lifetime.rs):
  a requirement over every lifetime beside another one; one `[CGP-E036]` lists both.
- [`lowering/undeclared-dependency/supertrait_missing_uses_every_lifetime_shapes.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_every_lifetime_shapes.rs):
  the same over a reference and over two lifetimes, and for one that the component writes twice;
  `[CGP-E036]`.
- [`lowering/undeclared-dependency/supertrait_missing_uses_over_other_lifetimes.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_over_other_lifetimes.rs):
  providers that need the trait of such a requirement for `'static`, for a lifetime of their own,
  and under another name of the lifetime; one `[CGP-E036]` for each.
- [`lowering/undeclared-dependency/supertrait_missing_uses_over_elided_lifetimes.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_over_elided_lifetimes.rs):
  the same for a lifetime without a name, which `rustc` writes as `TagFor<&str>`; one `[CGP-E036]`
  for each provider.
- [`lowering/undeclared-dependency/supertrait_missing_uses_beside_inner_lifetimes.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_beside_inner_lifetimes.rs):
  a bound over a function type that uses its own lifetime in the place of the requirement's;
  `rustc`'s error on it stays (`local`).
- [`lowering/undeclared-dependency/supertrait_missing_uses_beside_own_binder.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_beside_own_binder.rs):
  types that need a trait over every lifetime, `for<'c>`, in providers that call their own lifetime
  `'c`; `rustc`'s errors on them stay beside the `[CGP-E036]`s (`local`).
- [`lowering/undeclared-dependency/supertrait_missing_uses_under_shared_lifetime_name.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_under_shared_lifetime_name.rs):
  a provider whose lifetime has the name of the one in the requirement's `for<'b>`; the
  `[CGP-E036]` writes both alike, without a help (`local`).
- [`lowering/undeclared-dependency/supertrait_missing_uses_beside_near_lifetimes.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_beside_near_lifetimes.rs):
  requirements beside bounds that need more lifetimes than the declaration gives, a requirement on
  `&Self`, and a `#[cgp_fn]`; `rustc`'s errors on these stay (`local`).
- [`lowering/undeclared-dependency/supertrait_missing_uses_beside_types_over_lifetimes.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_beside_types_over_lifetimes.rs):
  a type of a trait that is required over every lifetime; `rustc`'s error on the type stays beside
  each `[CGP-E036]` (`local`).
- [`lowering/undeclared-dependency/supertrait_missing_uses_with_reference_lifetimes.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_with_reference_lifetimes.rs):
  requirements over references, trait objects, and functions; the `[CGP-E036]` writes each lifetime
  that has a name.
- [`lowering/undeclared-dependency/supertrait_missing_uses_under_anonymous_lifetime.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_under_anonymous_lifetime.rs):
  a requirement over a lifetime that the provider leaves as `'_`; the `[CGP-E036]` has no help.
- [`lowering/undeclared-dependency/supertrait_missing_uses_of_two_same_names.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_of_two_same_names.rs):
  two traits and two types of one name; the `[CGP-E036]` lists all four, without their modules and
  without a help (`usability`).
- [`lowering/undeclared-dependency/supertrait_missing_uses_of_callable.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_of_callable.rs):
  a requirement for `Fn(&u8) -> u8`, which the `[CGP-E036]` writes as `Fn<(&u8,)>`, without a help
  (`local`).
- [`lowering/undeclared-dependency/supertrait_missing_uses_beside_qualified_type.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_beside_qualified_type.rs):
  a provider that writes `<Self as HasErrorType>::Error` without the import; one `[CGP-E036]`.
- [`lowering/undeclared-dependency/supertrait_missing_uses_beside_ill_formed_types.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_beside_ill_formed_types.rs):
  such types in arguments, results, and a body, and one from a trait behind the required one;
  `[CGP-E036]`, and `[CGP-E035]` beside a `Self::Error`.
- [`lowering/undeclared-dependency/supertrait_missing_uses_beside_near_ill_formed_types.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_beside_near_ill_formed_types.rs):
  the same beside a type of another trait of the same name, a method with a bound of its own, and a
  type with a second fault; `rustc`'s errors on these three stay (`local`).
- [`lowering/undeclared-dependency/supertrait_missing_uses_beside_mismatches.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_beside_mismatches.rs):
  such a type in an `async` method and in an associated type; an `E0271` for the same cause stays
  beside each `[CGP-E036]` (`local`).
- [`lowering/undeclared-dependency/supertrait_missing_uses_over_associated_type.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_over_associated_type.rs):
  providers whose header gives the component an associated type; `rustc`'s error is on the type
  behind it, and the `[CGP-E036]` writes the requirement as the header does.
- [`lowering/undeclared-dependency/supertrait_missing_uses_of_standard_traits.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_of_standard_traits.rs):
  requirements for `Send`, `Iterator`, and `Display`, whose errors have messages of their own;
  `rustc`'s `E0277`s stay (`local`).
- [`lowering/undeclared-dependency/supertrait_missing_uses_self_argument.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_self_argument.rs):
  the requirement's argument is the context, written `CanCompareWith<Self>` rather than with the
  generated `__Context__`.
- [`lowering/undeclared-dependency/supertrait_missing_uses_beside_body_error.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_beside_body_error.rs):
  an unrelated error in the provider's body stays beside the `[CGP-E036]`.
- [`lowering/undeclared-dependency/requirement_on_component_parameter.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/requirement_on_component_parameter.rs):
  a component requiring `HasName` of the context and `T: Display` of its parameter; the
  `[CGP-E036]` names `HasName` alone, and the `T: Display` error stays as `rustc` wrote it.
- [`lowering/undeclared-dependency/unmet_bound_on_generated_context.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/unmet_bound_on_generated_context.rs):
  a `#[cgp_fn]` and a component whose signatures need a bound on the context, which are no
  provider's requirement; `rustc`'s `E0277`s stay (`local`).
- [`lowering/undeclared-dependency/use_default_getter_context.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/use_default_getter_context.rs):
  a `#[cgp_impl(UseDefault)]` provider omitting a `#[cgp_getter]` requirement; `[CGP-E036]` names
  `UseDefault`.
- [`lowering/undeclared-dependency/cgp_builder_body_out_of_order.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/cgp_builder_body_out_of_order.rs):
  a composite body that calls `build_database` before the `build_config` its chain starts with;
  `[CGP-E072]`.
- [`lowering/undeclared-dependency/cgp_builder_body_skips_a_step.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/cgp_builder_body_skips_a_step.rs):
  a three-step chain whose body calls `build_cache` on the output of `build_config`; `[CGP-E072]`
  names `build_database`, the step it skips.
- [`lowering/undeclared-dependency/cgp_builder_body_undeclared_step.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/cgp_builder_body_undeclared_step.rs):
  a body that calls `build_database` outside its chain; rustc's `E0599` and its help stay.
- [`lowering/undeclared-dependency/cgp_builder_where_bound_called_on_self.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/cgp_builder_where_bound_called_on_self.rs):
  a body that calls on `self` the method of a trait its `where` clause bounds an output by; the
  trait is not a step, so rustc's `E0599` stays without its help.
- [`lowering/undeclared-dependency/cgp_builder_steps_called_in_other_forms.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/cgp_builder_steps_called_in_other_forms.rs):
  a step called too early by a path and in a closure, and one passed as a value; `[CGP-E072]` for
  each.
- [`lowering/undeclared-dependency/cgp_builder_body_repeats_a_step.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/cgp_builder_body_repeats_a_step.rs):
  a body that calls the chain's first step twice; `[CGP-E072]` removes the second call.
- [`lowering/undeclared-dependency/cgp_builder_body_repeats_later_steps.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/cgp_builder_body_repeats_later_steps.rs):
  bodies that repeat the second step, the last one, and the first one after another step;
  `[CGP-E072]` for each.
- [`lowering/undeclared-dependency/cgp_builder_unnamed_outputs.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/cgp_builder_unnamed_outputs.rs):
  chains that leave their outputs unnamed; the `[CGP-E072]` shows the macro's name, such as
  `__Chain0Step0__` (`local`).
- [`lowering/undeclared-dependency/cgp_builder_body_with_two_chains.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/cgp_builder_body_with_two_chains.rs):
  a body with two chains; each `[CGP-E072]` follows the chains from the type that the call is on.
- [`lowering/undeclared-dependency/cgp_builder_body_in_second_chain.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/cgp_builder_body_in_second_chain.rs):
  a step called too early in the second of two chains that both declare it; `[CGP-E072]` names the
  step of the second.
- [`lowering/undeclared-dependency/cgp_builder_steps_outside_their_chain.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/cgp_builder_steps_outside_their_chain.rs):
  steps called within another chain, after its end, on a parameter in no chain, and through the
  type of an output; rustc's `E0599` stays (`local`).
- [`lowering/undeclared-dependency/cgp_builder_of_composites_out_of_order.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/cgp_builder_of_composites_out_of_order.rs):
  chains that hold another composite; `[CGP-E072]` names it as any other step.
- [`lowering/undeclared-dependency/cgp_builder_under_renamed_macro.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/cgp_builder_under_renamed_macro.rs):
  the macro under a renamed import; `[CGP-E072]`.
- [`lowering/undeclared-dependency/cgp_builder_steps_by_one_macro.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/cgp_builder_steps_by_one_macro.rs):
  one macro that calls a step in two composites; the `[CGP-E072]` of the first names a step of the
  second (`usability`).
- [`lowering/undeclared-dependency/cgp_builder_where_bounds_name_outputs.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/cgp_builder_where_bounds_name_outputs.rs):
  composites whose own `where` clauses name the chain's outputs; `[CGP-E072]` names the step of the
  chain.
- [`lowering/undeclared-dependency/cgp_builder_where_bound_gives_self.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/cgp_builder_where_bound_gives_self.rs):
  a repeated first step beside a `where` clause of the composite's own that names `Self` as a step's
  output; `[CGP-E072]` says that the step has run.
- [`lowering/undeclared-dependency/cgp_builder_two_steps_of_one_name.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/cgp_builder_two_steps_of_one_name.rs):
  two steps of one method name, of which the chain declares one; `[CGP-E072]`.
- [`lowering/undeclared-dependency/cgp_builder_steps_in_other_functions.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/cgp_builder_steps_in_other_functions.rs):
  a step called on a type parameter of a nested function and of a free function, which keep rustc's
  `E0599` and its suggestion of a bound.
- [`lowering/undeclared-dependency/cgp_builder_steps_with_more_parts.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/cgp_builder_steps_with_more_parts.rs):
  an `async` composite, and steps that can fail or that take a type; `[CGP-E072]`.
- [`lowering/undeclared-dependency/cgp_builder_out_of_order_called.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/cgp_builder_out_of_order_called.rs):
  a composite out of order that the program calls; `[CGP-E072]` alone.
- [`lowering/undeclared-dependency/hand_written_composite_out_of_order.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/hand_written_composite_out_of_order.rs):
  a hand-written impl in a composite's shape that calls its steps out of order; rustc's `E0599`
  stays.

## Related

- [`#[uses]`](../../reference/attributes/uses.md),
  [`#[use_provider]`](../../reference/attributes/use_provider.md), and
  [`#[use_type]`](../../reference/attributes/use_type.md): the declarations each shape omits.
- [`#[cgp_fn]`](../../reference/macros/cgp_fn.md) and
  [`#[cgp_impl]`](../../reference/macros/cgp_impl.md): the macros whose generated context the
  errors name.
- [`#[handle_error]`](../../reference/attributes/handle_error.md): the attribute whose list declares
  the source type of an untyped `.raise_error()`.
- [Impl-side dependencies](../../concepts/impl-side-dependencies.md): why a dependency is a bound on
  the generated impl rather than on the trait.
- [Wrong component half](wrong-component-half.md): the sibling class, where a dependency is declared
  but names the wrong half of a component (a provider trait in `#[uses]`, say).
- [Unsatisfied dependency (hidden)](../hidden/unsatisfied-dependency.md): the contrasting class,
  where a *declared* dependency is unmet by the context's wiring, and the fix is in the wiring, not
  in the definition.
- [`E0599`](../error_codes/e0599.md), [`E0220`](../error_codes/e0220.md),
  [`E0425`](../error_codes/e0425.md), and [`E0277`](../error_codes/e0277.md): the Rust error codes
  this class is reported under.
- [Debugging CGP compile errors](../../guides/debugging.md#grep-for-the-suspected-line):
  the grep that recognizes the class by its `__Context__` headline.
