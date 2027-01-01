# Unresolved wiring name

A name in the wiring is not what its position takes. A `delegate_components!` entry names
something that does not exist where the wiring is written (a component not in scope, a key guessed
from a trait's name or misspelled, a provider never declared, a type in an `@`-path never
declared), or a consumer trait where a component belongs. A `type` statement names something else
than the key of an abstract type, or a short name that is not in scope. A provider header derives
a component that is not in scope there. The compiler reports the name itself (`E0425` "cannot find
type", `E0782` "expected a type, found a trait", or `E0277` "is not the key of an abstract type"),
with suggestions that do not fit wiring.

## What triggers it

This class is a failure of the names in a wiring entry, not of what they wire.
[`delegate_components!`](../../reference/macros/delegate_components.md) writes each entry
`Key: Value` into an impl, `impl DelegateComponent<Key> for Context { type Delegate = Value; }`, so
the key must name a component marker and the value a provider type, both in scope where the table is
written. The macro copies the names as written and cannot check them, because which items exist and
what they are is known only to the compiler, so a wrong name is an
[acceptable failure](../../implementation/writing-guide.md#documenting-failure-modes)
that CGP defers to it. A `#[cgp_impl]` or `#[cgp_provider]` header names a component too, without
writing it: the macro derives the key from the provider trait's path, so the same failure reaches a
provider. Its shapes differ in what the name gets wrong.

### A consumer trait as a key

The key of a component is its marker, `{Provider}Component`, not the consumer trait callers use:

```rust
#[cgp_component(Greeter)]
pub trait CanGreet {
    fn greet(&self);
}

delegate_components! {
    Person {
        CanGreet: GreetHello, // should be `GreeterComponent`
    }
}
```

`CanGreet` resolves, but to a trait, and a trait cannot stand where the impl expects a type. The
same confusion in the header of a provider is the [wrong component
half](../lowering/wrong-component-half.md).

### A component that is not in scope

A component defined in another module or crate must be imported where the table names it:

```rust
use cgp::prelude::*;

delegate_components! {
    App {
        ErrorTypeProviderComponent: UseType<String>, // not in the prelude
    }
}
```

`ErrorTypeProviderComponent` exists, in `cgp::core::error`, but the prelude does not export it, so
the name resolves to nothing here. A component in a sibling module of the same crate fails the same
way without its `use`.

### A key guessed from a trait's name

[`#[cgp_component]`](../../reference/macros/cgp_component.md) names the marker after the provider
trait, and [`#[cgp_type]`](../../reference/macros/cgp_type.md) after the type's provider, so a key
built from the consumer trait's name names nothing:

```rust
#[cgp_type]
pub trait HasScalarType {
    type Scalar;
}

delegate_components! {
    App {
        HasScalarTypeComponent: UseType<f64>, // the component is `ScalarTypeProviderComponent`
    }
}
```

### A misspelled key

A key close to a component's name names nothing either, and the compiler sees only an unknown type:

```rust
delegate_components! {
    Person {
        GreeterComponet: GreetHello, // the component is `GreeterComponent`
    }
}
```

### A `type` statement for another key

A [`type`
statement](../../reference/macros/delegate_components.md#binding-an-abstract-type-with-type) names
the key of an abstract type, often by a short name that other types have too:

```rust
use std::fmt::Error; // should be `cgp::core::error::error_type_provider::Error`

delegate_components! {
    App {
        type Error = String;
    }
}
```

The name resolves, to a type that is no key. The key of another component, as
`type GreeterComponent = GreetHello;`, fails in the same way, and a trait of that name, such as
`std::error::Error`, as [a consumer trait](#a-consumer-trait-as-a-key) does. The macro adds a
bound that requires [`IsTypeComponent`](../../reference/traits/is_type_component.md) of the key,
so the mistake is found here and not at a use of the abstract type. A short name that is not
imported, or misspelled, names nothing, as any other key.

### A provider that is never declared

A value names a provider struct, which must exist:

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

The bare [`#[cgp_impl(GreetHello)]`](../../reference/macros/cgp_impl.md) implements the provider
trait for a struct the author is expected to declare, and `#[cgp_impl(new GreetHello)]` declares it.
Without either, the impl and the wiring both name a type that does not exist. A misspelled provider
in the value, `GreeterComponent: GreetHi`, fails the same way at the value alone.

### A provider header whose component is not in scope

[`#[cgp_impl]`](../../reference/macros/cgp_impl.md) and
[`#[cgp_provider]`](../../reference/macros/cgp_provider.md) derive a provider's component from the
provider trait's path as written, appending `Component` to its last segment, so a provider in
another module than its component imports the key beside the trait:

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

A header that names the trait by its path, `impl crate::components::Greeter`, derives
`crate::components::GreeterComponent` and needs no import. A path through a module that re-exports
the trait without its key, `impl crate::facade::Greeter`, derives a key that module lacks.

### A provider header that derives another component's name

The derived name is the trait's name as the header writes it, so it names nothing when that is not
the component's name: a trait imported under another name (`use crate::components::Greeter as G;`
and `impl G` derive `GComponent`), or a component whose `name:` renames its key (`AreaComponent`)
or gives it parameters, a type (`AreaCalculatorComponent<Shape>`) or a lifetime
(`ReaderComponent<'a>`). It can also be the name of another struct, which the macro then takes for
the key:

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

### A type in an `@`-path that is never declared

A path key (`@app.Missing`), or the path a `=>` redirect points at, is a chain of segments. A
segment that is not a lowercase identifier stays the type it spells, so it must exist where the
table is written. A lowercase segment becomes a symbol (`Symbol!("app")`) and needs no declaration:

```rust
delegate_components! {
    App {
        GreeterComponent => @app.Missing, // `Missing` is declared nowhere
        @app.Missing: GreetHello,
    }
}
```

A misspelled type fails the same way, and so does a segment written with a capital by mistake that
was meant as a symbol.

## The raw diagnostic

This section describes what plain `cargo check` prints on stable `rustc`, the fallback when
`cargo-cgp` is not on hand; [How cargo-cgp presents it](#how-cargo-cgp-presents-it) below covers
the readable form. This is a **surfaced** class: the caret sits on the name the user wrote, and the
diagnostic names it. Each shape adds suggestions of its own:

- **A consumer trait as a key:** an `E0782` "expected a type, found a trait", whose `help:` offers
  to add `dyn` (`dyn CanGreet: GreetHello`), a trait object no wiring key can be.
- **A component that is not in scope:** an `E0425` "cannot find type `ErrorTypeProviderComponent`
  in this scope", reported twice at the key, with a `help:` to add a type parameter
  (`ErrorTypeProviderComponent<ErrorTypeProviderComponent>`) and no import. For a component of the
  same crate, rustc reports it once and suggests the right import
  (`use crate::components::GreeterComponent;`).
- **A key guessed from a trait's name:** the same `E0425`, reported twice, with a `help:` to add a
  type parameter. When a struct with a similar name is in scope, such as `GreeterComponent` for
  `CanGreetComponent`, rustc also offers the edit to it.
- **A misspelled key:** the same `E0425`, reported twice, whose `help:` offers the edit to the
  similarly named struct when the component is in scope. The first report also has the one to add a
  type parameter.
- **A `type` statement for another key:** an `E0277`,
  `` `std::fmt::Error` is not the key of an abstract type ``, once, at the key, with the label
  "expected a key that `#[cgp_type]` generates". The headline has the full path of the wrong type,
  and a `help:` lists some keys. For a trait, it is the `E0782` above, with the proposal of `dyn`,
  and for a short name that is not in scope the `E0425`. rustc then proposes the import for a key
  of the same crate, and not for one of `cgp`. Later uses of the abstract type fail too, since the
  context still lacks it. For a name that is not in scope, rustc also offers each other type of
  that name, and it edits a misspelled short name to the similar one where that is in scope. Under
  `delegate_and_check_components!`, the check adds an unmet `IsProviderFor` at the key.
- **A type in an `@`-path:** the same `E0425`, reported at each use of the path, so the redirect
  and the key above each report it. The first gets a `help:` to add a type parameter to the entry's
  key (`GreeterComponent<Missing> => …`), which no wiring entry can take, and a similarly named
  struct is suggested when there is one. On the nightly that `cargo-cgp` pins, a check on the
  context then overflows (`E0275`) on the lookup through the unresolved key.
- **A provider header whose component is not in scope:** an `E0425` "cannot find type
  `GreeterComponent` in this scope" on the trait's name in the header, the span the macro gives the
  key. For a key of the same crate, rustc suggests the import on the module's first `use` line. For
  a key of a dependency it suggests none on stable, only "you might be missing a type parameter",
  and on the pinned nightly one only for a key the dependency defines in its own module, since its
  import search does not enter a crate the dependency re-exports. A header through a module that
  re-exports the trait alone reads "cannot find type `GreeterComponent` in module
  `crate::facade`", with an import help and one that rewrites the header to `impl Greeter`.
- **A provider header that derives another component's name:** an `E0425` "cannot find type
  `GComponent`" on the trait's name, with no suggestion, or "you might be missing a type parameter"
  for a `#[cgp_provider]` header, and an `unused_imports` warning on a correct import of the real
  key. A key with parameters gives an `E0107` "missing generics for struct
  `AreaCalculatorComponent`" there instead, whose help adds the argument after the trait's name
  (`impl AreaCalculator<Shape><Square>`), which does not reach the key. A key with a lifetime gives
  an [`E0726`](../rust-codes.md#errors-before-any-bound-is-checked) "implicit elided lifetime not
  allowed here" there, whose help writes `impl Reader<'_><'a>`, which is no Rust. A key with both
  gives both errors.
- **A provider header whose derived name is another struct's:** the name resolves, so the macro
  writes the provider's `IsProviderFor` impl for that struct. The error is an `E0277` on the
  provider, `` `UnitArea: IsProviderFor<AreaKey, __Context__>` is not satisfied ``, whose help says
  that the trait is implemented for `AreaCalculatorComponent` instead.
- **A provider that is never declared:** an `E0425` "cannot find type `GreetHello` in this scope"
  at the `#[cgp_impl]` attribute and again at the wiring value. A misspelled value alone gets one,
  whose `help:` suggests a similarly named trait, often the provider trait (`Greeter` for
  `GreetHi`), which cannot be a value.

## How cargo-cgp presents it

`cargo-cgp` reshapes each shape into one error that says what the name is and carries the fix in a
`help`, keeping `rustc`'s code. The codes are defined in the [cargo-cgp error-code
catalog](../../../cargo-cgp/error-code.md):

- **`[CGP-E040]`** for a consumer trait as a key:
  ``the wiring key `CanGreet` is a consumer trait, but a key names a component``, and
  ``help: name its component instead: `GreeterComponent` ``.
- **`[CGP-E041]`** for a component not in scope:
  ``the component `ErrorTypeProviderComponent` is not in scope``, and `help: import the component`
  with `use cgp::core::error::ErrorTypeProviderComponent;` as the line it inserts, the shortest
  public path from a dependency (or the `crate::` path beside its trait, for a component of the
  program), with rustc's suggestions dropped. The fix also spans the name the error points at, so
  an editor offers it there, and it is machine-applicable when one path imports the component. At
  a provider header, the same code names the trait's component with the same fix; for a header
  through a module that re-exports the trait alone it reads
  ``the component `GreeterComponent` is not in module `crate::facade` ``, with a `note` that the
  macro names the component through that module and a `help` naming the trait through the module
  that defines its component, or re-exporting the component. A dependency can also export a trait
  of a component without its key. The code then reads
  ``the component `SealerComponent` is private in `library` ``, for a header, a key, and a segment
  of an `@`-path, with a `help` that asks that crate to export the key. A header reads so also
  when a type of the program has the name that it derives. In a `type` statement, the message
  reads ``the abstract type `Scalar` is not in scope``, with `help: import the abstract type` and
  the `use` line of its short name.
- **`[CGP-E070]`** for a provider header that derives another component's name:
  ``the header derives the component `AreaCalculatorComponent` from the trait name `AreaCalculator`, but the component of `AreaCalculator` is `AreaComponent` ``,
  and ``help: name the component in the attribute: `#[cgp_impl(new UnitArea: AreaComponent)]` ``. A
  key with parameters takes the header's arguments in that form
  (`AreaCalculatorComponent<Square>`), and an argument that the header leaves out keeps the name of
  the key's parameter. A header that lacks the trait's own argument too keeps rustc's `E0107` on
  the trait beside the `[CGP-E070]`
  ([`parameterized_key_trait_arity`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/parameterized_key_trait_arity.rs)).
  A key not in scope is written by its path, or the `help` is left out where the header can see
  none, and a renamed import beside an import of the key gets a `note` on the unused-import
  warning. A program can give the derived name to a struct of its own. Nothing is then unresolved,
  and `rustc` says that the provider lacks an `IsProviderFor` impl for the real key, with an
  `E0107` beside it when the struct takes a parameter. Both become one `[CGP-E070]`, which writes
  the key by its path when the struct has the key's own name. When the struct or the key takes a
  lifetime, the report is on the `E0726`, and the later errors on the same header are dropped. A
  check of the provider that fails for the header alone gets no report of its own, while a call
  keeps `rustc`'s `E0599`.
- **`[CGP-E042]`** for a key guessed from a trait's name:
  ``the wiring key `HasScalarTypeComponent` names no component``, and
  ``help: name the component of `HasScalarType` instead: `ScalarTypeProviderComponent` ``. A
  misspelled key has the same message, with `help: a component with a similar name exists` and the
  edit that writes the name, or the name in the `help` where the component is not in scope, a
  macro of the program writes the key, or the same table has the right key already. A misspelled
  short name reads ``the name `Scaler` in a `type` statement names no abstract type``, with
  `help: an abstract type with a similar name exists` under the same rules.
- **`[CGP-E063]`** for a `type` statement on another key, which says what the statement names:
  - **Another type:**
    `` `std::fmt::Error` is not the key of an abstract type, but a `type` statement binds one ``.
  - **Another component:**
    `` `GreeterComponent` is the component of `CanGreet`, which is not an abstract type ``.
  - **A trait:**
    `` `Error` is a trait, but a `type` statement binds the key of an abstract type ``.

  The `help` has the key with that short name,
  ``name the key of `HasErrorType` instead: `cgp::core::error::error_type_provider::Error` ``, or
  each of several keys with its trait. It is left out for a type whose module has another name, as
  with `#[cgp_type { provider: ProvideScalar }]`. The further errors on the same key are dropped,
  unless a macro of the program writes a statement with a right key at the same place. A later use
  of the abstract type keeps its `[CGP-E113]`, since the context still lacks the type.
- **`[CGP-E043]`** for an undeclared provider in a value:
  ``the provider `GreetHi` wired for `GreeterComponent` is not declared``, with a `help` only when a
  provider of that component has a similar name, and rustc's suggestion of a trait dropped. The key
  reads as the program writes it, an `@`-path as `@app.greeter`.
- **`[CGP-E044]`** for a type in an `@`-path never declared:
  ``the type `Missing` in a wiring path is not declared``, with
  ``help: declare or import the type `Missing`, or write the segment in lowercase to make it a symbol``
  when nothing else says how to fix it. The type-parameter suggestion is dropped and rustc's other
  suggestions stay, since a similarly named struct is a correct near miss. A segment that is a
  component not in scope gets `[CGP-E041]` instead, and the `E0275` overflow a check reports on the
  entry is dropped as its consequence.
- **`[CGP-E038]`** for a `#[cgp_impl]` provider never declared:
  ``the provider `GreetHello` is not declared``, and
  ``help: declare it with `#[cgp_impl(new GreetHello)]` ``. The wiring value's error for the same
  name is dropped as its consequence, and so is the `E0275` overflow a call then reports under the
  pinned nightly's next-generation solver.

A call of a component whose entry lacks its key or its value then overflows (`E0275`) on the
context, and so does a check whose path leads to an unresolved key. The tool drops that error as the
name's consequence, for the component that the key means, and for each instance of a context with
parameters. A component that the context also wires by another entry keeps its overflow, which can
be a cycle of its own. So does one whose name the tool does not find in the entry.

**Fix the name before you read another error of the same context.** Where the program calls a
component whose provider requires the one with the unresolved key, the call gets a false
`[CGP-E020]`. It says that the wiring leads back to itself, and asks for another provider.
`type Error = String;` without its import does so for each call of a component that uses the error
type. The error goes once the name resolves. [The tool's
issues](../../../cargo-cgp/issues/usability.md#cycles-and-long-lookups) have the case.

A name reported twice at one span prints once, and so does a type of one name reported at several
places in `@`-paths, also where two modules lack one import. A short name in a `type` statement is
reported in each statement. Some names keep `rustc`'s error by design, since its text already
leads to the fix:

- **A name declared elsewhere but not imported,** such as a provider that some module of the crate,
  or a public module of a dependency, declares. The fix is `rustc`'s suggestion to import it, when
  it gives one
  ([`names_not_imported`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/names_not_imported.rs)).
- **A short name that two abstract types have.** `rustc` lists the import of each.
- **A name written by a path,** such as `parts::GreeterComponet`. `rustc` names the module that
  lacks it, and the similar name there.
- **A component of the program in a private module or in the body of a function.** No import of its
  declaration works, and `rustc` knows the public re-exports
  ([`component_in_private_module`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/component_in_private_module.rs)).

Other names keep `rustc`'s error although its suggestions do not fit a wiring entry, such as a key
that two components could be, a type argument of a provider, and an entry of `cgp_namespace!`. [The
tool's open issues](../../../cargo-cgp/issues/usability.md#names-in-the-wiring) list them.

## Resolving it

Name what the position takes, in scope:

- **A key:** the component marker, `GreeterComponent` for `#[cgp_component(Greeter)]`, imported
  where the table is written when it lives elsewhere, as in
  `use cgp::core::error::ErrorTypeProviderComponent;`.
- **The key of a `type` statement:** the short name from the module that `#[cgp_type]` writes, as
  `use cgp::core::error::error_type_provider::Error;`. When another type has the name in the
  module of the wiring, name the key by its path, `type error_type_provider::Error = String;`, or
  by its full name. For a component that is no abstract type, write an entry with `:`.
- **A value:** a declared provider, written with `#[cgp_impl(new GreetHello)]` or declared as its
  own struct, spelled as declared.
- **A provider header:** the component's key imported beside its provider trait, the trait named by
  the path of the module that defines its key, or, for a trait imported under another name or a key
  that `name:` renames, the key named in the attribute, as
  `#[cgp_impl(new UnitArea: AreaComponent)]` or `#[cgp_provider(AreaComponent)]`.
- **A private key:** nothing in the program can name it, so the library has to export the key beside
  its provider trait.
