# Bypassing coherence

CGP works around Rust's coherence restrictions by splitting every trait into a pair, so that
implementations are written incoherently against a unique provider type and coherence is then
restored locally, one context at a time, by an explicit wiring step.

## What coherence guarantees

Coherence is the property that every trait lookup resolves to one globally unique implementation, no
matter where in the program it is performed. Rust depends on this because its trait system doubles
as a dependency-injection mechanism: a generic `impl` can require `where T: Display` without the
caller ever naming that bound, and the compiler resolves the dependency, and every transitive
dependency beneath it, by global lookup. For that lookup to be sound, it must always find the same
implementation, so the answer cannot depend on which crate is asking or what else happens to be in
scope.

Two rules enforce this uniqueness. The **overlap rule** forbids two implementations that could both
apply to the same type, since the compiler would have no principled way to choose between them. The
**orphan rule** forbids implementing a trait for a type unless the current crate owns either the
trait or the type, since otherwise two unrelated crates could each define their own implementation
and a program depending on both would face an irreconcilable conflict. Together they are what let
dependency injection work transitively without ambiguity.

## The cost

These rules are necessary for soundness, but they forbid a great deal of code that would be useful.
A crate may want its own `Serialize` trait to cover every type that implements `Display`, and every
type that implements `AsRef<[u8]>`. It can have only one of the two blanket impls. A type such as
`String` matches both, and Rust has no way to say which one should win:

```rust
use serde::Serializer;

pub trait Serialize {
    fn serialize<S: Serializer>(&self, s: S) -> Result<S::Ok, S::Error>;
}

// Legal on its own: serialize anything printable as a string.
impl<T: core::fmt::Display> Serialize for T {
    fn serialize<S: Serializer>(&self, s: S) -> Result<S::Ok, S::Error> {
        s.serialize_str(&self.to_string())
    }
}

// error[E0119]: conflicting implementations of trait `Serialize`,
// since both cover every `T: Display + AsRef<[u8]>`.
impl<T: AsRef<[u8]>> Serialize for T {
    fn serialize<S: Serializer>(&self, s: S) -> Result<S::Ok, S::Error> {
        s.serialize_bytes(self.as_ref())
    }
}
```

The orphan rule applies independently of any overlap. On Serde's own `Serialize`, each of the two
blanket impls fails even alone, with `E0210`, because it covers types that the crate does not own.
An impl for a single type fails in the same situation: a crate cannot serialize a `Person` type that
it did not define with a trait that it did not define either:

```rust
use serde::{Serialize, Serializer};
use other_crate::Person; // defined in a crate we do not own

// error[E0117]: only traits defined in the current crate can be
// implemented for types defined outside of the crate.
impl Serialize for Person {
    fn serialize<S: Serializer>(&self, s: S) -> Result<S::Ok, S::Error> {
        /* ... */
    }
}
```

The programmer is left writing the same boilerplate by hand for each type, or pressuring upstream
crates to add derives they may not want.

## Moving `Self` to a parameter

CGP's first move is to take the type that coherence ranges over, the `Self` of the implementation,
and turn it into something the implementing crate always owns. A [CGP
component](../reference/macros/cgp_component.md) is declared once but compiled into two traits: a
consumer trait that callers invoke with the ordinary `Self` receiver, and a **provider trait** whose
`Self` is a dedicated, zero-sized provider struct while the original receiver becomes an explicit
`Context` type parameter. Because the provider implements the provider trait *for its own struct*
(`ValueSerializer<Context, Value>` for `SerializeBytes`, never `Serialize` for some foreign type),
neither coherence rule rejects the impl: the `Self` type is local and unique, so the implementation
is neither an orphan nor an overlap, however general its `Context` and other parameters are. The
full mechanics of this split, and the blanket impls that make a context's `context.serialize(...)`
resolve to a chosen provider, are the subject of [consumer and provider
traits](consumer-and-provider-traits.md).

This is what makes incoherent implementations expressible. A crate can define `UseSerde` for any
`Value: Serialize`, `SerializeBytes` for any `Value: AsRef<[u8]>`, and `SerializeWithDisplay` for
any `Value: Display`, all at once: three blanket implementations of the same trait that overlap
freely, since a type like `String` satisfies all three bounds at once, each a distinct provider
struct the crate owns. The three impls read almost exactly like the `Serialize` impls above,
differing only in the provider name given to [`#[cgp_impl]`](../reference/macros/cgp_impl.md), which
becomes the unique `Self` type:

```rust
#[cgp_impl(new UseSerde)]
impl<Value> ValueSerializer<Value>
where
    Value: serde::Serialize,
{
    fn serialize<S>(&self, value: &Value, serializer: S) -> Result<S::Ok, S::Error>
    where S: serde::Serializer { value.serialize(serializer) }
}

#[cgp_impl(new SerializeBytes)]
impl<Value> ValueSerializer<Value>
where
    Value: AsRef<[u8]>,
{
    fn serialize<S>(&self, value: &Value, serializer: S) -> Result<S::Ok, S::Error>
    where S: serde::Serializer { serializer.serialize_bytes(value.as_ref()) }
}

#[cgp_impl(new SerializeWithDisplay)]
#[uses(CanSerializeValue<String>)]
impl<Value> ValueSerializer<Value>
where
    Value: core::fmt::Display,
{
    fn serialize<S>(&self, value: &Value, serializer: S) -> Result<S::Ok, S::Error>
    where S: serde::Serializer { self.serialize(&value.to_string(), serializer) }
}
```

Because each impl targets its own `Self` (`UseSerde`, `SerializeBytes`, `SerializeWithDisplay`), all
three compile together and overlap on `String` without complaint, where the two impls of the plain
`Serialize` trait conflicted. A downstream crate can add yet more for types it does not own, since
the orphan rule is always met: the `Self` type is a struct that crate defines. The [modular
serialization](../../examples/modular-serialization.md) example works this strategy through on
Serde's `Serialize` and `Deserialize`.

One thing this move does *not* by itself decide is what the `Self` of the **consumer** side is, and
it is worth separating the two because they are often conflated. Moving the implementation's `Self`
onto a provider struct is what makes overlapping implementations expressible; it says nothing about
whether the type a caller wires is the data being operated on or a type standing for an application.
The snippets above are parameter-targeted (the serialized value lives in a `Value` parameter and the
consumer `Self` is free to be an application), but a component may equally target `Self`, in which
case the wired type *is* the data. Which of those a component uses is a separate decision with its
own consequences for how far a choice reaches, and the
[modularity hierarchy](modularity-hierarchy.md) is where it is worked out.

## Restoring coherence locally

Removing coherence from implementations would be useless if it also removed coherence from *use*: a
caller still needs `context.serialize(value, s)` to mean one definite thing. CGP's second move is
therefore to reintroduce coherence at a smaller scale: instead of one global choice of
implementation per trait, each context makes its own coherent choice, valid within that context
alone. The insight is that incoherence is wanted only when writing implementations; when using them,
what is wanted is many independent local scopes, each internally consistent.

The wiring step is what creates those scopes. A concrete context selects exactly one provider per
component by becoming a type-level lookup table, written with
[`delegate_components!`](../reference/macros/delegate_components.md), whose entry for a component
names the provider to use, a lookup [type-level tables](type-level-tables.md) explains. Within that
one context the choice is unambiguous, so `context.serialize(...)` resolves coherently; a different
context can wire the same component to a different provider and resolve differently, with no
conflict between them because the resolution is keyed on the context type. The wiring alone does not
verify that a chosen provider has what it needs;
[`check_components!`](../reference/macros/check_components.md) does, as [check
traits](check-traits.md) explains.

**The number of such scopes is the number of context types.** A program can define several
applications, and each one chooses for itself. A foreign type such as `Vec<u8>` is a single type, so
wiring a component on it gives one answer for the whole program. The examples below therefore wire
`AppA` and `AppB`. [The context and the target](modularity-hierarchy.md#the-context-and-the-target)
compares the choices that each arrangement has.

Two applications can thus serialize `Vec<u8>` as hexadecimal and as base64 respectively, each
coherent in its own scope, where global coherence would have forced a single answer on both. The two
scopes are simply two wiring tables, each opening the serialization component and choosing a
provider for `Vec<u8>`:

```rust
delegate_components! {
    AppA {
        open ValueSerializerComponent;
        @ValueSerializerComponent.Vec<u8>: SerializeHex,
    }
}

delegate_components! {
    AppB {
        open ValueSerializerComponent;
        @ValueSerializerComponent.Vec<u8>: SerializeBase64,
    }
}
```

`AppA` serializes a `Vec<u8>` as hexadecimal and `AppB` as base64; the overlapping `SerializeHex`
and `SerializeBase64` providers coexist globally, while each context's choice stays unambiguous
within itself. The `open` statement and its `@`-path entries are the
[namespace](namespaces.md)-based wiring form that keys this dispatch on the value type.

**Inside one table, Rust's own overlap rule keeps each choice unique.** The table is a trait,
[`DelegateComponent`](../reference/traits/delegate_component.md), with one impl for each entry, and
the blanket impls that CGP generates find the provider through a bound on it. Two entries that can
match the same key are therefore rejected with `E0119`, so each lookup has one answer. This also
means that a table cannot hold a general entry beside a more specific one, such as one for every
`Vec<T>` beside one for `Vec<u8>`, as [type-level
tables](type-level-tables.md#duplicate-and-missing-keys) explains.

## Composing and selecting incoherent implementations

Two further patterns let a context draw on many incoherent implementations at once rather than
picking a single one. When the choice of provider should depend on a type argument, serializing
*this* value type one way and *that* one another, the
[`open` statement](../reference/macros/delegate_components.md) wires a provider per value of that
argument directly into the context's table, so one component fans out to a type-specific provider
per case; this is the [dispatching](dispatching.md) idea applied to a generic parameter, resolved
through the [`RedirectLookup`](../reference/providers/redirect_lookup.md) impl each component
carries. (The legacy [`UseDelegate`](../reference/providers/use_delegate.md) provider performs the
same second lookup through a separate nested table.) When one implementation should be expressed in
terms of another, to wrap, scale, or recurse over a base case, a
[higher-order provider](higher-order-providers.md) takes the inner provider as a parameter and
composes with it. Both compose entirely in types, so a context can wire a deep tree of overlapping
providers and pay nothing at runtime.

Dependency injection is what threads the chosen implementations through without explicit plumbing. A
provider states the traits it needs as bounds in its `where` clause, such as that the context can
serialize a `String` or fetch an arena allocator, and the wiring satisfies them by resolving each
through the same context, exactly the [impl-side dependency](impl-side-dependencies.md) mechanism
ordinary CGP code uses. The context therefore acts as the implicit carrier of every implementation a
computation needs, which is how CGP supplies values and behaviors to deeply nested code through the
context rather than as explicit arguments, in stable Rust. This is the arrangement the [contexts and
capabilities](../../related-work/rust-language-proposals.md#contexts-and-capabilities) proposal
describes at the language level.
