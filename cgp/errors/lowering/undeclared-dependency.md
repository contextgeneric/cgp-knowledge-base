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

`describe` calls `get_count`, a method of the `#[cgp_fn]` trait `GetCount`, but `#[uses]` lists
only `GetName`. The same mistake arises for a consumer trait called in a `#[cgp_impl]` body, for an
associated function called on `Self` (`Self::raise_error(…)` needs `CanRaiseError`), and for a
generic trait, whose declaration must also give the arguments the call uses
(`#[uses(CanFormatPair<(u32, u64)>)]`). A provider for one concrete context, as
`impl Greeter for Person`, is no case of this class. A trait that its body calls and `Person` does
not wire is missing in the wiring of `Person`, and `#[uses]` would not add it
([`provider_for_concrete_context_calls_unwired`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/provider_for_concrete_context_calls_unwired.rs)).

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

- **An undeclared trait:** an `E0599`. A method call reads "the method `get_count` exists for
  reference `&__Context__`, but its trait bounds were not satisfied", with a note listing the
  `HasField<Symbol<…>>` bounds of the called trait's blanket impl, which suggest a missing field.
  Its `help:` offers to "restrict type parameter `__Context__`" by splicing `: GetCount` after the
  `#[cgp_fn]` attribute. An associated-function call reads "no associated function or constant
  named `raise_error` found for type parameter `__Context__`", with the same spliced suggestion,
  written with `/* SourceError */` placeholders. For a generic trait, stable `rustc` also labels
  the call an associated function and suggests rewriting it as `__Context__::format_pair(…)`.
- **An unimported inner provider:** an `E0599` "no associated function or constant named `area`
  found for type parameter `InnerCalculator`", whose `help:` offers to restrict the parameter by
  `AreaCalculator</* __Context__ */>`, naming the generated context, or by the consumer trait
  `CanCalculateArea`, the wrong half of the component.
- **An unimported abstract type:** `Self::Error` gives one
  [`E0220`](../rust-codes.md#associated-types-that-do-not-resolve), "associated type `Error` not
  found for `__Context__`" in a `#[cgp_impl]` (or "for `Self`" in a `#[cgp_fn]`), with no help. A
  bare `Error` gives an `E0425`, "cannot find type `Error` in this scope", whose `help:` offers to
  import `std::error::Error`, `std::fmt::Error`, `std::io::Error`, and other types named `Error`.
  When the component itself imports the type, its `#[use_type(HasErrorType.Error)]` requires
  `HasErrorType` of every context, so the provider also fails that requirement and stable adds four
  `E0277` blocks on `__Context__`: two on `HasErrorType`, "required by a bound in `Loader`", and
  two on the `DelegateComponent<ErrorTypeProviderComponent>` and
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
[cargo-cgp error-code catalog](../../../cargo-cgp/error-code.md):

- **`[CGP-E030]`** for an undeclared trait, with the trait written with the arguments the call
  uses: ``the trait `CanFormatPair<(u32, u64)>` is used but not declared as a dependency``
  ([`undeclared_generic_trait`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_generic_trait.rs)),
  and ``help: declare it as a dependency with `#[uses(CanFormatPair<(u32, u64)>)]` ``. The
  arguments are read from the written argument types or the declared types of the parameters
  passed. An argument it cannot read stays as the trait's own parameter, and the help says to
  replace it: "with the type the call uses in place of `SourceError`". The headline then names the
  trait alone. Each of these messages writes a trait by the name that the module imports it by.
  Without that name in scope at the definition, there is no help.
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
- **`[CGP-E036]`** for an undeclared requirement, reported once per provider in place of every
  error that the declaration satisfies, also those on a type that needs it, with the caret on the
  macro's call site, and the context written as `Self` in any requirement that names it:
  ``the provider trait `Greeter` requires `HasName` of the context, but the provider `GreetHello` does not declare it``,
  and ``help: declare it as a dependency with `#[uses(HasName)]` ``, or
  `#[use_type(HasErrorType.Error)]` for an abstract-type component. The help is left out when one
  of the requirements cannot be declared in the form that the message has. A requirement of the
  component on its own parameter, as `T: Display`, is none of the context, so its error stays as
  `rustc` wrote it
  ([`requirement_on_component_parameter`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/requirement_on_component_parameter.rs)).
- **`[CGP-E072]`** for a composite step called out of order, with the caret on the call. For a step
  called too early, the header names the step, its input in the chain, and the step that produces
  that input. The help names the producing step:
  ``help: call `build_config` first, as the chain declares``. For a step that the body calls again,
  the header says that the chain has run it, and the help removes the call:
  ``help: remove this call of `build_config` ``. The impl's `where` clauses give the chain, since
  `#[use_builder]` lowers to them. A chain that leaves an output unnamed shows the macro's name for
  it, as `__Chain0Step0__`.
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
chain does not declare its order. A call in the default method of a component keeps it too
([`undeclared_calls_outside_impls`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_calls_outside_impls.rs)),
and so does a method of an ordinary trait, such as `to_string`
([`undeclared_method_of_plain_trait`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_method_of_plain_trait.rs)).
The other shapes the tool does not fully reshape are gaps, listed under [Notes for
tooling](#notes-for-tooling).

## Resolving it

Declare the dependency on the definition that uses it, with the attribute for its kind:

- **A trait:** add it to `#[uses(…)]`, with the arguments the call uses for a generic trait, as in
  `#[uses(GetName, GetCount)]` or `#[uses(CanRaiseError<String>)]`. For an untyped
  `.raise_error()` in a `#[handle_error]` body, list the source type in the attribute, as in
  `#[handle_error(ParseIntError)]`, or name it in a turbofish. Another method of the provider's
  own component is no dependency. Call it [through the
  provider](../../reference/macros/cgp_impl.md#self-and-self), as
  `<RunAll as Runner<Self>>::start(self)`. A `#[uses(CanRun)]` would ask the context for this
  provider again, which is a [cycle](../wiring/wiring-cycle.md).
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
- **An abstract type that `#[use_type]` cannot import:** a type that is sought on an inner provider
  ([`abstract_type_of_other_parameter`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/abstract_type_of_other_parameter.rs)),
  or that only a trait with a parameter of its own declares
  ([`abstract_type_with_parameter`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/abstract_type_with_parameter.rs)),
  keeps rustc's `E0220`.
- **A trait with a lifetime or const parameter:** the `[CGP-E030]` and `[CGP-E031]` helps write
  only type arguments, so the header stands without one.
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
