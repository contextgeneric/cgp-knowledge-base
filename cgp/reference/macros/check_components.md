# `check_components!`

`check_components!` asserts at compile time that a context can use the components that it lists. An
unmet dependency is then an error at the component's line in the check, and the error names what is
missing.

## Purpose

CGP wiring is lazy: [`delegate_components!`](delegate_components.md) accepts an entry without asking
whether the provider's requirements hold for the context. So a context can compile with a field or a
type missing, and fail at the first use, where
[a method call may hide the cause](../../concepts/check-traits.md#what-a-method-call-hides). Write a
check beside the wiring, for each component that the context uses. It costs nothing at runtime.

**A check asks about the wiring.** It holds when the context has an entry for the component, and the
provider's requirements are met, those of the providers behind it included. A context that
implements the consumer trait itself has no entry, so its check fails although the trait works.
Leave such a component out.

## Syntax

A table names a context and lists components:

```rust
check_components! {
    Person {
        GreeterComponent,
    }
}
```

An invocation can hold several tables, one after another without a separator.

### Parameters

**A component with type parameters is checked at the parameters that follow a colon.** Several
parameters stand in a tuple, and a lifetime parameter as [`Life<'a>`](../types/life.md), from
`cgp::core::field::types`:

```rust
check_components! {
    MyApp {
        AreaCalculatorComponent: Rectangle,
        TransformerComponent: (Rectangle, f64),
    }
}
```

Lists in brackets check each combination, here four:

```rust
check_components! {
    MyApp {
        [AreaCalculatorComponent, RotatorComponent]: [Rectangle, Circle],
    }
}
```

**Without parameters, the component is checked at `()`,** which is right only for a component that
has none. A provider for `Rectangle` then fails, although the context is right. A provider for every
single type passes, and the check shows nothing. For two parameters or a lifetime, every provider
fails, since `()` is neither a pair nor a `Life`. `cargo cgp check` reports a failing case as
[`[CGP-E060]`](../../errors/checks/check-tables.md#an-entry-without-parameters), with
the parameters to write.

These rules hold for keys and parameters:

- **A component is named by its marker,** also when it is wired behind `open` or a namespace. For
  the entry `@ShowerComponent.u8: ShowAny`, write `ShowerComponent: u8`. A path is no key of a
  check.
- **A parameter can be generic.** It declares its own parameters, as in
  `ShowerComponent: <'a> &'a Rectangle`, or takes those of the table.
- **`Self` is the context,** and under `#[check_providers]` the provider.
- **A type that begins with `<` needs parentheses,** as `(<App as HasShape>::Shape)`, since a `<`
  begins a list of generic parameters.

### Generic contexts

A table for a generic context declares its parameters first. A `where` clause after the context
holds for each check:

```rust
check_components! {
    <T> Wrapper<T>
    where
        T: Clone,
    {
        ShowerComponent: T,
    }
}
```

### Attributes

Two attributes can stand on a table, each at most once:

- **`#[check_trait(Name)]`** names the trait that the macro generates. Its name is otherwise
  `__Check` with the last name in the context's path, as `__CheckPerson` for `models::Person`. Give
  a name when two tables of one module have contexts of the same name, which otherwise fails with
  `E0428`, and when the context is not a path, as `&'a Person`.
- **`#[check_providers(A, B)]`** checks that each provider in the list serves the context, whether
  or not the context is wired to it. This finds the broken layer of a
  [higher-order provider](../../concepts/check-traits.md#checking-higher-order-providers). When the
  inner provider lacks something, rustc marks each provider that needs it, and `cargo cgp check` the
  inner one alone. The attribute also covers the providers that a
  [`UseDyn`](../providers/use_dyn.md) field may hold.

The same check twice in one table fails with `E0119`. This includes two that overlap, as
`[Vec<u8>, <T> Vec<T>]`.

## Syntax Grammar

The input is any number of tables:

```ebnf
CheckComponents -> CheckTable*

CheckTable      -> TableAttr* Generics? ContextType WhereClause? `{` CheckEntries `}`

TableAttr       -> `#` `[` `check_trait` `(` IDENTIFIER `)` `]`
                 | `#` `[` `check_providers` `(` Type ( `,` Type )* `,`? `)` `]`

ContextType     -> Type

CheckEntries    -> ( CheckEntry ( `,` CheckEntry )* `,`? )?

CheckEntry      -> CheckKey ( `:` CheckValue )?

CheckKey        -> Type
                 | `[` ( Type ( `,` Type )* `,`? )? `]`

CheckValue      -> CheckParam
                 | `[` ( CheckParam ( `,` CheckParam )* `,`? )? `]`

CheckParam      -> Generics? Type
```

## Expansion

A table becomes a trait that is private to the module, and an empty impl for each check:

```rust
trait __CheckPerson<__Component__, __Params__: ?Sized>:
    CanUseComponent<__Component__, __Params__>
{}

impl __CheckPerson<GreeterComponent, ()> for Person {}
```

An impl compiles only when the supertrait holds, and
[`CanUseComponent`](../traits/can_use_component.md) holds only when the wiring is complete. The
parameters of an entry take the place of `()`, as `Rectangle` or `(Rectangle, f64)`. The generic
parameters and the `where` clause of the table stand on each impl.

With `#[check_providers]`, the supertrait is [`IsProviderFor`](../traits/is_provider_for.md), and
the impls are for the providers. The context is then an argument:

```rust
check_components! {
    #[check_trait(CheckAreaProviders)]
    #[check_providers(RectangleArea, ScaledArea<RectangleArea>)]
    Rectangle {
        AreaCalculatorComponent,
    }
}

// expands to
trait CheckAreaProviders<__Component__, __Context__, __Params__: ?Sized>:
    IsProviderFor<__Component__, __Context__, __Params__>
{}

impl CheckAreaProviders<AreaCalculatorComponent, Rectangle, ()> for RectangleArea {}
impl CheckAreaProviders<AreaCalculatorComponent, Rectangle, ()> for ScaledArea<RectangleArea> {}
```

The error of a failed check stands on the component. When an entry lists more parameters than
components, it stands on the parameter, so `AreaCalculatorComponent: [Rectangle, Circle]` shows
which shape failed.

## Examples

`GreetHello` reads a field `name`, and the context has it under another name:

```rust
use cgp::prelude::*;

#[cgp_component(Greeter)]
pub trait CanGreet {
    fn greet(&self);
}

#[cgp_impl(new GreetHello)]
impl Greeter {
    fn greet(&self, #[implicit] name: &str) {
        println!("Hello, {name}!");
    }
}

#[derive(HasField)]
pub struct Person {
    pub first_name: String, // `GreetHello` needs `name`
}

delegate_components! {
    Person {
        GreeterComponent: GreetHello,
    }
}

check_components! {
    Person {
        GreeterComponent,
    }
}
```

The wiring compiles. The check fails with an `E0277` at `GreeterComponent`, and rustc's `help` says
that `Person` has no `HasField` impl for the name, which it prints as `Symbol<4, Chars<'n', …>>`.
[`cargo cgp check`](../../../cargo-cgp/reference/usage.md) prints
``[CGP-E110] missing field `name` on `Person` `` as the cause.

## Known issues

- **A slice or an array as a parameter is read as a list.** Severity: medium. Confidence: confirmed.
  `EncoderComponent: [u8]` checks `u8`, so it can pass on a context that cannot encode the slice.
  `EncoderComponent: [u8; 4]` fails with "expected `,`". Write a list around the type, as `[[u8]]`
  and `[[u8; 4]]`. The macro could read an array by its `;`, in `CheckValue::parse`. `[u8]` alone
  has both readings.
- **An empty list of parameters checks at `()`.** Severity: low. Confidence: confirmed.
  `ShowerComponent: []` means the same as `ShowerComponent`, although it lists no checks. An empty
  list of components, `[]: Rectangle`, checks nothing. This matters for a list that a `macro_rules!`
  fills in. `CheckEntry::eval` has the first case.
- **A context without a name gives an unclear error.** Severity: low. Confidence: confirmed. A
  reference, a slice, or a tuple as the context fails with "expected identifier", and the message
  should name `#[check_trait(Name)]`. The name comes from `derive_check_trait_ident`.
- **rustc warns about the parentheses around a type that begins with `<`.** Severity: low.
  Confidence: confirmed. For `AreaCalculatorComponent: (<App as HasShape>::Shape)`, the lint
  `unused_parens` calls them unnecessary, and its fix breaks the check. Name the type with an alias,
  as `type AppShape = <App as HasShape>::Shape;`. A fix would let `CheckParam` read a qualified path.
- **A misspelled context is reported at the components.** Severity: medium. Confidence: confirmed.
  In a table `check_components! { Ap { GreeterComponent } }` for a context `App`, the error
  ``E0425: cannot find type `Ap` in this scope`` stands on `GreeterComponent`, once for each
  component of the table, and none stands on `Ap`. rustc then offers to replace `GreeterComponent`
  with `App`, which breaks the table. A context without its generic arguments gives `E0107` in the
  same places, and an editor's "go to definition" on the context does not reach its struct. The
  macro moves the context's own tokens onto each component, so that an unmet check stands there. A
  fix would give the component's place to a token that the macro writes. Until then, correct the
  name of the context.
- **A conflict between checks is marked from the macro's name.** Severity: low. Confidence:
  confirmed. For a check that a table has twice, the mark of the `E0119` begins at
  `check_components!` and ends where [a failed check](#expansion) would stand, as at the second
  entry. The `E0428` of two tables with one trait name stands on the macro's name alone. Read the
  end of the mark, or the component in the message. A fix would give each impl the place of its
  entry, as `delegate_components!` does, in `CheckComponentsTable::eval`.

## Known limitations

- **A check cannot see that its component has parameters.** The macro has the marker's name and not
  the trait, so it takes an entry without parameters as it stands. Write the parameters, as
  [Parameters](#parameters) describes.
