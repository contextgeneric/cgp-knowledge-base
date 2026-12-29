# Unconstrained generic

A per-entry generic parameter appears only in the provider value and never reaches the key, so the
generated impl leaves the parameter unconstrained and the compiler rejects it with `E0207`.

## What triggers it

An entry in a wiring table may introduce its own generic parameters, but a per-entry generic is
well-formed only when it reaches the *key*, where `DelegateComponent<Key<…>>` binds it. Writing one
that appears only in the provider value never binds it, and CGP lowers the entry faithfully rather
than second-guessing it, so the compiler rejects the free parameter exactly as it would a
hand-written impl with an unused parameter. The same holds for an entry in
`delegate_and_check_components!`, and for one in a `cgp_namespace!` body, which lowers to an impl of
the namespace's lookup trait for its key.

```rust
delegate_components! {
    Person {
        <T> GreeterComponent: GreetWith<T>, // T is in the value, never the key
    }
}
// lowers to an impl with an unconstrained parameter:
impl<T> DelegateComponent<GreeterComponent> for Person {
    type Delegate = GreetWith<T>; // T constrains nothing
}
```

The same shape arises in more places. A *generic* provider registered as a per-type default with
`#[default_impl]` leaves its parameter unbound when the key does not name it, since the registration
copies the provider impl's parameters. A `for <T, Provider> in Table` loop in `delegate_components!`
whose key does not mention `T` leaves both variables unbound, since only the key binds `T` and only
`T` binds `Provider`. A [`#[cgp_computer]`](../../reference/macros/cgp_computer.md) function whose
type parameter appears only in its return type is rejected at expansion, since the macro sees the
whole signature. The macro accepts one that another bound names, because a bound can determine it,
so `fn convert<T, I: Into<T>>(value: I) -> T` reaches the compiler and fails with `E0207` twice, on
the `T`.

## The raw diagnostic

This section describes what plain `cargo check` prints, the fallback when `cargo-cgp` is not on
hand; [How cargo-cgp presents it](#how-cargo-cgp-presents-it) below covers the readable form. The
compiler reports **`E0207`**, "the type parameter `T` is not constrained by the impl trait, self
type, or predicates", with the caret on the `<T>` the user wrote in the entry. The class is
well-localized rather than cascading, but it is not quite a single line: the entry lowers into more
than one generated position carrying `T`, so the same `E0207` prints twice, each with a different
`help:`: one offering to move `T` onto the `Person` type, one to remove the unused parameter. Both
carets land on the same `<T>` and name the same cause, so there is no note chain and nothing to
trace. Neither suggestion compiles: `Person<T>` leaves the struct's parameter unused, and removing
`<T>` leaves `GreetWith<T>` naming an undeclared type. The count depends on the impls the entry
lowers to: `delegate_and_check_components!` adds a check impl, so it prints three, and a
`cgp_namespace!` entry lowers to one impl, so it prints once, with a suggestion to make the
component generic. An entry whose parameter appears nowhere prints once, with only the help to
remove it, which is the right fix there.

An impl parameter must be determined by the impl, since nothing else tells the compiler which `T`
the impl is for ([RFC
447](https://github.com/rust-lang/rfcs/blob/master/text/0447-no-unused-impl-parameters.md)). Here
`T` reaches only the `Delegate` value, `GreetWith<T>`, and `DelegateComponent<GreeterComponent>`
names no `T`. [Parameters of an impl](../rust-codes.md#parameters-of-an-impl) says which places
determine a parameter.

## Where the root cause is

The root cause is **present and precise**: the caret sits on the offending generic parameter, and
the message states exactly why it is rejected. This is the most localized class in the catalog: the
diagnostic needs no tracing and hides nothing. The raw message lacks the CGP-specific remedy: it
describes the constraint in impl terms rather than in terms of the wiring entry, and its
suggestions do not compile.

## How cargo-cgp presents it

`cargo-cgp` rewrites the per-entry generic into one **`[CGP-E019]`** in place of rustc's errors,
whichever table holds the entry:
``[CGP-E019] the entry for `GreeterComponent` in the wiring of `Person` binds `T`, but its key does not use it``,
with the caret on `T` and a `help:` to write a concrete type in place of `T` in `GreetWith<T>` and
remove `T` from the entry's generic parameters. rustc's two suggestions are dropped, since neither
compiles. The headline names every parameter the key leaves out (``binds `T` and `U` ``), and a
`cgp_namespace!` entry by its namespace (``in the namespace `AppNamespace` ``). The help adapts to
what uses the parameter: it is only to remove the parameter when nothing in the entry uses it, and
it points at where the entry uses it when that is not a plain provider, such as the table a `->`
entry forwards to. In a `for` loop whose key binds its key variable, the table's bound binds the
provider variable, whether the entry uses it or not. So the entry's own parameter is named alone.

What the help asks for follows from the kind of each parameter: a concrete type, a value in place of
a const parameter, and a lifetime such as `'static`. One help covers parameters of several kinds. A
lifetime is among them only when the entry's value uses it, since rustc accepts one that nothing
uses. rustc prints a reference without its lifetime, so for a provider such as `GreetWith<&'a u8>`
the help points at where the entry uses the lifetime.

The `for` loop and the `#[default_impl]` shapes are rewritten too. A loop whose key does not use its
key variable becomes one **`[CGP-E017]`** in place of rustc's three `E0207`s:
``[CGP-E017] the `for` loop in the wiring of `App` binds `T`, but its key `@test.ShowImplComponent.String` does not use it``,
with the caret on `T` and a `help:` to write `T` in the key. A loop in a `cgp_namespace!` body is
named by its namespace. A `#[default_impl]` on a generic
provider impl becomes **`[CGP-E018]`**:
``[CGP-E018] `#[default_impl]` cannot register `ShowWithDisplay` for `String`, because the provider's impl is generic over `T` ``,
with a `help:` to write the impl for `String` alone in the concise `#[cgp_impl]` form. The same code
covers the explicit-context form, `impl<Context> ShowImpl<String> for Context`, whose copied
parameter is `Context`, and a provider struct that is itself generic over the parameter,
`#[cgp_impl(ShowWith<T>)]` over `impl<T: Display> ShowImpl<T>`, when the key is a type. Its `help:`
registers the provider at the key instead:
``write the impl for `String` alone, as `#[cgp_impl(ShowWith<String>)]` with `String` in place of `T` ``.
All of them drop rustc's suggestion to remove the parameter, which is not the fix. The codes are
defined in the [cargo-cgp error-code catalog](../../../cargo-cgp/error-code.md).

A loop over a trait that the program wrote by hand in the form of a namespace can get the wrong
code. The tool recognizes such a trait only by an entry for a component or a path. When its entries
are all for types, the `[CGP-E019]` of an entry names the loop's variables, and its `help:` says to
remove them. The fix is still to write the loop's key variable in the key
([`for_loop_hand_written_table`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unconstrained-generic/for_loop_hand_written_table.rs)).

A provider struct that is generic over a const parameter or a lifetime takes no key in its place, so
the program has to choose what it registers. For `#[cgp_impl(ShowPadded<N>)]` over
`impl<const N: usize>`, the help reads
``write one value in place of `N` in `#[cgp_impl(ShowPadded<N>)]`, and remove `N` from the impl's generic parameters``.
For `ShowRef<'a>` it asks for one lifetime such as `'static`. Each such parameter has its own
report, at a key of any kind.

Some shapes keep rustc's errors, and with them suggestions that do not compile. A blanket entry
keyed by its own parameter (`<T, U> T: Wrap<U>`) has no key `[CGP-E019]` can name. And a
`#[default_impl]` of a provider struct generic over a type parameter is beyond `[CGP-E018]`'s fix
when its key is a path, which gives no type to put in the parameter's place, or when the struct
names a second parameter the key does not fix. A `#[default_impl]` whose key binds a parameter that
the provider's own impl does not use keeps the one `E0207` on that impl, whose caret is on the
mistake. An ordinary impl with an unconstrained parameter in a crate that uses CGP is not a CGP
error, and keeps rustc's diagnostic as written.

## Resolving it

Make the generic reach the key so it is bound: introduce it on a key that carries it
(`<T> SomeKey<T>: …`) rather than only on the value, or, when the intent was a single concrete
wiring, register a concrete provider with no per-entry generic at all. For a generic provider
registered as a per-type default, write the provider's impl for the registered type alone, in the
concise `#[cgp_impl]` form, since the default position cannot bind the provider's parameter. For a
`for` loop, write the loop's key variable in the key, where the type the loop covers goes.

## Related

- [Conflicting wiring](conflicting-wiring.md), [Orphan-rule violation](orphan-rule.md),
  [Wiring cycle](wiring-cycle.md): the sibling structural classes.
- [`delegate_components!`](../../reference/macros/delegate_components.md),
  [`cgp_namespace!`](../../reference/macros/cgp_namespace.md), and
  [`DelegateComponent`](../../reference/traits/delegate_component.md).
