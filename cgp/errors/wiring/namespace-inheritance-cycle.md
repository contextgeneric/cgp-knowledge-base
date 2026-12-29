# Namespace inheritance cycle

Two namespaces that inherit from each other make every lookup in them follow the inheritance chain
without an end. The nightly that `cargo-cgp` pins accepts the two definitions, and reports `E0275`
where a context that joins one of them is checked or called. Stable `rustc` reports `E0275` at the
`cgp_namespace!` definitions themselves. A namespace that names itself as its parent, by its bare
name or a `self::` path, never reaches the compiler: `cgp_namespace!` rejects it.

## What triggers it

The mistake is a circular parent chain among namespaces: `A` names `B` as its parent while `B` names
`A`. A [namespace](../../reference/macros/cgp_namespace.md) inherits
its parent through a blanket impl whose `where` clause requires the parent's lookup trait, so a
parent chain that loops back on itself produces a `where` clause that can never be discharged.

```rust
cgp_namespace! {
    new NamespaceA: NamespaceB {} // A inherits B
}

cgp_namespace! {
    new NamespaceB: NamespaceA {} // B inherits A — the chain loops
}
```

`new NamespaceA: NamespaceB` emits the inheritance blanket impl
`impl<Table, Key, Value> NamespaceA<Table> for Key where Key: NamespaceB<…>, Key: NamespaceB<Table, Delegate = Value>`,
and `new NamespaceB: NamespaceA` emits the mirror. CGP cannot see from one macro invocation that the
parent chain is circular (each `cgp_namespace!` knows only its own parent), so it lowers each
namespace faithfully and defers the contradiction to the compiler. A self-inheriting `new A: A {}`
is the one cycle a single invocation shows, so the macro rejects it with
``the namespace `A` cannot inherit from itself``, the caret on the parent's name, as it rejects a
parent that is another instance of the namespace, such as `<T> new A<T>: A<u32>`, or the namespace
through a `self::` path. A parent through any other path, such as `crate::A`, names an item the
macro cannot resolve, so that cycle reaches the compiler as an `E0207` on the generated `__Value__`.

## The raw diagnostic

**On the nightly that `cargo-cgp` pins, the error appears where the cycle is used.** Its trait
solver accepts the definitions, so they compile as long as no context joins them. A context that
joins one is then rejected at its check, or at a call of a wired trait:

```rust
delegate_components! {
    App { namespace NamespaceA; }
}

check_components! {
    App { GreeterComponent }
}
```

The error is an `E0275`,
``overflow evaluating the requirement `App: CanUseComponent<GreeterComponent>` ``, at the checked
component. It names neither namespace.

**An entry in the cycle is rejected as a conflict.** When `NamespaceA` or `App` also wires
`GreeterComponent`, the entry fails with `E0119` against the inheritance or the join beside it. The
compiler cannot rule out that the parent has the key too, since that question leads around the
cycle. The same entry compiles once the parent chain ends.

**Stable `rustc` reports the cycle at the definitions,** without any use of them, because its older
trait solver evaluates the `where` clause of each inheritance impl when it checks the impl. Each of
the two definitions carries its own `E0275`. The message names the requirement that recurs
(`__Key__: NamespaceA<__NamespaceBComponents>`), and a `note:` chain walks from `NamespaceB<…>` to
`NamespaceA<…>` and back. A context that joins the cycle adds more `E0275` blocks, at its join and
at its check.

The `help` that stable `rustc` prints, to raise the recursion limit, does not apply, since the
chain has no end at any depth, as [Overflows](../rust-codes.md#overflows) explains.

## Where the root cause is

The cause is the pair of parents in the two `cgp_namespace!` definitions. Stable `rustc` points
straight at it: its carets are on the definitions, and its notes name both namespaces. On the pinned
nightly, the error at a check or a call says only that the lookup does not end, so look at the
parents of the namespaces that the context joins.

## How cargo-cgp presents it

The tool prints what its nightly rejects:

- **The definitions alone compile,** so the tool prints nothing for them, while stable `rustc`
  rejects them.
- **A check or a call on a context that joins the cycle** is a `[CGP-E020]`,
  ``the wiring for the consumer trait `CanGreet` on context `App` never resolves, because the lookup leads back to itself``.
- **An entry in the cycle** is a `[CGP-E011]`, such as
  ``conflicting wiring: `NamespaceA` wires component `GreeterComponent`, which `NamespaceB` already covers``.

Neither message names the cycle, and both mislead about the fix. The `help` of the `[CGP-E020]` asks
for another provider, although the context names none, and the `[CGP-E011]` says that the parent
covers a component which it never names. Both are recorded as [usability
issues](../../../cargo-cgp/issues/usability.md#cycles-and-long-lookups).

## Resolving it

Break the cycle so the parent chain is acyclic: a namespace's inheritance must form a tree, not a
loop. Remove one direction of the mutual inheritance so one namespace is unambiguously the parent,
or, when both namespaces genuinely need a shared set of entries, factor those entries into a third
base namespace that both inherit from, rather than having them inherit each other. Raising
`#![recursion_limit]` is the wrong move: the chain has no terminating step, so no limit is high
enough.

## Related

- [Wiring cycle](wiring-cycle.md): the sibling class, where the wiring itself leads back through
  [`UseContext`](../../reference/providers/use_context.md). Its `[CGP-E020]` has the same headline.
- [Conflicting wiring](conflicting-wiring.md): the usual cause of a `[CGP-E011]`.
- [`cgp_namespace!`](../../reference/macros/cgp_namespace.md): the inheritance impl whose `where`
  clause the cycle runs through.
- [Debugging CGP compile errors](../../guides/debugging.md): how to read an overflow.
