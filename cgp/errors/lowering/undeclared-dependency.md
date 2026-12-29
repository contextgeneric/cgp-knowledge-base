# Undeclared dependency

A `#[cgp_fn]`, `#[cgp_impl]`, `#[cgp_component]`, or `#[cgp_builder]` definition uses a trait, an
inner provider, or an abstract type that it does not declare. The macros turn the definition into
an impl over a generated context parameter, `__Context__`, and only what the definition declares
becomes a bound on it. They do not see types, so the compiler reports the use, as an error on
`__Context__`.

**A headline or a `help:` that names `__Context__`, with one of the codes below, is the sign of
this class.** The suggestions around it do not work: they add a bound behind the macro's
attribute, as `#[cgp_fn]: GetCount`, or point at a field of the context.

| Error on stable Rust | What lacks its declaration |
| --- | --- |
| `E0599` for a method or a function on `__Context__` | [a trait that the body calls](#a-trait-that-the-body-calls), or [a builder step](#a-builder-step-out-of-order) |
| `E0599` for a function on a parameter of the provider | [an inner provider](#an-inner-provider) |
| `E0220` on `Self::Error`, or `E0425` on a bare `Error` | [an abstract type](#an-abstract-type) |
| `E0277`, `__Context__: HasName`, on the `#[cgp_impl]` attribute | [a requirement of the component](#a-requirement-of-the-component) |
| `E0277`, `__Context__: CanRaiseErrorWithContext<_>` | [the type of a raised error](#the-type-of-a-raised-error) |

A dependency that *is* declared and that a context does not meet is another class:
[an unsatisfied dependency](../hidden/unsatisfied-dependency.md).

## A trait that the body calls

Each trait that a body calls on the context has to stand in
[`#[uses]`](../../reference/attributes/uses.md):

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

The raw error says that the method "exists for reference `&__Context__`, but its trait bounds were
not satisfied". For a `#[cgp_fn]` trait, a note lists its `HasField<Symbol<…>>` bounds, which look
like a missing field. For a generic trait, a `help:` rewrites the call to
`__Context__::format_pair(pair)`. A function on `Self`, as `Self::raise_error(…)`, reads "no
associated function or constant named `raise_error` found for type parameter `__Context__`".

`cargo-cgp` names the trait, with the arguments that the call gives it:

```text
error[E0599]: [CGP-E030] the trait `CanFormatPair<(u32, u64)>` is used but not declared as a dependency
   = help: declare it as a dependency with `#[uses(CanFormatPair<(u32, u64)>)]`
```

An argument that it cannot read stands as the trait's own parameter, as `SourceError`, and the
`help` says to replace it. The `help` is missing for a trait with a lifetime or a constant, for
one that the module does not import, and for the provider's own component.

**Add the trait to `#[uses(…)]`,** as `#[uses(GetName, GetCount)]`. A `where Self: GetCount`
declares it as well.

**Another method of the provider's own component is no dependency.** Call it
[through the provider](../../reference/macros/cgp_impl.md#self-and-self), as
`<RunAll as Runner<Self>>::start(self)`. A `#[uses(CanRun)]` would ask the context for this
provider again, which is a [cycle](../wiring/wiring-cycle.md).

**A provider for one concrete context,** as `impl Greeter for Person`, is no case of this class. A
trait that its body calls and `Person` lacks is missing in the wiring of `Person`, and `#[uses]`
would not add it
([`provider_for_concrete_context_calls_unwired`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/provider_for_concrete_context_calls_unwired.rs)).

## An inner provider

A [higher-order provider](../../concepts/higher-order-providers.md) needs a bound on the parameter
that it calls:

```rust
#[cgp_impl(new ScaledArea<InnerCalculator>)]
impl<InnerCalculator> AreaCalculator {
    fn area(&self, #[implicit] scale_factor: f64) -> f64 {
        InnerCalculator::area(self) * scale_factor * scale_factor // not imported
    }
}
```

The raw error reads "no associated function or constant named `area` found for type parameter
`InnerCalculator`". Its `help:` restricts the parameter by `AreaCalculator</* __Context__ */>`, or
by the consumer trait, which is [the wrong half](wrong-component-half.md).

`cargo-cgp` gives a `[CGP-E031]`,
``the inner provider `InnerCalculator` is used but not imported``, with the import to write. When
several components have the function, and the provider implements none of them, rustc's error
stays.

**Import it with
[`#[use_provider(InnerCalculator: AreaCalculator)]`](../../reference/attributes/use_provider.md),**
which adds the context to the bound. A generic component takes its arguments there, as
`Inner: AreaCalculator<Shape>`.

## An abstract type

An [abstract type](../../concepts/abstract-types.md) belongs to a trait of the context, so its use
needs that trait:

```rust
#[cgp_impl(new ValidateNothing)]
impl Validator {
    fn validate(&self) -> bool {
        let _e: Option<Self::Error> = None; // `HasErrorType.Error` is not imported
        true
    }
}
```

`Self::Error` gives an [`E0220`](../rust-codes.md#associated-types-that-do-not-resolve),
"associated type `Error` not found for `__Context__`", or "for `Self`" in a `#[cgp_fn]`. A bare
`Error` gives an `E0425`, whose `help:` offers `std::error::Error` and other types of that name.

`cargo-cgp` gives a `[CGP-E035]`, ``the abstract type `Error` is used but not imported``, with the
import. A bare `Error` gets it when the component requires the type too, or beside a `Self::Error`
in the same definition. Otherwise rustc's error stays, since the author may mean one of the types
that it lists.

**Import the type with
[`#[use_type(HasErrorType.Error)]`](../../reference/attributes/use_type.md),** and write it bare,
as `Error`.

## A requirement of the component

A component can require a trait of every context, and each provider has to declare it too, also
when its body never uses it:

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

The requirement becomes a `where` clause of the provider trait, which each impl has to meet.
[`#[extend]`](../../reference/attributes/extend.md), a `#[use_type]` on the component, a
supertrait, and a `where Self: HasName` all make one. A
[`#[cgp_impl(UseDefault)]`](../../reference/providers/use_default.md) has to meet it too.

The raw error is `` the trait bound `__Context__: HasName` is not satisfied ``, on the
`#[cgp_impl]` attribute. A note "required by a bound in `Greeter`" points at the requirement,
which is the trait to copy. The bound behind it, `HasField<…>` or
`DelegateComponent<NameGetterComponent>`, looks like a missing field or missing wiring. The error
can come several times. A required `HasErrorType` also gives errors on
`DelegateComponent<ErrorTypeProviderComponent>` and `IsProviderFor<…>`.

`cargo-cgp` gives one error for each provider, in place of all that the declaration clears:

```text
error[E0277]: [CGP-E036] the provider trait `Greeter` requires `HasName` of the context, but the provider `GreetHello` does not declare it
   = help: declare it as a dependency with `#[uses(HasName)]`
```

The `help` is missing when no attribute can take the requirement as the message writes it, as
`TagFor<&K>`, whose lifetime has no name. An `E0271` on the output of an `async` method can stay
beside the message, and goes with the same fix.

**Declare the same trait on the provider:** `#[uses(HasName)]`, or
`#[use_type(HasErrorType.Error)]` for an abstract type. A requirement on the component's own
parameter, as `T: Display`, is a bound on the provider's `T` instead, which rustc suggests.

## The type of a raised error

A `.raise_error()` without a type does not declare what it raises:

```rust
#[cgp_fn]
#[handle_error]
pub fn parse_level(&self, text: &str) -> Result<u32, Error> {
    text.parse::<u32>().raise_error() // `ParseIntError` is not declared
}
```

[`#[handle_error]`](../../reference/attributes/handle_error.md) does not know the type, since only
the compiler infers it. Stable prints two `E0277` for each such call,
`` the trait bound `__Context__: CanRaiseErrorWithContext<_>` is not satisfied ``. One ends at
`DelegateComponent<ErrorRaiserWithContextComponent>`, and the other at `IsProviderFor<…>` with a
list of unrelated providers. A function without a receiver has `CanRaiseError<_>` there.

`cargo-cgp` gives one `[CGP-E081]` for each call, whose `help` has both fixes with the type.

**List the type in the attribute,** as `#[handle_error(ParseIntError)]`, or name it at the call,
as `.raise_error::<ParseIntError>()`. An error that borrows needs a bound for every lifetime, as
`#[uses(for<'a> CanRaiseErrorWithContext<Bad<'a>>)]`.

## A builder step out of order

The body of a [`#[cgp_builder]`](../../reference/macros/cgp_builder.md) can call only the steps of
its [`#[use_builder]`](../../reference/attributes/use_builder.md) chains, in their order:

```rust
#[cgp_builder]
#[use_builder(BuildConfig => WithConfig, BuildDatabase => Built)]
pub fn build_backwards(self) -> Built {
    self.build_database().build_config() // the chain starts with `BuildConfig`
}
```

The raw error reads "no method named `build_database` found for type parameter `__Context__`", or
for the output that the call is on, as `WithConfig`.

`cargo-cgp` gives a `[CGP-E072]`, which names the step, what it runs on, and the step to call
first. For a step that the body calls again, it asks to remove the call. An output without a name
in the chain shows as the macro's own, `__Chain0Step0__`.

**Call the steps in the order of the chain,** or write the chain in the order of the body. For a
step that no chain has, rustc's `E0599` stays, and its `help:` writes a bound into the chain. Add
the step to the chain instead.

## Uses that keep rustc's error

`cargo-cgp` leaves these as rustc words them, since each mistake is
[inside one definition](../../../cargo-cgp/issues/usability.md#left-to-rustc):

| Use | Error | What to write |
| --- | --- | --- |
| a call by the trait's own path, `CanGreet::greet(self)` | `E0277`, `__Context__: CanGreet` | `#[uses(CanGreet)]` |
| a constant, `Self::LIMIT` | `E0599` | `#[uses(HasLimit)]` |
| a method of an ordinary trait, `self.to_string()` | `E0599` | `#[uses(Display)]` |
| a call in a default method of a component | `E0599` on `&Self` | `#[extend(GetCount)]` on the component |
| a provider called by its path, `GreetName::greet(self)` | `E0277` on what `GreetName` requires | the same requirement, as `#[uses(HasName)]` |
| an inner provider whose component requires a trait | `E0277`, `__Context__: HasName` | the same requirement, beside `#[use_provider]` |
| a requirement for `Send`, `Iterator`, `Display`, or a closure | `E0277` in words of its own, as "`__Context__` cannot be sent between threads safely" | `#[uses(Send)]` |
| a requirement in `impl<Context> Greeter for Context` | `E0277`, `Context: HasName` | `#[uses(HasName)]` |
| an abstract type that two traits declare | `E0220` | an import from the one that is meant |
| `Self::Error` in a type of a `#[cgp_module]` | `E0223` in a struct, `E0433` in an alias | `#[use_type]` on the module, and the bare `Error` |
| a call on another type than the context, `value.describe()` | `E0599` on `Value` | an ordinary bound, `Value: Describe` |
| a call on an abstract type, `currency.describe()` | `E0599` on `<__Context__ as HasCurrencyType>::Currency` | a bound on the type, `#[uses(HasCurrencyType<Currency: Describe>)]` |
| a call in an impl without `#[cgp_impl]` | `E0599` on the impl's own parameter | an ordinary bound on that parameter |

[`undeclared_calls_outside_impls`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_calls_outside_impls.rs)
and
[`undeclared_method_of_plain_trait`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_method_of_plain_trait.rs)
show some of them. These need more than a line:

- **A type of an inner provider,** as `Inner::Error`, and one of a trait with a parameter keep
  their `E0220`, and `#[use_type]` cannot import them
  ([`abstract_type_of_other_parameter`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/abstract_type_of_other_parameter.rs),
  [`abstract_type_with_parameter`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/abstract_type_with_parameter.rs)).
- **A call on the type of a value by path,** as `Value::describe(value)`, can get a `[CGP-E031]`,
  whose import is not the fix. It needs an ordinary bound too
  ([the faults of the tool](../../../cargo-cgp/issues/usability.md#faults-on-local-mistakes)).
- **An error that `[T]` is not `Sized`** can follow an unresolved call, above all in an `async`
  body. It goes once the call resolves.

[Impl-side dependencies](../../concepts/impl-side-dependencies.md) explains why a dependency is a
bound on the impl and not on the trait.
