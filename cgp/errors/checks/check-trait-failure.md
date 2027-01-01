# Check-trait failure (surfaced)

A check makes the compiler prove what a wired provider needs from its context, so an `E0277` or an
`E0271` names the requirement that is not met. The same mistake, met by a method call instead, is
the [hidden unsatisfied dependency](../hidden/unsatisfied-dependency.md).

A check can also fail because [the table itself is wrong](check-tables.md), or for
[one variant of a dispatched enum](enum-dispatch.md).

## What triggers it

A provider is wired onto a context that cannot meet one of its impl-side dependencies, and a
[`check_components!`](../../reference/macros/check_components.md) or
`delegate_and_check_components!` table checks the component:

```rust
#[cgp_component(Greeter)]
pub trait CanGreet {
    fn greet(&self);
}

#[cgp_auto_getter]
pub trait HasName {
    fn name(&self) -> &str;
}

#[cgp_impl(new GreetHello)]
#[uses(HasName)] // impl-side dependency
impl Greeter {
    fn greet(&self) {
        let _ = self.name();
    }
}

#[derive(HasField)]
pub struct Person {
    pub age: u8, // no `name` field
}

delegate_components! {
    Person {
        GreeterComponent: GreetHello,
    }
}

// Forces the failure here, at the wiring, instead of at a later call.
check_components! {
    Person {
        GreeterComponent,
    }
}
```

**Any other direct requirement gives the same error,** such as a consumer trait that a called
function requires. So does an import from another type, as
`#[use_type(HasScalarType.Scalar in Types)]`, which puts `Types: HasScalarType` onto the trait
itself. The `required for …` notes then run through that bound and not through `CanUseComponent`.

## The raw diagnostic

This section describes plain `cargo check` on stable Rust. The cause is **present**, near the top.
The `E0277` says that `Person: CanUseComponent<GreeterComponent>` is not satisfied, with its caret
on the entry of the check, and a `help:` below it names the leaf:

```text
help: the trait `HasField<Symbol<4, Chars<'n', Chars<'a', Chars<'m', …>>>>>` is not implemented for `Person`
      but trait `HasField<Symbol<3, Chars<'a', Chars<'g', …>>>>` is implemented for it
```

The second line names a field that the context has. The `required for …` notes lead from the leaf
back to the check: `Person` to implement `HasName`, `GreetHello` to implement
[`IsProviderFor`](../../reference/traits/is_provider_for.md)`<GreeterComponent, Person>`, and
`Person` to implement `CanUseComponent<GreeterComponent>`.

A `help:` on `DelegateComponent<GreeterComponent>` says that the context has no entry for the
component. When many providers need one leaf, the output grows into a
[verbose cascade](verbose-cascade.md). When the leaf is an ordinary trait, as `f64: Eq`, the
headline has it, as [ordinary trait bounds](ordinary-trait-bound.md) describe.

## How cargo-cgp presents it

`cargo-cgp` leads with the cause, `` [CGP-E001] missing field `name` on `Person` ``. One
`root cause:` note replaces the `required for …` notes, over a tree of the traits and providers in
between, and a `help` has the fix where the program settles it. The
[error-code catalog](../../../cargo-cgp/error-code.md) has each code.

**The code of the headline says what was asked for.** The code of the leaf says what is wrong, so
look that one up:

- **`[CGP-E001]`:** a component of a context.
- **`[CGP-E002]`:** a provider's own trait, as an entry of `#[check_providers(...)]` asks for. A
  check of a generic context, as `<T> App<T>`, can have this code or rustc's headline. It has
  rustc's notes in place of a tree, which name the missing requirement.
- **`[CGP-E003]`:** another trait over a consumer trait, such as that of a `#[cgp_fn]`.
- **`[CGP-E004]` and `[CGP-E005]`:** a field, or an abstract type, that has another type.
- **`[CGP-E006]`:** an abstract type whose type misses a bound.

These leaves are mistakes in the wiring that need no more than the catalog's entry: a component
without an entry (`[CGP-E113]`), a table without an entry that it needs (`[CGP-E114]`), a type that
is no provider of the component (`[CGP-E115]`), and a type without an error kind (`[CGP-E132]`). For
one that an error backend raises, the [backends'
guide](../../../projects/error/guides/debugging.md#a-plain-message-routed-to-the-raise-provider) has
the fix.

## The cases

Each case below has its sign in the raw output, what the tool says, and the fix. For a field that
is missing, as in the example, the tool says `[CGP-E110]`. Add the field, or wire the getter to a
field that exists.

### Missing derive

A context that has the field and no `#[derive(HasField)]` gives the same error without the second
line of the `help:`, since it implements `HasField` for no field at all. The tool says
`` [CGP-E111] `HasField` not derived for field `name` of `Person` ``, once for all fields of the
struct. Add the derive.

### Field of another type

A field that has another type than the provider reads is an `E0271` on `HasField`, as
``type mismatch resolving `<App as HasField<…>>::Value == f64` ``. An `expected this to be …` note
has its caret on the field.

**The required type can come from the wiring.** A provider that reads
`#[implicit] database: &Pool<Db>` under `#[use_type(HasDbType.Db)]` requires a `Pool` of the type
that the context wires for `Db`. rustc prints only what that comes to, as `Pool<Postgres>`,
although the provider never names `Postgres`.

The tool says both,
``[CGP-E004] field `database` on `App` has type `Pool<Sqlite>`, but `Pool<<App as HasDbType>::Db>` (`Pool<Postgres>`) is required``.
The first form shows which wiring asks for the type. Change the field, or the type that is wired.

### Unbound abstract type

A provider or a trait uses an [abstract type](../../concepts/abstract-types.md), and the context
does not choose one. A new context has this error until each type that its components need is
bound:

```rust
#[cgp_type]
pub trait HasScalarType {
    type Scalar;
}

#[cgp_component(Doubler)]
#[use_type(HasScalarType.Scalar)]
pub trait CanDouble {
    fn double(&self, value: Scalar) -> Scalar;
}

#[cgp_impl(new ReturnValue)]
#[use_type(HasScalarType.Scalar)]
impl Doubler {
    fn double(&self, value: Scalar) -> Scalar {
        value
    }
}

pub struct App;

delegate_and_check_components! {
    App {
        // no `type Scalar = ..;`
        DoublerComponent: ReturnValue,
    }
}
```

The `help:` of the `E0277` says that `DelegateComponent<ScalarTypeProviderComponent>` is not
implemented for `App`, and a second error names `IsProviderFor` with the same key. Both have the
key in place of the type. A call hides the key too, and its `E0599` ends at `App: HasScalarType`.

The tool names the type and its trait,
``[CGP-E113] the abstract type `Scalar` of `HasScalarType` is not bound on `App` ``, and its
`help` says to
``write `type Scalar = ..;` in the wiring of `App`, before its entries ``, with the path by which
to import the short name. The import is left out where the short name is in scope. The statement
has the whole path where another item, or a type parameter of the table, has the name. Several
types share one headline and one `help`. Beside another missing component, the headline keeps the
keys, as
`` missing wiring for `ErrorTypeProviderComponent` and `ErrorRaiserComponent` on `App` ``, and the
root causes name the type. In [a table of types](../../concepts/aggregate-providers.md) that the
context delegates to, the message reads
``[CGP-E114] the abstract type `Scalar` of `HasScalarType` is not bound in provider `Types` ``.

**An entry with the type in place of a provider,** as `ScalarTypeProviderComponent: f64`, is a
similar slip. rustc says that `f64: IsProviderFor<…>` is not satisfied and lists other providers.
The tool says `` [CGP-E115] `f64` is not a provider of `ScalarTypeProvider` ``. Where the abstract
type has a bound, the `help` of that message has the statement to write in place of the entry. The
statement goes before all other entries, where the macro accepts it. For an entry by a path, and
for one in another table, the `help` names `UseType<f64>`.

Bind the type with a [`type`
statement](../../reference/macros/delegate_components.md#binding-an-abstract-type-with-type), as
`type Scalar = f64;`.

### Abstract type without its bound

The type that a context chooses has to meet the bounds of the abstract type.
`type Scalar = String;` fails where the trait declares `type Scalar: Copy;`.

rustc gives an `E0277`, `` the trait bound `String: Copy` is not satisfied ``, whose first note
says that the bound is required for `UseType<String>` to implement
`IsProviderFor<ScalarTypeProviderComponent, App>`. For a component that uses the type, an error on
`UseType<String>: ScalarTypeProvider<App>` comes before it. The headlines name neither the
abstract type nor its trait.

The tool names both,
``[CGP-E006] the abstract type `Scalar` of `HasScalarType` is bound to `String` on `App`, but it requires `Copy` ``.
In a call, and beside other causes, the same sentence is the root cause `[CGP-E134]`. When a
provider also reads a field of that type by value, the field gets [no error of its
own](#field-read-by-value), since a clone would leave the cause in place.

**`type Scalar = Scalar;` binds the type to its own key,** where only the short name is in scope.
The tool then says that `Scalar`
``is bound to its own key `ScalarTypeProviderComponent` on `App` ``. Without a bound on the
abstract type, the table compiles, and the mistake shows at a use as an `E0308`.

Choose a type that meets the bound, or implement the bound for it. Write a type of your own by its
path where it has the name of the abstract type.

### Pinned abstract type

A provider can fix an [abstract type](../../concepts/abstract-types.md) to a concrete one, as
`#[use_type(HasScalarType.{Scalar = f64})]`, on a context that wires another. The code is
[`E0271`](../rust-codes.md#associated-types-that-differ),
``type mismatch resolving `<Rectangle as HasScalarType>::Scalar == f64` ``. The caret of its note
is on the `#[cgp_type]` trait, and nothing names the type that the context has. One wrong type
gives an error at every component that needs it.

The tool names both types,
``[CGP-E005] abstract type `Scalar` of `HasScalarType` on `Rectangle` is `u32`, but `f64` is required``,
in one block for all components. Wire the type that the provider requires, or use a provider that
works with the other.

### Function with another error type

A [`#[cgp_computer]`](../../reference/macros/cgp_computer.md) function that returns `Result<T, E>`
serves `try_compute` and `handle` only for a context whose error type is `E`, since its `Err` is
[passed on as it is](../../reference/macros/cgp_computer.md#known-limitations):

```rust
#[cgp_computer]
fn checked_add(a: u64, b: u64) -> Result<u64, String> {
    a.checked_add(b).ok_or_else(|| "overflow".to_owned())
}

pub struct App;

delegate_and_check_components! {
    App {
        type error_type_provider::Error = (); // the function's error is a `String`

        #[check_params(((), (u64, u64)))]
        TryComputerComponent: CheckedAdd,
    }
}
```

The error is an `E0271`,
``type mismatch resolving `<CheckedAdd as Computer<App, (), (u64, u64)>>::Output == Result<u64, ()>` ``,
whose note has its caret on the return type of the function. A call of `try_compute` on the
provider adds one on `<App as HasErrorType>::Error == String`. The tool keeps rustc's text here.
Return the error type that the context wires, or wire the one that the function returns.

### Provider for other arguments

The wired type is a provider of the component, but for another context or another parameter:

```rust
#[cgp_impl(new GreetPerson)]
impl Greeter for Person {
    fn greet(&self) {}
}

delegate_and_check_components! {
    Robot {
        GreeterComponent: GreetPerson, // a provider for `Person` alone
    }
}
```

The `E0277` is on `GreetPerson: IsProviderFor<GreeterComponent, Robot>`. Its `help:` lines name
the arguments that the provider does take, and end with "expected `Person`, found `Robot`". "Found
`()`" is the sign of [a check without parameters](check-tables.md#an-entry-without-parameters).

In a [handler pipeline](../../reference/providers/handler_combinators.md), each stage gets the
output of the one before it. A stage that takes a `u64` after one that returns a `String` is
therefore asked for the input `String`, and its `help:` lists the parameters that it serves.

The tool says `` [CGP-E127] `GreetPerson` implements `Greeter` only for `Person`, not `Robot` ``,
or for a parameter
`` `Double` implements `Computer` only with `Input = u64`, not `Input = String` ``. It has no
`help`, since only the author knows which side is wrong. Wire a provider for these arguments, or
change what is passed to this one.

### Field read by value

A bare owned [`#[implicit]`](../../reference/attributes/implicit.md) argument copies its field, so
the type has to be `Copy`. An argument `#[implicit] name: String` fails although the field exists:

```rust
#[cgp_impl(new GreetOwned)]
impl Greeter {
    fn greet(&self, #[implicit] name: String) {
        println!("Hello, {name}!");
    }
}
```

The error is an `E0277`, `` the trait bound `String: Copy` is not satisfied ``, on the entry of
the check. Its first note says that the bound is required for `CopyField` to implement
`ValueGetter<App, Symbol<4, …>>`. The tool names the field,
`` [CGP-E131] the field `name` of `App` is read by value, and `String` is not `Copy` ``.

Borrow the field, as `name: &str`. Or clone it with `#[implicit(CloneField)]`, which needs `Clone`
and an import from `cgp::core::field::impls`. A `CloneField` on a type without `Clone` ends at
that bound, as a `[CGP-E117]`.

### Dyn field of another type

A field that [`UseDyn`](../../reference/attributes/derive_dyn.md) reads has to hold the trait
object that `#[derive_dyn]` generates. A field `greeter: Arc<dyn Other>` gives an `E0277` whose
headline has its type,
`` the trait bound `(dyn Other + 'static): DynGreeter<App>` is not satisfied ``. The tool ends at
that bound, as a `[CGP-E117]`, and its `help` names the type to write. Declare the field as
`Arc<dyn DynGreeter<App>>`.
