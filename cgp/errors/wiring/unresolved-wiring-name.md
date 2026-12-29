# Unresolved wiring name

A `delegate_components!` entry names something that does not exist where the wiring is written (a
component not in scope, a key guessed from a trait's name or misspelled, a provider never declared,
a type in an `@`-path never declared) or a consumer trait where a component belongs, or a provider
header derives a component that is not in scope there, so the compiler reports the name itself
(`E0425` "cannot find type", or `E0782` "expected a type, found a trait"), with suggestions that do
not fit wiring.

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

`CanGreet` resolves, but to a trait, and a trait cannot stand where the impl expects a type.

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

- **A consumer trait as a key:** an [`E0782`](../error_codes/e0782.md) "expected a type, found a
  trait", whose `help:` offers to add `dyn` (`dyn CanGreet: GreetHello`), a trait object no wiring
  key can be.
- **A component that is not in scope:** an [`E0425`](../error_codes/e0425.md) "cannot find type
  `ErrorTypeProviderComponent` in this scope", reported twice at the key, with a `help:` to add a
  type parameter (`ErrorTypeProviderComponent<ErrorTypeProviderComponent>`) and no import. For a
  component of the same crate, rustc reports it once, suggests the right import
  (`use crate::components::GreeterComponent;`), and also suggests a similarly named component of
  another kind (`ComputerComponent`).
- **A key guessed from a trait's name:** the same `E0425`, reported twice, with a `help:` to add a
  type parameter or to use a similarly named item, such as the trait `CanUseComponent` for
  `CanGreetComponent`.
- **A misspelled key:** the same `E0425`, reported twice, whose `help:` offers the edit to the
  similarly named struct when the component is in scope. The first report also has the one to add a
  type parameter.
- **A type in an `@`-path:** the same `E0425`, reported at each use of the path, so the redirect and
  the key above each report it. The first gets a `help:` to add a type parameter to the entry's key
  (`GreeterComponent<Missing> => …`), which no wiring entry can take, and a similarly named struct
  is suggested when there is one. A check on the context then overflows (`E0275`) on the lookup
  through the unresolved key.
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
  an [`E0726`](../error_codes/e0726.md) "implicit elided lifetime not allowed here" there, whose
  help writes `impl Reader<'_><'a>`, which is no Rust. A key with both gives both errors.
- **A provider header whose derived name is another struct's:** the name resolves, so the macro
  writes the provider's `IsProviderFor` impl for that struct. The error is an `E0277` on the
  provider, `` `UnitArea: IsProviderFor<AreaKey, __Context__>` is not satisfied ``, whose help says
  that the trait is implemented for `AreaCalculatorComponent` instead.
- **A provider that is never declared:** an `E0425` "cannot find type `GreetHello` in this scope"
  at the `#[cgp_impl]` attribute and again at the wiring value. A misspelled value alone gets one,
  whose `help:` suggests a similarly named trait, often the provider trait (`Greeter` for
  `GreetHi`), which cannot be a value.

## Where the root cause is

The root cause is **present and at the caret**: the error names exactly the token to change. The
output does not say what the token should be, and its suggestions point elsewhere: a `dyn`, a type
parameter, a similarly named trait or component, none of which is a wiring fix. The landmark is an
`E0425` or `E0782` whose caret sits on a key or a value inside a `delegate_components!` block, on
the provider of a `#[cgp_impl]` header, or on the provider trait's name in a `#[cgp_impl]` or
`#[cgp_provider]` header, whose message names a `…Component`. An `E0726` on the trait's name in such
a header is a landmark too, though its message names nothing.

## How cargo-cgp presents it

`cargo-cgp` reshapes each shape into one error that says what the name is and carries the fix in a
`help`, keeping `rustc`'s code. The codes are defined in the
[cargo-cgp error-code catalog](../../../cargo-cgp/error-code.md) (summarized in
[cargo-cgp-codes.md](../error_codes/cargo-cgp-codes.md)):

- **`[CGP-E040]`** for a consumer trait as a key:
  ``the wiring key `CanGreet` is a consumer trait, but a key names a component``, and
  ``help: name its component instead: `GreeterComponent` ``.
- **`[CGP-E041]`** for a component not in scope:
  ``the component `ErrorTypeProviderComponent` is not in scope``, and `help: import the component`
  with `use cgp::core::error::ErrorTypeProviderComponent;` as the line it inserts, the shortest
  public path from a dependency (or the `crate::` path of its declaration, for a component of the
  program), with rustc's suggestions dropped. The fix also spans the name the error points at, so
  an editor offers it there, and it is machine-applicable when one path imports the component. At a
  provider header, the same code names the trait's component with the same fix; for a header
  through a module that re-exports the trait alone it reads
  ``the component `GreeterComponent` is not in module `crate::facade` ``, with a `note` that the
  macro names the component through that module and a `help` naming the trait through the module
  that defines its component, or re-exporting the component. A dependency can also export a trait
  of a component without its key. The code then reads
  ``the component `SealerComponent` is private in `library` ``, for a header, a key, and a segment
  of an `@`-path, with a `help` that asks that crate to export the key. A header reads so also when
  a type of the program has the name that it derives.
- **`[CGP-E070]`** for a provider header that derives another component's name:
  ``the header derives the component `AreaCalculatorComponent` from the trait name `AreaCalculator`, but the component of `AreaCalculator` is `AreaComponent` ``,
  and ``help: name the component in the attribute: `#[cgp_impl(new UnitArea: AreaComponent)]` ``. A
  key with parameters takes the header's arguments in that form
  (`AreaCalculatorComponent<Square>`), a key not in scope is written by its path, or the `help` is
  left out where the header can see none, and a renamed import beside an import of the key gets a
  `note` on the unused-import warning. A program can give the derived name to a struct of its own.
  Nothing is then unresolved, and `rustc` says that the provider lacks an `IsProviderFor` impl for
  the real key, with an `E0107` beside it when the struct takes a parameter. Both become one
  `[CGP-E070]`, which writes the key by its path when the struct has the key's own name. When the
  struct or the key takes a lifetime, the report is on the `E0726`, and the later errors on the
  same header are dropped. A check of the provider that fails for the header alone gets no report
  of its own, while a call keeps `rustc`'s `E0599`.
- **`[CGP-E042]`** for a key guessed from a trait's name:
  ``the wiring key `HasScalarTypeComponent` names no component``, and
  ``help: name the component of `HasScalarType` instead: `ScalarTypeProviderComponent` ``. A
  misspelled key has the same message, with `help: a component with a similar name exists` and the
  edit that writes the name, or the name in the `help` where the component is not in scope or a
  macro of the program writes the key.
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
be a cycle of its own. So does one whose name the tool does not find in the entry, as
[Notes for tooling](#notes-for-tooling) says.

A name reported twice at one span prints once, and so does a type of one name reported at several
places in `@`-paths. A name that is part of a key or a value without being in an `@`-path, such as
a type argument of a provider, is left as `rustc` wrote it, and so is a name no rule explains.

## Resolving it

Name what the position takes, in scope:

- **A key:** the component marker, `GreeterComponent` for `#[cgp_component(Greeter)]`, imported
  where the table is written when it lives elsewhere, as in
  `use cgp::core::error::ErrorTypeProviderComponent;`.
- **A value:** a declared provider, written with `#[cgp_impl(new GreetHello)]` or declared as its
  own struct, spelled as declared.
- **A provider header:** the component's key imported beside its provider trait, the trait named by
  the path of the module that defines its key, or, for a trait imported under another name or a key
  that `name:` renames, the key named in the attribute, as
  `#[cgp_impl(new UnitArea: AreaComponent)]` or `#[cgp_provider(AreaComponent)]`.
- **A private key:** nothing in the program can name it, so the library has to export the key beside
  its provider trait.

## Notes for tooling

The `E0425`s and the `E0726` are raised by name resolution, before the compiler builds the HIR, so
the tool holds them and reshapes them after resolution, when it can read the wiring entries back.
These cases still keep `rustc`'s output:

- **A name declared elsewhere but not imported:** a provider, a `#[cgp_impl]` provider, or a type in
  an `@`-path that some module of the crate, or a public module of a dependency, declares is a name
  not in scope rather than one never declared, so the tool does not call it undeclared. `rustc`'s
  suggestion to import it, when it gives one, is the fix
  ([`names_not_imported`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/names_not_imported.rs)).
- **A key two components could be:** two components of one name, in two crates or in two modules,
  or a key guessed from a consumer trait's name that two traits share, make the import or the
  component a guess, and the tool does not guess
  ([`ambiguous_component_names`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/ambiguous_component_names.rs)).
- **A component whose declaration is out of reach:** a private module, or the body of a function,
  can hold a component of the program. No import of its declaration works then, so the tool leaves
  the error to `rustc`, which knows the public re-exports
  ([`component_in_private_module`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/component_in_private_module.rs)).
- **A key that is no component under any rule:** a key is recognized by the `Component` suffix on a
  consumer trait's name, or by its closeness to a component's name, unless a type of the key's own
  name is declared somewhere
  ([`key_names_nothing`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/key_names_nothing.rs)).
- **A key in another table:** only `delegate_components!` entries are recognized, not a
  `check_components!` entry naming the same wrong key, nor an entry of `cgp_namespace!`
  ([`namespace_names_not_declared`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/namespace_names_not_declared.rs)).
- **A provider with arguments, or without the generated context:** the tool takes an undeclared
  provider by the whole type at its place, while `rustc` reports `ScaledGreet<GreetHello>` at its
  name. A `#[cgp_impl]` header that names its context, and a `#[cgp_provider]` impl, lack the
  parameter by which `[CGP-E038]` knows the impl
  ([`provider_not_declared_other_shapes`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/provider_not_declared_other_shapes.rs)).
- **An overflow on a context that another entry wires in part:** a call on `Shop<u8>` keeps its
  `E0275` after a misspelled key on `Shop<T>`, when `Shop<u32>` has an entry of its own
  ([usability](../../../cargo-cgp/issues/usability.md#names-in-the-wiring)).
- **An overflow after a name in another form:** the tool finds a name that is the whole key or
  value, or a type in an `@`-path. A call after a key or a provider named through a module, such as
  `parts::GreetHallo`, or after `GreetTwice<GreetHallo>`, keeps its `E0275` beside `rustc`'s
  `E0425`
  ([`names_out_of_reach_called`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/names_out_of_reach_called.rs)).
- **A trait that is no consumer trait, or in another place than a key:** only a consumer trait as a
  key is `[CGP-E040]`
  ([`trait_in_wiring`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/trait_in_wiring.rs)).
- **A type argument outside an `@`-path:** a value such as `UseDelegate<Missing>` keeps both
  `E0425`s and the type-parameter suggestion, since only a type inside a path is recognized
  ([`value_nested_type_not_declared`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/value_nested_type_not_declared.rs)).

## Backing fixtures

These fixtures pin the class, one group per shape:

- [`wiring/unresolved-wiring-name/consumer_trait_as_key.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/consumer_trait_as_key.rs):
  the consumer trait `CanGreet` as a key; `[CGP-E040]` names `GreeterComponent`.
- [`wiring/unresolved-wiring-name/error_key_not_imported.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/error_key_not_imported.rs):
  `ErrorTypeProviderComponent` without its import; `[CGP-E041]` names
  `cgp::core::error::ErrorTypeProviderComponent`.
- [`wiring/unresolved-wiring-name/component_in_module_not_imported.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/component_in_module_not_imported.rs):
  a component of a sibling module without its import; `[CGP-E041]` names the `crate::` path.
- [`wiring/unresolved-wiring-name/scalar_type_guessed_key.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/scalar_type_guessed_key.rs):
  `HasScalarTypeComponent` for a `#[cgp_type]` trait; `[CGP-E042]`.
- [`wiring/unresolved-wiring-name/consumer_trait_name_as_key.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/consumer_trait_name_as_key.rs):
  `CanGreetComponent` for a `#[cgp_component]` trait; `[CGP-E042]`.
- [`wiring/unresolved-wiring-name/value_not_declared.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/value_not_declared.rs):
  a misspelled provider as a value; `[CGP-E043]` without a help.
- [`wiring/unresolved-wiring-name/provider_not_declared.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/provider_not_declared.rs):
  `#[cgp_impl(GreetHello)]` without `new`, wired and called; one `[CGP-E038]`.
- [`wiring/unresolved-wiring-name/path_segment_not_declared.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/path_segment_not_declared.rs):
  an undeclared type as an `@`-path segment, in a redirect and a key and then checked; one
  `[CGP-E044]`, with the repeat and the `E0275` overflow dropped.
- [`wiring/unresolved-wiring-name/path_segment_near_miss.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/path_segment_near_miss.rs):
  a misspelled type as a segment; `[CGP-E044]` keeps the compiler's similarly named struct.
- [`wiring/unresolved-wiring-name/path_segment_component_not_imported.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/path_segment_component_not_imported.rs):
  a component of another module as a segment; `[CGP-E041]` names the `crate::` path.
- [`wiring/unresolved-wiring-name/path_segment_nested_type.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/path_segment_nested_type.rs):
  a type nested in a segment's generic arguments; `[CGP-E044]` without a help.
- [`wiring/unresolved-wiring-name/value_not_declared_near_miss.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/value_not_declared_near_miss.rs):
  a misspelled provider beside a closer name that provides another component; `[CGP-E043]`'s help
  names the provider of the key's component.
- [`wiring/unresolved-wiring-name/generic_component_value_not_declared.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/generic_component_value_not_declared.rs):
  an undeclared provider for a component with a parameter, called; `[CGP-E043]`, with the overflow
  on `App: CanCalculateArea<Rectangle>` dropped.
- [`wiring/unresolved-wiring-name/generic_component_path_type_checked.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/generic_component_path_type_checked.rs):
  an undeclared type in the path a component with a parameter is redirected to, checked at a
  parameter; `[CGP-E044]`, with the check's overflow dropped.
- [`wiring/unresolved-wiring-name/value_not_declared_beside_cycle.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/value_not_declared_beside_cycle.rs):
  an undeclared provider beside a wiring cycle whose consumer trait's name begins with the first
  component's; the cycle's overflow is kept, as `[CGP-E020]`.
- [`wiring/unresolved-wiring-name/provider_header_key_not_imported.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/provider_header_key_not_imported.rs):
  a `#[cgp_impl]` and a `#[cgp_provider]` header importing a local provider trait without its key;
  `[CGP-E041]` names the `crate::` path at each.
- [`wiring/unresolved-wiring-name/provider_header_dependency_key_not_imported.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/provider_header_dependency_key_not_imported.rs):
  headers importing a library's provider traits without their keys, one defined in a library
  module, one in a crate the library re-exports, and `cgp`'s `ErrorTypeProvider`; `[CGP-E041]`
  names each key's public path.
- [`wiring/unresolved-wiring-name/component_import_fix.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/component_import_fix.rs):
  headers and a wiring key missing their keys, in modules with and without `use` lines; its JSON
  pins `[CGP-E041]`'s fix, machine-applicable for keys one path reaches and maybe correct for one
  two paths reach.
- [`wiring/unresolved-wiring-name/provider_header_facade.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/provider_header_facade.rs):
  a header naming the trait through a module that re-exports it alone; `[CGP-E041]` in its module
  form.
- [`wiring/unresolved-wiring-name/provider_header_crate_root.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/provider_header_crate_root.rs):
  a header naming the trait through the root of a crate that re-exports it alone; the same form.
- [`wiring/unresolved-wiring-name/provider_header_renamed_import.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/provider_header_renamed_import.rs):
  a `#[cgp_impl]` and a `#[cgp_provider]` header naming the trait under another name;
  `[CGP-E070]` names `GreeterComponent` and each attribute's form.
- [`wiring/unresolved-wiring-name/derived_component_fix.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/derived_component_fix.rs):
  renamed imports with and without the key imported, and a parameterized key with and without the
  header's argument; `[CGP-E070]`'s `help` gives a key not in scope by its path, and keeps the
  parameter's name for an argument the header does not write. Its JSON has no edit.
- [`wiring/unresolved-wiring-name/derived_component_conditional_attribute.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/derived_component_conditional_attribute.rs):
  a parameterized key under a provider attribute inside `cfg_attr`; `[CGP-E070]`'s `help` writes a
  plain `#[cgp_provider]`.
- [`wiring/unresolved-wiring-name/derived_component_fix_two_paths.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/derived_component_fix_two_paths.rs):
  a renamed import of a dependency's trait whose key two public paths reach; `[CGP-E070]`'s `help`
  names the key by one of them.
- [`wiring/unresolved-wiring-name/provider_header_from_macro_rules.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/provider_header_from_macro_rules.rs):
  a header that a `macro_rules!` macro writes whole, and one whose trait name comes from the macro's
  call; `[CGP-E041]` and `[CGP-E070]` each in a plain `help`, without a fix.
- [`wiring/unresolved-wiring-name/provider_header_renamed_key.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/provider_header_renamed_key.rs):
  a header for a component whose `name:` renames its key; `[CGP-E070]`.
- [`wiring/unresolved-wiring-name/parameterized_name_default_component.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/parameterized_name_default_component.rs):
  a header for a component whose key takes a parameter; `[CGP-E070]` replaces the `E0107`.
- [`wiring/unresolved-wiring-name/parameterized_key_trait_arity.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/parameterized_key_trait_arity.rs):
  the same header without the trait's own argument; the trait's arity `E0107` keeps rustc's
  wording beside the `[CGP-E070]`, whose attribute form keeps the key's parameter name.
- [`wiring/unresolved-wiring-name/provider_header_names_another_struct.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/provider_header_names_another_struct.rs):
  a header that derives `AreaCalculatorComponent`, a struct of the program that is not the
  component's key; one `[CGP-E070]` replaces `rustc`'s `E0107` and `E0277`.
- [`wiring/unresolved-wiring-name/provider_header_names_a_plain_struct.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/provider_header_names_a_plain_struct.rs):
  the same with a struct that takes no parameter, and with one that has the name of the component's
  key; each `E0277` becomes a `[CGP-E070]`.
- [`wiring/unresolved-wiring-name/provider_header_names_another_struct_checked.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/provider_header_names_another_struct_checked.rs):
  such headers with their providers wired and checked; the checks that fail for the header alone get
  no report, and one of another component keeps its `[CGP-E001]`.
- [`wiring/unresolved-wiring-name/provider_header_names_another_struct_called.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/provider_header_names_another_struct_called.rs):
  the same with the provider called; `rustc`'s `E0599` stays beside the `[CGP-E070]`.
- [`wiring/unresolved-wiring-name/provider_header_names_another_struct_with_other_mistakes.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/provider_header_names_another_struct_with_other_mistakes.rs):
  the same for providers that also need a field or a bound; a `[CGP-E001]` for each need beside the
  `[CGP-E070]`s.
- [`wiring/unresolved-wiring-name/provider_header_names_another_struct_generic_check.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/provider_header_names_another_struct_generic_check.rs):
  the same for a check of `<T> App<T>`, which lacks a field; the `[CGP-E070]` alone, so the field
  shows only once the header is fixed (`hidden`).
- [`wiring/unresolved-wiring-name/provider_headers_by_macro_calls.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/provider_headers_by_macro_calls.rs)
  and
  [`wiring/unresolved-wiring-name/unresolved_provider_header_by_macro_call.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/unresolved_provider_header_by_macro_call.rs):
  headers that macros of the program write in several calls; each `[CGP-E070]` is about its own
  header and shows the attribute as the macro has it.
- [`wiring/unresolved-wiring-name/provider_header_beside_wrong_half.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/provider_header_beside_wrong_half.rs):
  a header missing its key beside a consumer-trait and a non-CGP-trait header; `[CGP-E041]` beside
  `[CGP-E032]` and `[CGP-E033]`, whose own `E0425`s stay dropped.
- [`wiring/unresolved-wiring-name/names_not_imported.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/names_not_imported.rs):
  providers, a `#[cgp_impl]` provider, and a path type declared in another module or a dependency
  but not imported; each `E0425` is left as rustc wrote it.
- [`wiring/unresolved-wiring-name/ambiguous_component_names.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/ambiguous_component_names.rs):
  a key two components share the name of, and a guessed key two consumer traits could mean; both
  `E0425`s are left as rustc wrote them.
- [`wiring/unresolved-wiring-name/value_nested_type_not_declared.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/value_nested_type_not_declared.rs):
  an undeclared type nested in a value's generic arguments, left as rustc wrote it.
- [`wiring/unresolved-wiring-name/names_by_qualified_path.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/names_by_qualified_path.rs):
  a key and a value written by a path whose module lacks the name; each `E0425` is left as rustc
  wrote it.
- [`wiring/unresolved-wiring-name/key_names_nothing.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/key_names_nothing.rs):
  a key without the `Component` suffix, and one that no consumer trait explains; each `E0425` is
  left, once (`usability`).
- [`wiring/unresolved-wiring-name/value_not_declared_key_shapes.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/value_not_declared_key_shapes.rs):
  undeclared providers under an array of keys, a type, and an `@`-path; each is `[CGP-E043]`, and
  the call through the table keyed by types keeps its overflow (`usability`).
- [`wiring/unresolved-wiring-name/value_not_declared_path_keys.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/value_not_declared_path_keys.rs):
  undeclared providers under the shapes of an `@`-path, one written by a macro and one with an
  undeclared segment among them; each `[CGP-E043]` names its path.
- [`wiring/unresolved-wiring-name/provider_not_declared_other_shapes.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/provider_not_declared_other_shapes.rs):
  undeclared providers with arguments, under a header that names its context, and under
  `#[cgp_provider]`; each `E0425` is left (`usability`).
- [`wiring/unresolved-wiring-name/namespace_names_not_declared.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/namespace_names_not_declared.rs):
  an undeclared value, key, and path type in `cgp_namespace!`; each `E0425` is left (`usability`).
- [`wiring/unresolved-wiring-name/values_wired_by_one_macro.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/values_wired_by_one_macro.rs):
  an undeclared provider that a `macro_rules!` macro wires for two contexts, both called; a
  `[CGP-E043]` for each call of the macro, with both overflows dropped.
- [`wiring/unresolved-wiring-name/paths_wired_by_one_macro.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/paths_wired_by_one_macro.rs):
  an undeclared path type that a macro wires for two contexts, both checked; one `[CGP-E044]`,
  with both overflows dropped.
- [`wiring/unresolved-wiring-name/value_declared_in_one_module.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/value_declared_in_one_module.rs):
  a provider that a macro wires in two modules, and that one of them does not import; rustc's
  `E0425` with its import, and the `[CGP-E020]` of the other module's cycle.
- [`wiring/unresolved-wiring-name/path_segment_shapes.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/path_segment_shapes.rs):
  a component in two paths, one of two components of a name, a component and an undeclared type
  inside a segment, and a type in a tuple; `[CGP-E041]` and `[CGP-E044]`, with the rest left
  (`usability`).
- [`wiring/unresolved-wiring-name/value_not_declared_generic_context.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/value_not_declared_generic_context.rs):
  an undeclared provider on `App<T>` and on `Shop`; the overflows on `App<u32>` and on `Shop` are
  dropped.
- [`wiring/unresolved-wiring-name/value_not_declared_context_shapes.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/value_not_declared_context_shapes.rs):
  the same on contexts with a lifetime, a constant, and a parameter in two places; each call's
  overflow is dropped.
- [`wiring/unresolved-wiring-name/names_on_generic_contexts_beside_cycles.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/names_on_generic_contexts_beside_cycles.rs):
  names that do not resolve on contexts with parameters, beside cycles on other instances and other
  types; each cycle keeps its `[CGP-E020]`.
- [`wiring/unresolved-wiring-name/name_on_generic_context_beside_entry.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/name_on_generic_context_beside_entry.rs):
  a misspelled key on `Shop<T>` beside an entry of `Shop<u32>`; the overflow on `Shop<u8>` stays
  (`usability`).
- [`wiring/unresolved-wiring-name/wired_component_beside_unresolved_key.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/wired_component_beside_unresolved_key.rs):
  a call of a wired component on a context that also has a key which does not resolve; rustc's
  `E0599` stays, and the missing field shows once the key is right (`hidden`).
- [`wiring/unresolved-wiring-name/wired_component_beside_unresolved_key_in_generic_context.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/wired_component_beside_unresolved_key_in_generic_context.rs):
  the same on `App<T>` (`hidden`).
- [`wiring/unresolved-wiring-name/unwired_component_beside_unresolved_key.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/unwired_component_beside_unresolved_key.rs):
  the same for a component that is not wired; rustc's `E0599` stays, and asks for `IsProviderFor`
  on a type error (`usability`).
- [`wiring/unresolved-wiring-name/trait_in_wiring.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/trait_in_wiring.rs):
  a consumer trait with an argument, a provider trait, and an ordinary trait as a key, and a
  consumer trait as a value and in a path; `[CGP-E040]` for the first, with each other `E0782` left
  (`usability`).
- [`wiring/unresolved-wiring-name/component_key_private.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/component_key_private.rs):
  a dependency's component whose provider trait alone is public; `[CGP-E041]` says that it is
  private at the header, the key, and a path segment.
- [`wiring/unresolved-wiring-name/component_key_private_shapes.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/component_key_private_shapes.rs):
  the same for headers through the crate, for a renamed trait, for entries by one macro, and for a
  component whose consumer trait alone is public.
- [`wiring/unresolved-wiring-name/component_key_private_beside_own_type.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/component_key_private_beside_own_type.rs):
  a component whose key the dependency keeps private, beside a type of the program with the key's
  name; the `[CGP-E041]` replaces `rustc`'s `E0277` on the provider.
- [`wiring/unresolved-wiring-name/component_key_of_indirect_dependency.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/component_key_of_indirect_dependency.rs):
  the same for a key that is public in a crate that the program does not depend on; the
  `[CGP-E070]` gives the key by the path of its definition, without a `help`.
- [`wiring/unresolved-wiring-name/component_key_hidden_with_its_traits.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/component_key_hidden_with_its_traits.rs):
  an undeclared key and path segment with the name of a component that a dependency hides whole; the
  `E0425` and the `[CGP-E044]` stay, and neither names the dependency (`usability`).
- [`wiring/unresolved-wiring-name/component_import_places.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/component_import_places.rs):
  modules whose first `use` shares its line, comes from a macro, or is written with the whole module
  by one; where `[CGP-E041]` inserts its line, and the plain `help`s without a place for it.
- [`wiring/unresolved-wiring-name/provider_header_parameterized_key.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/provider_header_parameterized_key.rs):
  headers for keys with a type and with a lifetime parameter that no module imports, and a header
  through a module that renames the trait; `[CGP-E070]` names each key by its path.
- [`wiring/unresolved-wiring-name/provider_header_key_in_scope.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/provider_header_key_in_scope.rs):
  renamed imports beside each kind of import of the key; `[CGP-E070]` gives the path only of a key
  that the module knows under another name.
- [`wiring/unresolved-wiring-name/derived_component_earlier_attribute.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/derived_component_earlier_attribute.rs):
  a parameterized key under `cfg_attr`, below an impl with its own `#[cgp_provider]`; `[CGP-E070]`'s
  `help` passes that attribute over, and writes a plain `#[cgp_provider]`.
- [`wiring/unresolved-wiring-name/derived_component_commented_attribute.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/derived_component_commented_attribute.rs):
  the same key under `cfg_attr`, below a doc comment that spells `#[cgp_provider]`; `[CGP-E070]`'s
  `help` passes the comment over in the same way.
- [`wiring/unresolved-wiring-name/provider_header_lifetime_key.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/provider_header_lifetime_key.rs):
  headers for a key with a lifetime and a type, and with a lifetime alone; one `[CGP-E070]` for
  each.
- [`wiring/unresolved-wiring-name/provider_header_lifetime_key_shapes.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/provider_header_lifetime_key_shapes.rs):
  such headers with the trait named by a path, with two lifetimes, and from two calls of one macro;
  one `[CGP-E070]` for each.
- [`wiring/unresolved-wiring-name/provider_header_lifetime_key_checked.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/provider_header_lifetime_key_checked.rs):
  such a header with its provider wired and checked; the `[CGP-E070]`, and the `[CGP-E001]` of the
  context that lacks a field.
- [`wiring/unresolved-wiring-name/provider_header_names_a_struct_with_lifetime.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/provider_header_names_a_struct_with_lifetime.rs):
  headers that derive the name of another struct, which takes a lifetime; one `[CGP-E070]` replaces
  the `E0726` and the `E0277` of each.
- [`wiring/unresolved-wiring-name/provider_header_trait_lifetime_left_out.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/provider_header_trait_lifetime_left_out.rs):
  headers that leave out a lifetime of the trait itself, whose `E0726` on the attribute is left
  without rustc's suggestion, one of them for a key with a lifetime, which gets its `[CGP-E070]`
  (`local`).
- [`wiring/unresolved-wiring-name/names_not_imported_used.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/names_not_imported_used.rs):
  a provider, a component, and a type of a path that are declared elsewhere, in the values of
  contexts that are called or checked; each overflow is dropped, whatever becomes of the name.
- [`wiring/unresolved-wiring-name/component_not_imported_called.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/component_not_imported_called.rs):
  a key that is not imported, on a context that is called; `[CGP-E041]`, with the call's overflow
  dropped.
- [`wiring/unresolved-wiring-name/component_keys_unclear_called.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/component_keys_unclear_called.rs):
  a guessed key, and one that two components share the name of, on contexts that are called;
  `[CGP-E042]` for the first and rustc's `E0425` for the second, with each call's overflow dropped.
- [`wiring/unresolved-wiring-name/names_out_of_reach_called.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/names_out_of_reach_called.rs):
  a key and a provider named through a module that lacks them, and an undeclared provider inside
  another one's arguments, on contexts that are called; rustc's `E0425`s with their edits, beside
  each call's overflow (`usability`).
- [`wiring/unresolved-wiring-name/component_key_misspelled.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/component_key_misspelled.rs):
  a misspelled key, on a context that is called; `[CGP-E042]` with the edit, and the call's
  overflow dropped.
- [`wiring/unresolved-wiring-name/component_key_misspelled_beside_wired.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/component_key_misspelled_beside_wired.rs):
  a misspelled key beside an entry that wires the same component to a cycle; `[CGP-E042]`, with
  the cycle's `[CGP-E020]` kept.
- [`wiring/unresolved-wiring-name/component_key_misspelled_beside_alias.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/component_key_misspelled_beside_alias.rs):
  the same, where the other entry names the component's key by a type alias.
- [`wiring/unresolved-wiring-name/component_key_misspelled_shapes.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/component_key_misspelled_shapes.rs):
  misspelled keys of a component not in scope and from a macro, whose `[CGP-E042]` has a plain
  `help`, and a key that is a struct declared elsewhere, whose `E0425` is left.

## Related

- [`delegate_components!`](../../reference/macros/delegate_components.md): the table whose entries
  carry the names, and its Known issues on an undeclared provider.
- [`#[cgp_component]`](../../reference/macros/cgp_component.md) and
  [`#[cgp_type]`](../../reference/macros/cgp_type.md): how a component's marker is named.
- [`#[cgp_impl]`](../../reference/macros/cgp_impl.md): the `new` keyword that declares a provider,
  and the component a header derives from its provider trait's path.
- [`#[cgp_provider]`](../../reference/macros/cgp_provider.md): the same derivation for a raw provider
  impl.
- [Conflicting wiring](conflicting-wiring.md): the sibling class, where the names resolve but two
  entries claim one key.
- [Wrong component half](../lowering/wrong-component-half.md): the same consumer/provider confusion
  in a provider definition rather than a wiring key.
- [`E0425`](../error_codes/e0425.md), [`E0726`](../error_codes/e0726.md),
  [`E0782`](../error_codes/e0782.md), and [`E0275`](../error_codes/e0275.md): the Rust error codes
  this class is reported under.
