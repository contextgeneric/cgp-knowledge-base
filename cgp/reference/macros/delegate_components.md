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
  `FooComponent: FooProvider`.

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

Statement     -> OpenStmt | NamespaceStmt | ForStmt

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
| `open FooComponent;` | `FooComponent` | `RedirectLookup<App, Path!(@FooComponent)>`, as for `FooComponent => @FooComponent` |
| `@FooComponent.u8: P` | `PathCons<FooComponent, PathCons<u8, __Wildcard__>>` | `P` |
| `@app => @mine` | `PathCons<Symbol!("app"), __Wildcard__>` | `RedirectLookup<App, PathCons<Symbol!("mine"), __Wildcard__>>` |

`__Wildcard__` is a parameter of the impl. It makes a path cover every longer one, and carries the
rest of the path over in a redirect. [`RedirectLookup`](../providers/redirect_lookup.md) adds the
component's type parameters to the path, and looks it up in the table.
[`cgp_namespace!`](cgp_namespace.md#expansion) shows the impls of the two other statements.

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
