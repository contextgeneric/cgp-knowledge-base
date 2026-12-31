# `delegate_and_check_components!`

`delegate_and_check_components!` wires a context as [`delegate_components!`](delegate_components.md)
does, and checks each entry as [`check_components!`](check_components.md) does.

## Purpose

Wiring is lazy, so an entry whose provider lacks something compiles. This macro derives a check from
each entry, so that nobody can forget one:

```rust
use cgp::prelude::*;

#[cgp_component(Greeter)]
pub trait CanGreet {
    fn greet(&self) -> String;
}

#[cgp_impl(new GreetHello)]
impl Greeter {
    fn greet(&self, #[implicit] name: &str) -> String {
        format!("Hello, {name}!")
    }
}

#[derive(HasField)]
pub struct Person {
    pub name: String,
}

delegate_and_check_components! {
    Person {
        GreeterComponent: GreetHello,
    }
}
```

Without the field `name`, the entry fails with an error that names the field.

The macro suits basic wiring, and a first context. It [checks plain entries and `type` statements
alone](#entries-without-a-check). Once a table has `open`, a namespace, or paths, use
`delegate_components!` with a separate `check_components!`.

Never use it for an
[aggregate provider](../../concepts/aggregate-providers.md#checking-an-aggregate-as-a-context), a
table that other contexts delegate to. It would check the bundle as a context, and pass without a
meaning or blame the bundle for a missing field.

## Syntax

The input is one table of `delegate_components!`, with a generic list and `new` where that macro
takes them. It takes neither a second table nor a `where` clause.

### Parameters of a component

**`#[check_params(...)]` gives the parameters to check** for a component that has type parameters.
Each one is a check of its own, and several parameters of one component stand in a tuple:

```rust
delegate_and_check_components! {
    MyApp {
        #[check_params(Rectangle, Circle)]
        AreaCalculatorComponent: ShapeArea,

        #[check_params((Rectangle, f64))]
        TransformerComponent: ScaleShape,
    }
}
```

Without the attribute, the component is checked at `()`, which is
[right only for a component without parameters](check_components.md#parameters). The attribute
declares no generic parameters. It can name those of the key and of the table, and a borrow without
a named lifetime, as `&Rectangle`.

### Abstract types

**A [`type` statement](delegate_components.md#binding-an-abstract-type-with-type) is checked like
the entry that it stands for,** so a type that misses the bound of the abstract type fails here.
The attributes stand in front of `type`:

```rust
delegate_and_check_components! {
    App {
        type Width = u32;

        #[check_params(u8, u16)]
        type Label = String;
    }
}
```

An abstract type with one type parameter passes the check at `()`, since `UseType` serves every
argument. Name the parameters where the trait has several of them, or a lifetime.

A wrong key fails the check as well, so the key gets more errors than the statement's own.

### Entries without a check

**`#[skip_check]` wires an entry without a check,** for a component that is checked elsewhere:

```rust
delegate_and_check_components! {
    Rectangle {
        PerimeterCalculatorComponent: RectanglePerimeter,

        #[skip_check]
        AreaCalculatorComponent: ScaledArea<RectangleArea>,
    }
}

check_components! {
    #[check_providers(RectangleArea, ScaledArea<RectangleArea>)]
    Rectangle {
        AreaCalculatorComponent,
    }
}
```

**These forms are wired and get no check, without a message:**

- an entry whose key is a path, as `@app.GreeterComponent: GreetHello`
- a redirect, `=>`
- the statements `open`, `namespace`, and `for`, and a `type` statement whose key is a path

Every other entry is checked, with `:`, with `->`, or as a `type` statement, and with one key or a
list of keys. An empty `#[check_params()]` also skips the check, so write `#[skip_check]` where
that is meant.

### Attributes on lists

An entry has one of the two attributes at most. In a list of keys, they can stand on the list and on
a key inside it. The parameters of both are then joined:

```rust
delegate_and_check_components! {
    MyApp {
        #[check_params(Rectangle)]
        [
            #[check_params(Circle)]
            AreaCalculatorComponent, // checked at `Rectangle` and `Circle`
            RotatorComponent,        // checked at `Rectangle`
        ]: UseShape,
    }
}
```

A parameter that stands at both places is checked twice, which fails with `E0119`. A `#[skip_check]`
at one place and `#[check_params]` at the other is an error. So is either attribute on an entry that
gets no check.

### The check trait

The generated trait is called `__CanUse` with the context's name, as `__CanUsePerson`.
`check_components!` takes `__CheckPerson`, so both macros can stand in one module.
`#[check_trait(Name)]` on the table sets another name. A context that is not a path, as
`&'a Person`, [needs it](check_components.md#attributes).

### Keys with parameters

A key can declare generic parameters, as `<I> FooComponent<I>: AnyFoo`, and the check then covers
every `I`. For a component whose marker carries the trait's own parameter, name it as the parameter
too, with `#[check_params(I)]`. At `()`, the check fails.

## Syntax Grammar

The body is the table of [`delegate_components!`](delegate_components.md), with these attributes:

```ebnf
DelegateAndCheck -> TableAttr? Generics? `new`? TargetType `{` TableBody `}`

TableAttr        -> `#` `[` `check_trait` `(` IDENTIFIER `)` `]`

TableBody        -> CheckedStatement* ( CheckedMapping ( `,` CheckedMapping )* `,`? )?

CheckedStatement -> EntryAttr? TypeStmt      // the other statements take no attribute
                  | Statement

CheckedMapping   -> EntryAttr? Mapping       // Mapping and Statement: see delegate_components!

EntryAttr        -> `#` `[` `check_params` `(` ( Type ( `,` Type )* `,`? )? `)` `]`
                  | `#` `[` `skip_check` `]`
```

An `EntryAttr` stands on a single key, on a list of keys, or on a key in the list, and only before
`:` or `->`. For a `type` statement, it stands in front of `type`, or on a key in its list.

## Expansion

The macro emits the impls of [`delegate_components!`](delegate_components.md#expansion), and then a
check trait with an impl for each check:

```rust
trait __CanUsePerson<__Component__, __Params__: ?Sized>:
    CanUseComponent<__Component__, __Params__>
{}

impl __CanUsePerson<GreeterComponent, ()> for Person {}
```

This is the output of a separate [`check_components!`](check_components.md#expansion), apart from
the trait's name. The generic parameters of the table and of a key stand on the check's impl too.

## Known limitations

- **Only plain entries and `type` statements with a plain key are checked.** The macro cannot tell
  which segments of a path are parameters of a component, nor which components a namespace or a
  loop brings. For a redirect whose key is a component, a check would be possible, and the macro
  has none yet. It does not judge the rest of the table, so a wrong provider behind such an entry
  shows at its first use. Use `delegate_components!` with a separate
  [`check_components!`](check_components.md), which names the component and its parameters.
- **An attribute on a key inside a nested table has no effect.** The macro reads the attributes of
  the outer keys alone. So this entry is in the table although its condition is false:

  ```rust
  delegate_and_check_components! {
      App {
          #[check_params(Rectangle)]
          AreaCalculatorComponent: UseDelegate<new AreaCalculators {
              #[cfg(any())]
              Rectangle: RectangleArea,
          }>,
      }
  }
  ```

  CGP's macros do not support `#[cfg]`, and a nested table is the legacy way to dispatch, so the
  macro has no check for this case. [`delegate_components!`](delegate_components.md) rejects such an
  attribute. To choose entries by a condition, wire a context for each choice.
