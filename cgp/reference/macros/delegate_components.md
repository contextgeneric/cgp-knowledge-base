# `delegate_components!`

`delegate_components!` writes a wiring table: it says which provider a context uses for each of
its components.

## Purpose

An entry of the table maps a component to a provider. With it, the context implements the
component's trait through that provider. The table is a set of trait impls that the compiler
resolves, so a call goes straight to the provider, and nothing of the table exists at runtime. An
entry with [`UseDyn`](../providers/use_dyn.md) is found in the same way, and that provider then
calls a trait object from a field.

**An entry is not checked where it is written.** An entry whose provider lacks a requirement
compiles, and the error appears where the trait is used, often
[without its cause](../../errors/hidden/unsatisfied-dependency.md). So write a
[`check_components!`](check_components.md) beside each context's table, or use
[`delegate_and_check_components!`](delegate_and_check_components.md) while the table has plain
entries alone.

The target can also be a provider with a table of its own, an
[aggregate provider](../../concepts/aggregate-providers.md). It is checked through the contexts
that use it.

## Examples

A context wires a component, checks it, and calls the trait:

```rust
use cgp::prelude::*;

#[cgp_component(AreaCalculator)]
pub trait CanCalculateArea {
    fn area(&self) -> f64;
}

#[cgp_impl(new RectangleArea)]
impl AreaCalculator {
    fn area(&self, #[implicit] width: f64, #[implicit] height: f64) -> f64 {
        width * height
    }
}

#[derive(HasField)]
pub struct Rectangle {
    pub width: f64,
    pub height: f64,
}

delegate_components! {
    Rectangle {
        AreaCalculatorComponent: RectangleArea,
    }
}

check_components! {
    Rectangle {
        AreaCalculatorComponent,
    }
}

fn print_area(rectangle: &Rectangle) {
    println!("area = {}", rectangle.area());
}
```

`Rectangle` is a value context: it is the shape itself. Another shape has a table of its own, with
another provider.

When the shape is a parameter of the component, one environmental context wires a provider for
each shape:

```rust
#[cgp_component(ShapeAreaCalculator)]
pub trait CanCalculateShapeArea<Shape> {
    fn shape_area(&self, shape: &Shape) -> f64;
}

pub struct App;

delegate_components! {
    App {
        open ShapeAreaCalculatorComponent;

        @ShapeAreaCalculatorComponent.Rectangle: AreaOfRectangle,
        @ShapeAreaCalculatorComponent.{Circle, Ellipse}: AreaOfCurve,
    }
}

check_components! {
    App {
        ShapeAreaCalculatorComponent: [Rectangle, Circle, Ellipse],
    }
}
```

[Choosing a component's shape](../../guides/choosing-a-component-shape.md) says when to use which.

## Syntax

The macro takes a target and a body in braces. The body has statements first, which end in a
semicolon, and then entries, which a comma separates.

### The target

The target is any type, such as `App`, `App<T>`, or `&'a App`. These rules hold for it:

- **`new Name`** also declares the struct, which is public. It is the usual form for an aggregate
  provider.
- **A generic list in front** declares the parameters of the table, with their bounds:
  `<T: Clone> App<T> { .. }`. For `new`, it also gives a parameter its kind, as in
  `<const N: usize> new ArrayComponents<N> { .. }`. There is no `where` clause.
- **Several blocks for one target add up,** as long as no key stands in two of them.
- **The target or the key has to be local** to the crate, by Rust's [orphan
  rule](../../errors/wiring/orphan-rule.md). A table for a type of another crate therefore takes
  the crate's own components as keys, and no path.

### Binding an abstract type with `type`

`type` binds the abstract type of a [`#[cgp_type]`](cgp_type.md) trait to a concrete one. The left
side is the [short name of the key](cgp_type.md#the-key-and-its-short-name), which is called like
the abstract type and stands in a module after the provider trait:

```rust
use cgp::core::error::error_type_provider::Error;

delegate_components! {
    App {
        type Error = anyhow::Error;
    }
}
```

The statement means the same as the entry `ErrorTypeProviderComponent: UseType<anyhow::Error>`,
with [`UseType`](../providers/use_type.md) as the provider. Use the entry for any other provider,
such as one of an error backend, and in the body of a `for` loop.

**The left side is a [key](#keys) of any form,** by its short name, its full name, or a path of its
module:

| Key | Example |
| --- | --- |
| a name, short or full | `type Error = String;`, `type ErrorTypeProviderComponent = String;` |
| through its module | `type error_type_provider::Error = String;` |
| with an argument | `type Value<NameTag> = String;` |
| with a parameter of its own | `type <Tag> Value<Tag> = Vec<Tag>;` |
| a list | `type [Width, Height] = u32;` |
| a path of a namespace | `type @cgp.core.error.Error = String;` |
| the same, through the key's module | `type @app.size.depth_type_provider::Depth = u8;` |
| a path under `open` | `type @Label.u32 = String;` |
| a path with a group | `type @app.size.{Width, Height} = u32;` |

The right side is any sized type, and can use the parameters of the table and of the key.

**Any other key is refused.** The compiler asks whether the key implements
[`IsTypeComponent`](../traits/is_type_component.md), and marks the name when it does not. When
`std::fmt::Error` is imported in place of the short name, the statement fails with
`` `std::fmt::Error` is not the key of an abstract type ``. In a path, the first type has to
implement it, as `Label` in `@Label.u32`. [A `type` statement for another
key](../../errors/wiring/unresolved-wiring-name.md#a-type-statement-for-another-key) shows the
error. [A wrong key that names a parameter](#known-limitations) is not refused.

These mistakes are easy to make:

- **The plain form in a context that joins a namespace.** When the namespace has a route for the
  key, as `DefaultNamespace` has for the error type, `type Error = String;` conflicts with it
  (`E0119`). Write the path, `type @cgp.core.error.Error = String;`.
- **One word on both sides.** `type Label = Label;` binds the abstract type to its own key, and
  compiles, although a type `Label` of the program's was meant. A module cannot import both
  (`E0252`), so write one of them with its path: `type label_type_provider::Label = Label;`, or
  `type Label = model::Label;`.
- **A list behind the name for a parameter.** `type Value<T> = Vec<T>;` takes `T` for a type that
  exists (`E0425`). The parameter is declared in front, as `type <T> Value<T> = Vec<T>;`.
- **A dot in place of `::`.** In a path, a dot separates the segments, and `::` stays inside one.
  `@app.size.depth_type_provider.Depth` compiles as another path, which nothing reads.
- **A path that begins with a type,** as `@MyApp.Error`. The first type is then `MyApp`, which is
  not the key of an abstract type. Such a path keeps the entry, `@MyApp.Error: UseType<String>`.

### Dispatching per type with `open`

`open` lets a table choose the provider by a type parameter of the component. The statement names
the component, and an entry for each type has a path that begins with it:

```rust
delegate_components! {
    App {
        open ShapeAreaCalculatorComponent;

        @ShapeAreaCalculatorComponent.Rectangle: AreaOfRectangle,
        @ShapeAreaCalculatorComponent.Circle: AreaOfCircle,
    }
}
```

`open { FooComponent, BarComponent };` opens several components. Every component can be opened,
without an attribute on its trait.

**The path has one segment for each type parameter,** in the order of the trait. Lifetime
parameters have none. A shorter path serves every value of the parameters that it leaves out. To
dispatch on a later parameter alone, declare a parameter for the first one:

```rust
delegate_components! {
    Interpreter {
        open ComputerComponent;

        @ComputerComponent.<Code> Code.Plus<MathExpr>: EvalAdd,
        @ComputerComponent.<Code> Code.Times<MathExpr>: EvalMultiply,
    }
}
```

[Dispatching per type](../../guides/dispatching-per-type.md) has the choice between `open` and a
namespace, and dispatch on two parameters.

**A component that a joined namespace redirects cannot be opened,** as one with a
[`#[prefix]`](../attributes/prefix.md) for that namespace. The two redirects conflict (`E0119`, or
[`[CGP-E014]`](../../errors/wiring/namespace-override-conflict.md)). Write its entries at the full
path, as `@app.ShapeAreaCalculatorComponent.Rectangle`.

### Keys

A key has one of three forms, and each works with every operator:

- **A type,** usually a component's marker. It can declare parameters of its own, as
  `<T: Clone> ListComponent<T>: ShowList`.
- **A list,** which gives an entry for each of its elements:
  `[FooComponent, BarComponent]: FooBarProvider`. Each element can have its own parameters, as
  `[<T> FooKey<T>, BarComponent]`.
- **A path,** which begins with `@`, for a component behind a redirect. Its segments are those of
  [`Path!`](path.md): a lowercase name is a string, and anything else is a type. Each segment can
  declare parameters, as `@ShowerComponent.<'a, T> &'a T`. A parameter needs `?Sized` to match a
  type such as `str`.

Two kinds of groups stand for several paths:

| Group | Stands for | Example |
| --- | --- | --- |
| `[..]` | alternatives for one segment. The path can go on | `@app.[FooComponent, BarComponent].[u8, u16]` has four paths |
| `{..}` | alternatives for the rest of the path, which can differ in length | `@app.{FooComponent, BarComponent.{u8, u16}}` has three paths |

**Each key can have one entry.** Two entries conflict when some key matches both (`E0119`), with
the carets on the keys. A [conflicting wiring](../../errors/wiring/conflicting-wiring.md) is easy
to miss in these cases:

- **A path covers every longer path.** `@ComputerComponent.Eval` conflicts with
  `@ComputerComponent.Eval.u64`.
- **A parameter matches every type.** `<T> Wrapper<T>` conflicts with `Wrapper<u64>`, and
  `@ComputerComponent.<Code> Code.u64` with `@ComputerComponent.Eval`.
- **A statement is an entry too.** `open FooComponent;` conflicts with
  `FooComponent: FooProvider`, and `type Error = String;` with
  `ErrorTypeProviderComponent: UseType<String>`.

A slice as a key needs a second pair of brackets, `[[u8]]`, since `[u8]` is a list with one
element. An empty list or group gives no entry and no error, so that a `macro_rules!` can leave
one empty. A parameter of a key cannot have the name of one of the table (`E0403`), and the key
has to use it ([`E0207`](../../errors/wiring/unconstrained-generic.md)).

### Operators

The operator says what the context gets for the key:

| Entry | The context's provider for the key |
| --- | --- |
| `Key: Provider` | `Provider` |
| `Key -> Table` | the provider that `Table` has for the same key. `Table` needs an entry for it |
| `Key => @path` | the provider at `@path` in this table |

`Key: Table` and `Key -> Table` often have the same effect, because a type with a table is a
provider as well. With `:`, the bundle itself is the provider, and with `->`, the context takes
over the entry that the bundle has.

With `=>`, several components can share one entry:

```rust
delegate_components! {
    App {
        [FooComponent, BarComponent] => @shared,

        @shared: FooBarProvider,
    }
}
```

A redirect from a path keeps the rest of the path. After `@app => @mine`, the entry for
`@app.FooComponent` is looked up at `@mine.FooComponent`. The path behind `=>` takes neither
groups nor parameters.

### Statements

Statements stand before the first entry, in any order:

- **`type Error = anyhow::Error;`** [binds an abstract type](#binding-an-abstract-type-with-type).
- **`open FooComponent;`** [dispatches per type](#dispatching-per-type-with-open).
- **`namespace AppNamespace;`** [joins a namespace](cgp_namespace.md#joining-a-namespace), whose
  entries the table then has too.
- **`for <T, Provider> in Defaults { .. }`**
  [copies the entries](cgp_namespace.md#copying-entries-with-a-loop) of a namespace, or of the
  defaults that [`#[default_impl]`](../attributes/default_impl.md) registers.

### Attributes

A table that `new` declares takes a doc comment, which goes to the struct:

```rust
delegate_components! {
    /// The providers for the shapes of a drawing.
    new ShapeComponents {
        AreaCalculatorComponent: RectangleArea,
    }
}
```

Every other attribute is refused, with `unsupported attribute` at its place. That includes
`#[cfg]` on an entry, by choice: a context chooses its providers by its wiring, so write a second
context in place of a conditional entry. When an entry has to depend on a feature, put it into a
block of its own, and the `#[cfg]` on the macro call.

### Nested tables

**This is the legacy form of dispatch per type.** An entry declares a second table in place, inside
a wrapper:

```rust
delegate_components! {
    App {
        ShapeAreaCalculatorComponent: UseDelegate<new ShapeAreaComponents {
            Rectangle: AreaOfRectangle,
            Circle: AreaOfCircle,
        }>,
    }
}
```

The entry means the same as one with `UseDelegate<ShapeAreaComponents>`, beside a block
`new ShapeAreaComponents { .. }`. The component needs a
[`#[derive_delegate]`](../attributes/derive_delegate.md) for the wrapper, here
[`UseDelegate`](../providers/use_delegate.md). New code uses `open`, which needs neither.

The braces take a whole body, and these rules hold for what stands around them:

- **The wrapper is one name with the table as its only argument.** Import `UseDelegate`, and do
  not write a path.
- **The table's list declares its parameters,** without bounds, and with the kind of a const:
  `<const N: usize> ArrayKey<N>: UseDelegate<new ArrayTable<const N: usize> { .. }>`. A bare `N`
  would declare a type (`E0747`).
- **Every mistake in the syntax inside is reported at the table's name,** as ``expected `,` ``.
  The macro tries the nested form, and otherwise reads a type. Move the table into a block of its
  own to see the error.

### Refused forms

The parser refuses these forms, and its message often names another cause:

| Form | Message | Write instead |
| --- | --- | --- |
| a statement behind an entry | ``expected `:` `` at the name behind `open`; for a loop, a list that begins with ``expected one of: identifier, `fn` `` | the statement first |
| `open FooComponent, BarComponent;` | ``expected `;` `` | `open { FooComponent, BarComponent };` |
| `type Error = String,` | ``expected `;` `` | `type Error = String;` |
| `type app.Error = String;` | ``expected `=` `` | `type @app.Error = String;` |
| `type Error: Debug = String;` | ``expected `=` `` | `type Error = String;`, since the trait has the bound |
| `type @app.core = String;`, a path without a type | ``this path names no component; a `type` statement binds the key of an abstract type`` | the key at the end, as `type @app.core.Error = String;` |
| `@app.{Foo, Bar}.u8: P` | ``expected `:` `` | `@app.[Foo, Bar].u8: P` |
| `<T> [FooKey<T>, BarComponent]: P` | `expected square brackets` | `[<T> FooKey<T>, BarComponent]: P` |
| `<Foo as Trait>::Key: P`, also as a segment | ``expected `,` `` | an alias, `type Key = <Foo as Trait>::Key;` |
| a key from a module called `open` or `namespace` | ``expected `;` ``, or `expected identifier` | `self::open::FooComponent` |
| `<T> App<T> where T: Clone { .. }` | `expected curly braces` | `<T: Clone> App<T> { .. }` |
| a default of a parameter, `<T = u8>` | `invalid impl generics syntax` | no default |
| `pub new Name { .. }` | a list that begins with ``expected one of: `for` `` | `new Name { .. }` |
| two targets in one call | `unexpected token` | one call for each |

A name that no type has is the compiler's error, as an
[unresolved wiring name](../../errors/wiring/unresolved-wiring-name.md). A common cause is a
provider without `new`, or the name of the consumer trait as the key.

## Syntax Grammar

The macro takes one table:

```ebnf
DelegateComponents -> OuterAttribute* Generics? `new`? TargetType `{` TableBody `}`

TargetType    -> Type

TableBody     -> Statement* ( Mapping ( `,` Mapping )* `,`? )?

Statement     -> TypeStmt | OpenStmt | NamespaceStmt | ForStmt

TypeStmt      -> `type` Key `=` Type `;`

OpenStmt      -> `open` ( `{` ( Type ( `,` Type )* `,`? )? `}` | Type ) `;`

Mapping       -> NormalMapping
               | Key `->` ProviderValue
               | Key `=>` PathValue

NormalMapping -> Key `:` ProviderValue

Key           -> SingleKey | MultiKey | PathKey
SingleKey     -> Generics? Type
MultiKey      -> `[` ( SingleKey ( `,` SingleKey )* `,`? )? `]`
PathKey       -> Generics? `@` PathHead

PathHead      -> KeySegment ( `.` PathHead )?
               | `[` ( KeySegment ( `,` KeySegment )* `,`? )? `]` ( `.` PathHead )?
               | `{` ( PathHead ( `,` PathHead )* `,`? )? `}`

KeySegment    -> Generics? PathSegment

PathValue     -> `@` PathSegment ( `.` PathSegment )*

PathSegment   -> Type

ProviderValue -> Type
               | IDENTIFIER `<` `new` InnerTable `>`

InnerTable    -> IDENTIFIER BoundFreeGenerics? `{` TableBody `}`
```

`NamespaceStmt` and `ForStmt` are defined by [`cgp_namespace!`](cgp_namespace.md#syntax-grammar),
and `PathValue` is the path of [`Path!`](path.md). `Generics` takes bounds and no defaults.
`BoundFreeGenerics` is a list of lifetimes, types, and `const N: usize`, with neither.

`cgp_namespace!` and [`delegate_and_check_components!`](delegate_and_check_components.md) take the
same body.

## Expansion

An entry becomes two impls for the target. The first one is the entry of the table, and the second
one passes on what the provider requires, so that an error can name it:

```rust
impl DelegateComponent<AreaCalculatorComponent> for Rectangle {
    type Delegate = RectangleArea;
}

impl<__Context__, __Params__: ?Sized>
    IsProviderFor<AreaCalculatorComponent, __Context__, __Params__> for Rectangle
where
    RectangleArea: IsProviderFor<AreaCalculatorComponent, __Context__, __Params__>,
{}
```

[`DelegateComponent`](../traits/delegate_component.md) and
[`IsProviderFor`](../traits/is_provider_for.md) describe the two traits, and
[`#[cgp_component]`](cgp_component.md#expansion) the impls that read the table. `new` also gives
`pub struct Name;`, with a `PhantomData` field when it has parameters.

The other forms change the key and the `Delegate`. A key with several elements repeats both impls
for each:

| Form | Key | `Delegate` |
| --- | --- | --- |
| `Key -> Table` | `Key` | `<Table as DelegateComponent<Key>>::Delegate`, with the bound `Table: DelegateComponent<Key>` |
| `Key => @path` | `Key` | `RedirectLookup<App, Path!(@path)>` |
| `type Key = T;` | `Key` | `UseType<T>`, with the bound `Key: IsTypeComponent` |
| `open FooComponent;` | `FooComponent` | `RedirectLookup<App, Path!(@FooComponent)>`, as for `FooComponent => @FooComponent` |
| `@FooComponent.u8: P` | `PathCons<FooComponent, PathCons<u8, __Wildcard__>>` | `P` |
| `@app => @mine` | `PathCons<Symbol!("app"), __Wildcard__>` | `RedirectLookup<App, PathCons<Symbol!("mine"), __Wildcard__>>` |

`__Wildcard__` is a parameter of the impl. It makes a path cover every longer one, and carries the
rest of the path over in a redirect. [`RedirectLookup`](../providers/redirect_lookup.md) adds the
component's type parameters to the path, and looks it up in the table.
[`cgp_namespace!`](cgp_namespace.md#expansion) shows the impls of `namespace` and `for`.

The bound of a `type` statement stands on the first impl alone, so that the compiler reports a
wrong key once:

```rust
impl DelegateComponent<Error> for App
where
    Error: IsTypeComponent,
{
    type Delegate = UseType<anyhow::Error>;
}

impl<__Context__, __Params__: ?Sized> IsProviderFor<Error, __Context__, __Params__> for App
where
    UseType<anyhow::Error>: IsProviderFor<Error, __Context__, __Params__>,
{}
```

## Known issues

- **A `new` table takes no unsized parameter.** Severity: low. Confidence: confirmed.
  `<T: ?Sized> new BoxComponents<T>` fails with `E0277`, although the bound is in the list. The
  macro writes the arguments of the target as the struct's parameters, and looks up only which
  ones are consts. For the same reason, `new ByteComponents<u8>` declares a parameter called `u8`
  in place of an error. Declare the struct by hand. A fix starts at `DelegateTable::eval`.

## Known limitations

- **A table cannot have a default beside its exceptions.** An entry for every type and one for a
  single type conflict, as [the rules on keys](#keys) say. Rust has no rule by which the more
  specific impl wins, as
  [What a table cannot do](../../concepts/type-level-tables.md#what-a-table-cannot-do) shows.
  Write an entry for each type, or copy the defaults with a loop from a namespace that lacks the
  exceptions.
- **A `type` statement does not refuse a wrong key that names a parameter,** as
  `type <T> Other<T> = Vec<T>;`, or `type Other<T> = u8;` in a table over `T`. Rust does not check
  a bound of an impl that depends on the impl's parameters. The statement then has no effect, and
  the error appears where the abstract type is used. A refusal would need another form of the
  bound in the expansion. [`delegate_and_check_components!`](delegate_and_check_components.md)
  reports the key, unless its check is skipped.
