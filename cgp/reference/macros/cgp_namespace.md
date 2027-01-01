# `cgp_namespace!`

`cgp_namespace!` defines a [namespace](../../concepts/namespaces.md): a wiring table with a name,
which any number of contexts can join and other namespaces can inherit.

## Purpose

The macro writes the trait that holds the namespace's entries, and one impl of it for each entry.
A context that joins gets all entries at once, and supplies the providers that the namespace
leaves open. [Namespaces](../../concepts/namespaces.md) explains how a lookup goes through one,
and why a [binding is final](../../concepts/namespaces.md#bindings-are-final).
[Organizing wiring with namespaces and prefixes](../../guides/namespaces-and-prefixes.md) says
when to use one.

Entries can also come from outside the macro. [`#[prefix]`](../attributes/prefix.md) registers a
component, and [`#[default_impl]`](../attributes/default_impl.md) a provider.

This document also covers the two statements that read a namespace,
[`namespace`](#joining-a-namespace) and [`for`](#copying-entries-with-a-loop). They stand in the
body of [`delegate_components!`](delegate_components.md).

## Syntax

A header names the namespace, and a body in braces has the entries:

```rust
cgp_namespace! {
    new AppNamespace: DefaultNamespace {
        @app.GreeterComponent: GreetHello,
        @cgp.core.error => @app.error,
    }
}
```

### The header

The header has these parts:

- **`new`** declares the namespace. Without it, the macro only adds entries to a namespace that is
  declared elsewhere, whose name has to be in scope. With a parent, the [marker
  struct](#expansion) has to be in scope too. A crate can add entries to its own namespaces in
  this way, and to another crate's only for [keys that it
  owns](../../concepts/namespaces.md#a-table-written-from-the-keys-side).
- **The name** becomes a public trait. It can have parameters, as
  [generic namespaces](#generic-namespaces) describes.
- **`: Parent`** inherits every entry of another namespace, which can be written by a path and
  with arguments. The new namespace adds entries for keys that the parent does not answer.

Without entries, the braces can be left out, as in
`cgp_namespace! { new AppNamespace: DefaultNamespace }`. The header takes no visibility and no
attribute.

### Entries

An entry has a key and one of two operators:

- **`:` binds the key to a provider,** as in `delegate_components!`.
- **`=>` redirects the key to a path,** written as in [`Path!`](path.md). The lookup goes on at
  that path, in the table of the context that joins.

A redirect from a path applies to everything below it. `@cgp.core.error => @app.error` moves all
of CGP's error components, so that a context wires the raiser at `@app.error.raiser`.

The body has the grammar of [`delegate_components!`](delegate_components.md#syntax), with its
lists, path groups, and generic keys. The other forms work too, and are rarely needed in a
namespace:

| Form | In a namespace |
| --- | --- |
| `type Key = T;` | binds an abstract type for every context that joins, as [in a table](delegate_components.md#binding-an-abstract-type-with-type) |
| `Key -> Table` | binds the key to the provider that `Table` has for it |
| `open Component;` | the same as `Component => @Component` |
| `for <K, V> in Other { .. }` | copies the entries of another namespace |
| `namespace Other;` | answers every key of `Other`, but no entry can stand beside it (`E0119`). Write `: Other` in the header instead |
| `UseDelegate<new Inner { .. }>` | the legacy form of a nested table, which every joining context then shares |

An attribute on an entry is rejected.

### Generic namespaces

A list before `new` declares the parameters, and the name repeats them:

```rust
cgp_namespace! {
    <T> new ListNamespace<T> {
        GreeterComponent: GreetHello,
        Vec<T>: ShowWithDebug,
    }
}

cgp_namespace! {
    new ByteNamespace: ListNamespace<u8>
}

delegate_components! {
    App {
        namespace ByteNamespace;
    }
}
```

A loop and a parent take arguments, as `in ListNamespace<u8>` and `: ListNamespace<u8>`. The
`namespace` statement does not, so a context joins a generic namespace through one that inherits
it, as `App` does here.

### Joining a namespace

`namespace AppNamespace;` in the table of a context joins the namespace. The context then has an
answer for each key that the namespace answers:

```rust
use cgp::core::error::error_type_provider::Error;

delegate_components! {
    App {
        namespace AppNamespace;

        type @app.error.Error = String;
    }
}
```

These rules hold for the statement:

- **The name stands alone,** so import a namespace of another module first.
- **A context joins one namespace.** The entries of a second one can be copied with a loop, when
  its keys are types that fit into a path.
- **An entry of the context adds to the namespace.** One for a key that the namespace answers
  conflicts with it, as a
  [namespace override conflict](../../errors/wiring/namespace-override-conflict.md).
- **A direct impl can stand beside the namespace,** as `impl CanGreet for App`, while nothing binds
  a provider at the path of the component. With a provider there, the two conflict (`E0119`).
  Without one, a check of the component still fails, since it asks for the entry.

A route compiles without a provider at its end, and a check then reports an [unregistered
namespace path](../../errors/checks/unregistered-namespace-path.md). So [check the
wiring](../../concepts/namespaces.md#checking-the-wiring). A bundle that is keyed by paths has to
[join the namespace
itself](../../concepts/aggregate-providers.md#aggregate-providers-behind-namespace-paths).

### Copying entries with a loop

A `for` loop reads the entries of a namespace, and writes one of its own for each:

```rust
cgp_namespace! {
    new DefaultShowers {
        [String, u64]: ShowWithDisplay,
    }
}

delegate_components! {
    App {
        namespace DefaultNamespace;

        for <T, Provider> in DefaultShowers {
            @app.ShowerComponent.T: Provider,
        }

        @app.ShowerComponent.bool: ShowWithDebug,
    }
}
```

The first variable stands for the key, and the second for its provider. The source after `in` is a
namespace or another [lookup trait](../traits/default_namespace.md), such as
`DefaultImpls1<ShowerComponent>`, which has the defaults of `#[default_impl]`. The table of a
`delegate_components!` is no source.

The body takes entries with `:` alone:

- **The key** has to name the first variable. For a component with several type parameters, the
  other segments stand beside it, as `@app.ConverterComponent.T.u64`.
- **The value** is any provider, and usually names the second variable. A loop can wrap each
  provider, as in `@app.ShowerComponent.T: ShowInBrackets<Provider>`.

A `where` clause after the source limits the loop to the keys that meet it:

```rust
for <T, Provider> in DefaultShowers where T: Clone {
    @app.ShowerComponent.T: Provider,
}
```

The context can have an entry of its own for a type that the clause leaves out, if its crate owns
the type or the trait of the bound. Otherwise the entry conflicts with the loop (`E0119`). With
`where T: Copy`, for example, an entry for `String` is rejected, because the standard library could
implement `Copy` for it later.

These mistakes are compile errors:

| Mistake | Error |
| --- | --- |
| a key without the variable, as `@app.ShowerComponent.String: Provider` | `E0207`, or [`[CGP-E017]`](../../errors/wiring/unconstrained-generic.md) from `cargo cgp check` |
| an entry of the table for a key that the loop copies | `E0119`, or [`[CGP-E011]`](../../errors/wiring/conflicting-wiring.md) |
| two loops with the same form of key, also when they copy different keys | `E0119`, or [`[CGP-E010]`](../../errors/wiring/conflicting-wiring.md) |
| the bare variable as the key, `T: Provider`, beside a `namespace` statement | `E0119`, an [overlapping forwarding](../../errors/wiring/namespace-forwarding-conflict.md) |

## Syntax Grammar

The macro takes a header and an optional table:

```ebnf
CgpNamespace    -> Generics? `new`? NamespaceName ( `:` ParentNamespace )? ( `{` TableBody `}` )?

NamespaceName   -> IDENTIFIER GenericArgs?
ParentNamespace -> TypePath GenericArgs?
```

`TableBody` is the production of [`delegate_components!`](delegate_components.md#syntax-grammar).
Two of its statements are defined here:

```ebnf
NamespaceStmt -> `namespace` IDENTIFIER `;`

ForStmt       -> `for` `<` IDENTIFIER `,` IDENTIFIER `>` `in` TypePath GenericArgs? WhereClause?
                 `{` ( NormalMapping ( `,` NormalMapping )* `,`? )? `}`
```

`NormalMapping` is an entry with `:`.

## Expansion

`new AppNamespace` declares a trait for the entries, and a marker struct:

```rust
pub struct __AppNamespaceComponents;

pub trait AppNamespace<__Table__> {
    type Delegate;
}
```

Each entry is an impl of the trait for its key. The parameter `__Table__` stands for the table of
the context that joins:

```rust
// @app.GreeterComponent: GreetHello
impl<__Table__, __Wildcard__> AppNamespace<__Table__>
    for PathCons<Symbol!("app"), PathCons<GreeterComponent, __Wildcard__>>
{
    type Delegate = GreetHello;
}

// @cgp.core.error => @app.error
impl<__Table__, __Wildcard__> AppNamespace<__Table__>
    for PathCons<
        Symbol!("cgp"),
        PathCons<Symbol!("core"), PathCons<Symbol!("error"), __Wildcard__>>,
    >
{
    type Delegate = RedirectLookup<
        __Table__,
        PathCons<Symbol!("app"), PathCons<Symbol!("error"), __Wildcard__>>,
    >;
}
```

A path key ends in `__Wildcard__`, so it covers every longer path. A redirect from a path passes
the rest of it on, and one from a component's marker ends in `Nil`.
[`RedirectLookup`](../providers/redirect_lookup.md) then looks the path up in the table.

A `type` statement gives one impl as well, with [the bound that its key is that of an abstract
type](../traits/is_type_component.md#behavior). For `type Label = String;`, it reads:

```rust
impl<__Table__> AppNamespace<__Table__> for Label
where
    TypeKey<Label>: Sized,
{
    type Delegate = UseType<String>;
}
```

`: DefaultNamespace` adds one impl for every key that the parent answers:

```rust
impl<__Table__, __Key__, __Value__> AppNamespace<__Table__> for __Key__
where
    __Key__: DefaultNamespace<__AppNamespaceComponents>,
    __Key__: DefaultNamespace<__Table__, Delegate = __Value__>,
{
    type Delegate = __Value__;
}
```

The second bound takes the parent's answer. The first one lets the namespace have entries of its
own: without it, the compiler rejects each of them beside this impl.
[The marker struct](../../implementation/entrypoints/cgp_namespace.md#the-marker-struct) gives the
reason.

The two statements that read a namespace write the same kind of impl for the context.
`namespace AppNamespace;` gives:

```rust
impl<__Key__, __Value__> DelegateComponent<__Key__> for App
where
    __Key__: AppNamespace<App, Delegate = __Value__>,
{
    type Delegate = __Value__;
}
```

A loop has its own key in place of `__Key__`, and the bound on its variable. Like every entry of a
table, both also get an impl of [`IsProviderFor`](../traits/is_provider_for.md).

## Examples

The namespace binds the greeter for every context that joins, and leaves the farewell open:

```rust
use cgp::prelude::*;

#[cgp_component(Greeter)]
#[prefix(@app in DefaultNamespace)]
pub trait CanGreet {
    fn greet(&self) -> String;
}

#[cgp_component(Leaver)]
#[prefix(@app in DefaultNamespace)]
pub trait CanLeave {
    fn leave(&self) -> String;
}

#[cgp_impl(new GreetHello)]
impl Greeter {
    fn greet(&self, #[implicit] name: &str) -> String {
        format!("Hello, {name}!")
    }
}

#[cgp_impl(new LeaveQuietly)]
impl Leaver {
    fn leave(&self) -> String {
        "...".to_owned()
    }
}

cgp_namespace! {
    new AppNamespace: DefaultNamespace {
        @app.GreeterComponent: GreetHello,
    }
}

#[derive(HasField)]
pub struct App {
    pub name: String,
}

delegate_components! {
    App {
        namespace AppNamespace;

        @app.LeaverComponent: LeaveQuietly,
    }
}

check_components! {
    App {
        GreeterComponent,
        LeaverComponent,
    }
}
```

Another context can join `AppNamespace` with another provider for the farewell.
[`#[default_impl]`](../attributes/default_impl.md#examples) has a complete example of a loop.

## Known issues

- **The `namespace` statement takes neither a path nor arguments.** Severity: low. Confidence:
  confirmed. `namespace presets::AppNamespace;` and `namespace ListNamespace<u8>;` fail with
  ``expected `;` ``. Both should work, as they do in a loop and for a parent. Import the name, or
  inherit the generic namespace. A fix starts at `NamespaceDelegateStatement`, which reads an
  identifier.
- **A generic namespace takes only sized types and lifetimes.** Severity: low. Confidence:
  confirmed. `<const N: usize> new Ns<N>` fails with ``expected `,` `` at the first entry that
  uses `N`, and `<T: ?Sized> new Ns<T>` with `E0277`. The macro writes the arguments of the name
  as the trait's parameters, without looking up their kinds. So a name that the list does not
  declare, as in `new Ns<u32>`, becomes a parameter called `u32`. A fix starts at
  `NamespaceTable::build_item_trait`.
- **An unsized key is neither inherited nor copied.** Severity: low. Confidence: confirmed. An
  entry `str: ShowWithDisplay` works in its own namespace, but a namespace that inherits it and a
  loop pass it by. The check then reports missing wiring for the key. The key's parameter in both
  impls lacks `?Sized`. Write an entry at a path, as `@app.ShowerComponent.str`, which is
  inherited. A fix starts at `EvaluatedForEntry::eval_entry`.
- **A table in place of a namespace is reported on the whole call.** Severity: low. Confidence:
  confirmed. When `Shapes` is a struct with a table of `delegate_components!`,
  `namespace Shapes;`, a loop `in Shapes`, and a parent `: Shapes` fail with
  ``E0404: expected trait, found struct `Shapes` ``, and no line is marked. A name that does not
  exist is marked where it stands (`E0405`). Look for the struct's name in the call. A fix would
  give the generated bound the place of the name.

## Known limitations

- **A binding cannot be replaced,** neither by a context nor by a namespace that inherits it. Rust
  has no rule by which one of two overlapping impls wins.
  [Bindings are final](../../concepts/namespaces.md#bindings-are-final) shows how to leave a
  choice open.
- **A context cannot join two namespaces.** Each `namespace` statement is an impl for every key,
  and so is a loop whose key is the bare variable. The compiler rejects two of them as an
  [overlapping forwarding](../../errors/wiring/namespace-forwarding-conflict.md), also when no key
  is in both.
- **A cycle of parents is reported by the compiler.** The macro rejects `new A: A` and
  `new A: self::A`. It sees one namespace at a time, so it accepts `new A: B` beside `new B: A`.
  Stable Rust then reports `E0275` at both definitions. The newer trait solver, which `cargo-cgp`
  uses, reports it where a context that joins one of them is checked or used. The
  [namespace inheritance cycle](../../errors/wiring/namespace-inheritance-cycle.md) has both
  forms.
