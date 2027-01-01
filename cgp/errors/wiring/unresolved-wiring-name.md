# Unresolved wiring name

A name in the wiring is not in scope, or it names an item of another kind than its position takes.
The error stands on the name that you wrote. For a provider's header, it stands on the trait's name,
since the macro derives the key from it. Only the compiler knows which items exist, so [the macros
leave such a name to it](../../implementation/writing-guide.md#documenting-failure-modes). The
suggestions of rustc often do not fit wiring.

| Error on stable Rust | Mistake |
| --- | --- |
| `E0425` "cannot find type", at a key or the name in a `type` statement | [a key that is not in scope](#a-key-that-is-not-in-scope), or [a guessed or misspelled key](#a-guessed-or-misspelled-key) |
| `E0782` "expected a type, found a trait", at a key | [a trait as a key](#a-trait-as-a-key) |
| `E0277` "is not the key of an abstract type" | [a `type` statement for another key](#a-type-statement-for-another-key) |
| `E0425` at the value of an entry, or at the provider in `#[cgp_impl(..)]` | [a provider that is not declared](#a-provider-that-is-not-declared) |
| `E0425` at a segment of an `@`-path | [a type in a path](#a-type-in-a-path) |
| `E0425` at the context of a table, or at a key with the name of the context | [a misspelled context](#names-that-keep-the-error-of-rustc) |
| `E0425` at the trait in a provider's header, with the trait's name and `Component` behind it | [a provider header without its key](#a-provider-header-without-its-key), or [with another key](#a-provider-header-with-another-key) |
| `E0107` or `E0726` at the trait in a provider's header, or `E0277` on `UnitArea: IsProviderFor<AreaKey, __Context__>` | [a provider header with another key](#a-provider-header-with-another-key) |

**Fix the name before you read another error of the same context.** An unresolved key or provider
can also give [an overflow](#errors-that-follow) where the context is used.

## A key that is not in scope

A key has to be imported where the table names it:

```rust
use cgp::prelude::*;

delegate_components! {
    App {
        type Error = String; // needs `use cgp::core::error::error_type_provider::Error;`
    }
}
```

An entry fails in the same way, as `GreeterComponent: GreetHello` without the import of
`GreeterComponent`. The prelude does not have the keys of CGP's own components.

rustc helps only with the keys of your own crate:

- **For a key of the same crate,** rustc suggests the right import.
- **For a key of `cgp`,** it does not suggest the import, and reports the name of an entry twice.
  Its `help` adds a type parameter to the key, which an entry cannot take. For `type Error`, it
  proposes other types and traits called `Error`, such as `std::fmt::Error`. Importing one of them
  leads to [the next error](#a-type-statement-for-another-key).

`cargo-cgp` has the import as a fix, which an editor offers on the name:
``[CGP-E041] the component `GreeterComponent` is not in scope``, or
``[CGP-E041] the abstract type `Error` is not in scope``. When the crate of the component does not
export the key, the message says that the component `` is private in `library` ``. The program then
cannot name the key, and that crate has to export it beside its provider trait.

## A guessed or misspelled key

The marker of a component is named after its provider trait, and that of an abstract type [after the
type](../../reference/macros/cgp_type.md#syntax). A key built from the consumer trait does not
exist:

```rust
#[cgp_type]
pub trait HasScalarType {
    type Scalar;
}

delegate_components! {
    App {
        HasScalarTypeComponent: UseType<f64>, // the key is `ScalarTypeProviderComponent`
    }
}
```

rustc reports the name twice, and suggests a struct with a similar name when one is in scope, which
is right for `GreeterComponet`. `cargo-cgp` names the key,
``[CGP-E042] the wiring key `HasScalarTypeComponent` names no component``, with
``help: name the component of `HasScalarType` instead: `ScalarTypeProviderComponent` ``. For a
misspelled key, the `help` is the edit. It gives only the right name when the key is not in scope,
or stands in the table already. A misspelled short name reads
``the name `Scaler` in a `type` statement names no abstract type``.

## A trait as a key

An entry names the consumer trait in place of its component, as `CanGreet: GreetHello` for
`GreeterComponent: GreetHello`. rustc proposes `dyn CanGreet`, but a key cannot be a trait object.
`cargo-cgp` says
``[CGP-E040] the wiring key `CanGreet` is a consumer trait, but a key names a component``, and names
the component. A trait that is not a consumer trait keeps rustc's error.

The same confusion in the header of a provider is the [wrong component
half](../lowering/wrong-component-half.md).

## A `type` statement for another key

A [`type`
statement](../../reference/macros/delegate_components.md#binding-an-abstract-type-with-type) takes
the key of an abstract type, often by a short name that other types have too:

```rust
use std::fmt::Error; // should be `cgp::core::error::error_type_provider::Error`

delegate_components! {
    App {
        type Error = String;
    }
}
```

rustc marks the name, `` `std::fmt::Error` is not the key of an abstract type ``, and lists some
keys by their full names. For a trait, as `std::error::Error`, rustc gives the `E0782` and proposes
`dyn`. Later uses of the abstract type fail too, because the context still lacks it.

`cargo-cgp` says what the statement names:

- **Another type:**
  ``[CGP-E063] `std::fmt::Error` is not the key of an abstract type, but a `type` statement binds one``.
- **Another component:**
  `` [CGP-E063] `GreeterComponent` is the component of `CanGreet`, which is not an abstract type ``.
  Write an entry with `:` for it.
- **A trait:**
  `` [CGP-E063] `Error` is a trait, but a `type` statement binds the key of an abstract type ``.

The `help` has the path of each key with that short name. It is left out when the key's module is
not named after the type, as with `#[cgp_type(ProvideScalar)]`.

Import the short name in place of the other type. When the module needs both, name the key by its
path, `type error_type_provider::Error = String;`.

## A provider that is not declared

`#[cgp_impl(GreetHello)]` expects a struct that you declare, and `#[cgp_impl(new GreetHello)]`
declares it:

```rust
#[cgp_impl(GreetHello)] // without `new`, nothing declares `GreetHello`
impl Greeter {
    fn greet(&self) {}
}

delegate_components! {
    Person {
        GreeterComponent: GreetHello,
    }
}
```

rustc reports the name at the attribute and at the value. For a misspelled value alone, as
`GreetHi`, it may suggest the provider trait `Greeter`, which cannot be a value.

`cargo-cgp` gives one error,
``[CGP-E038] the provider `GreetHello` is not declared``, whose `help` has the attribute with `new`.
For a value that no header declares, it reads
``[CGP-E043] the provider `GreetHi` wired for `GreeterComponent` is not declared``, and names a
provider of that component with a similar name.

## A type in a path

A segment of an `@`-path that is not a lowercase name is a type, and has to exist. A lowercase one
becomes a symbol, and needs no declaration:

```rust
delegate_components! {
    App {
        GreeterComponent => @app.Missing, // `Missing` is declared nowhere
        @app.Missing: GreetHello,
    }
}
```

rustc reports the name at each use of the path. `cargo-cgp` reports it once,
``[CGP-E044] the type `Missing` in a wiring path is not declared``. A segment that is a component
not in scope gets the `[CGP-E041]` above.

Declare or import the type, or write the segment in lowercase to make it a symbol.

## A provider header without its key

[`#[cgp_impl]`](../../reference/macros/cgp_impl.md) and
[`#[cgp_provider]`](../../reference/macros/cgp_provider.md) derive the key from the path of the
provider trait, with `Component` behind its last segment. A provider in another module than its
component therefore imports the key beside the trait:

```rust
mod providers {
    use cgp::prelude::*;

    use crate::components::Greeter; // and `GreeterComponent`

    #[cgp_impl(new GreetHello)]
    impl Greeter {
        fn greet(&self) -> String {
            "Hello".to_owned()
        }
    }
}
```

The `E0425` on `Greeter` says ``cannot find type `GreeterComponent` ``, a name that the code does
not show. rustc suggests the import for a key of the same crate, and mostly not for one of a
dependency. `cargo-cgp` gives the `[CGP-E041]` above, with the import as a fix.

`impl crate::components::Greeter` derives `crate::components::GreeterComponent`, and needs no
import. Through a module that re-exports the trait alone, as `impl crate::facade::Greeter`, the key
is missing from that module. Name the trait through the module that defines it, or re-export the key
too.

## A provider header with another key

The derived name is not the component's in these cases:

- **A trait imported under another name:** `use crate::components::Greeter as G;` with `impl G`
  derives `GComponent`.
- **A key that `name:` renames or gives parameters,** as `AreaComponent`,
  `AreaCalculatorComponent<Shape>`, or `ReaderComponent<'a>`.
- **A struct of the program with the derived name,** which the macro then takes for the key.

```rust
#[cgp_component {
    name: AreaComponent,
    provider: AreaCalculator,
}]
pub trait CanCalculateArea {
    fn area(&self) -> f64;
}

#[cgp_impl(new UnitArea)] // derives `AreaCalculatorComponent`
impl AreaCalculator {
    fn area(&self) -> f64 {
        1.0
    }
}
```

The code of rustc depends on the case, and none of its suggestions reaches the key:

| Case | Error on stable Rust |
| --- | --- |
| a name that does not exist | `E0425` on the trait's name |
| a key with a type parameter | `E0107` "missing generics", whose help writes `AreaCalculator<Shape><u8>` |
| a key with a lifetime | [`E0726`](../rust-codes.md#errors-before-any-bound-is-checked) "implicit elided lifetime not allowed here" |
| another struct | `E0277`, `` `UnitArea: IsProviderFor<AreaKey, __Context__>` is not satisfied `` |

`cargo-cgp` gives all of them one message,
``[CGP-E070] the header derives the component `AreaCalculatorComponent` from the trait name `AreaCalculator`, but the component of `AreaCalculator` is `AreaComponent` ``,
and has the attribute to write in its `help`.

**Name the key in the attribute,** as `#[cgp_impl(new UnitArea: AreaComponent)]` or
`#[cgp_provider(AreaComponent)]`. A key with parameters takes the arguments of the header, as
`AreaCalculatorComponent<u8>`.

## Errors that follow

Under the nightly of `cargo-cgp`, an unresolved name can also make a use of the context overflow
(`E0275`), because the compiler cannot resolve the entry. Both errors go once the name resolves. The
overflow can be on the component of the entry, or on another one whose provider requires it. The use
decides whether it shows:

- **At most uses of a consumer trait on the context,** such as a method call, a check, `run(&App)`
  for a function with a bound, or a `where` clause, the tool leaves the overflow out, so the error
  on the name stands alone. The call of a `#[cgp_fn]` counts as well.
- **At a use of a whole type,** such as `Server<App>` for a struct with a bound, rustc's overflow
  stays. So does one on the future of an awaited `async` method, and one on a trait with parameters,
  as `App: CanShow<u8>`, unless the use is a method call or a check. [The tool's
  issues](../../../cargo-cgp/issues/usability.md#cycles-and-long-lookups) have the cases.
- **With a second mistake,** such as a field that a provider further down lacks, the overflow can
  stay too. That mistake shows once the name is right.

A `[CGP-E020]` or a `[CGP-E021]` beside the error on a name is [a mistake of its
own](wiring-cycle.md), since the lookup of that component loops or grows whatever the name is.

## Names that keep the error of rustc

`cargo-cgp` keeps the text of rustc where it already leads to the fix:

- **A name that another module declares,** such as a provider without its import. rustc suggests the
  import.
- **A short name that two abstract types have.** rustc lists the import of each.
- **A misspelled context,** as `delegate_components! { Ap { .. } }` for `App`. rustc suggests the
  type with a similar name. For a check, it reports the name of the context at each key, and the
  edit that it suggests there would replace the key. Correct the context instead.
- **A name written by a path,** such as `parts::GreeterComponet`. rustc names the module that lacks
  it.
- **A component of the program in a private module or in the body of a function.** rustc knows the
  public re-exports.

Other names keep the error of rustc although its suggestions do not fit. Examples are a key that two
components could be, a type argument of a provider, and an entry of `cgp_namespace!`. [The tool's
open issues](../../../cargo-cgp/issues/usability.md#names-in-the-wiring) list them.
[`component_import_fix`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/component_import_fix.rs)
and the fixtures beside it show each message.
