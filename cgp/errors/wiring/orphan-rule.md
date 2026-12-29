# Orphan-rule violation

A crate adds wiring to a namespace or a type of another crate, for a key that is not its own
either. The macro writes an impl of a foreign trait for a foreign type, which Rust's
[orphan rule](../rust-codes.md#the-orphan-rule) forbids. The expansion fails with `E0210`, or with
`E0117`.

## What triggers it

An entry of a namespace is an impl of the namespace's trait for the key,
`impl<Table> AppNamespace<Table> for Key`. The orphan rule accepts it when the crate defines the
namespace, the key, or a type in the namespace's arguments, as the component in
`DefaultImpls1<ShowerComponent>`. These registrations into the namespace of another crate fail:

```rust
// By the path of a component with a prefix.
#[cgp_impl(new AnnounceQuietly)]
#[default_impl(@app.AnnouncerComponent in AppNamespace)]
impl Announcer { /* … */ }

// By the key of another crate's component without a prefix.
#[cgp_impl(new LeaveQuietly)]
#[default_impl(LeaverComponent in AppNamespace)]
impl Leaver { /* … */ }

// By a type of another crate, for another crate's component.
#[cgp_impl(new ShowString)]
#[default_impl(String in DefaultImpls1<ShowerComponent>)]
impl Shower<String> { /* … */ }

// By an entry of a `cgp_namespace!` block without `new`, which adds to an existing namespace.
cgp_namespace! {
    AppNamespace {
        LeaverComponent => @foo,
    }
}
```

What counts as the crate's own depends on the kind of key:

| Key | Its own when |
| --- | --- |
| a path, as `@app.AnnouncerComponent` | never, since a path is a type of CGP's, also when it holds a component or a type of the crate |
| a component's key, as `LeaverComponent` | the crate defines the component |
| a type in `DefaultImpls1<ShowerComponent>` | the crate defines the type or the component. `Vec<Local>` is a type of another crate, and `Box<Local>` counts as `Local` |

**A wiring table on a type of another crate** meets the same rule.
`delegate_components! { Vec<u8> { … } }` compiles for a component of the program's own, when the
entry names the component's key itself. It fails for a component of another crate and for a path,
so `open` and a joined namespace do not work on such a type.

## The raw diagnostic

The cause is **present, but in terms of the generated impl**: the message names a parameter that
the program never wrote. What to do about it depends on who owns which crate, which the error does
not say. The parameter and the caret tell the constructs apart:

| Construct | Error on stable Rust | Caret |
| --- | --- | --- |
| `#[default_impl]` | `E0210` on `__Components__` | the `#[cgp_impl]` attribute |
| `cgp_namespace!` without `new` | `E0210` on `__Table__` | the whole call, once for all of its entries |
| an impl of the namespace by hand, as `impl AppNamespace<()> for LeaverComponent` | `E0117` | the impl |
| an entry of a table on a foreign type | `E0117`, with a label on the type and one on the key, and an `E0210` on `__Context__` | the key, and the whole call |
| a namespace that a table on a foreign type joins | `E0210` on `__Key__` | the whole call |

Each `E0210` reads "type parameter `…` must be used as an argument to some local type". Its notes
give the rule: "only traits defined in the current crate can be implemented for a type parameter".

## How cargo-cgp presents it

`cargo-cgp` names the namespace and the key, and keeps the caret and rustc's code:

```text
error[E0210]: [CGP-E022] cannot register the foreign path `@app.AnnouncerComponent` into the foreign namespace `AppNamespace`
```

The key reads as a path, as `` component `LeaverComponent` ``, or as `` type `String` ``. A
reference stands there without its lifetime, as `&str`. The `help` depends on the construct:

- **For a registration,** it asks to key it on a component of this crate, or to register it from
  the crate that defines the namespace. The first half cannot help a path. For a type in
  `DefaultImpls1`, neither half does, since CGP defines that namespace.
  [Resolving it](#resolving-it) has what works.
- **For `cgp_namespace!` without `new`,** it asks for a new namespace that inherits the foreign
  one. The message names the first of the entries.

These errors stay as rustc wrote them:

- **A table on a type of another crate,** with both of its errors
  ([`orphan_registration_beside_foreign_table`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/orphan-rule/orphan_registration_beside_foreign_table.rs)).
- **A registration by a type or a component's key beside another failing registration** in the
  crate. The tool cannot tell which of them its caret means. The caret is still on the attribute
  to change. A registration by a path is always worded
  ([`two_orphan_registrations`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/orphan-rule/two_orphan_registrations.rs)).

An orphan impl that registers nothing, such as `Display` for a type of another crate, is no error
of this class.

## Resolving it

- **For a path or a component's key,** define a namespace of your own that inherits the foreign
  one, and join it in the contexts. It takes the entry in its body, or by
  `#[default_impl(… in MyNamespace)]`:

  ```rust
  cgp_namespace! {
      new MyNamespace: AppNamespace {
          @app.AnnouncerComponent: AnnounceQuietly,
      }
  }
  ```

- **For a type in `DefaultImpls1<ShowerComponent>`,** register it in the crate that defines the
  component. From another crate, wire the type in the context or in a namespace of your own.
- **For a component of your own,** leave out the prefix and register its key, as
  `#[default_impl(LocalComponent in AppNamespace)]`. A prefix in that namespace already gives the
  key its route, so the registration would be a [namespace
  override](namespace-override-conflict.md).
- **For a table on a foreign type,** use a component of your own, or wrap the type in a struct of
  your own and wire that.

The [namespaces guide](../../guides/namespaces-and-prefixes.md) shows how to divide wiring between
crates.
