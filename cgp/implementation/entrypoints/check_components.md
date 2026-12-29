# `check_components!`: implementation

`check_components!` turns each entry of a check table into a compile-time assertion that a context
can use a component, by generating a check trait whose supertrait is the assertion and one empty
impl per checked entry. This document covers how that works internally; for the accepted syntax and
the complete expansion a user sees, read the reference document
[reference/macros/check_components.md](../../reference/macros/check_components.md).

## Entry point

The macro is driven by the thin `check_components` function in
[cgp-macro-lib/src/check_components.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-lib/src/check_components.rs).
It parses the body into a [`CheckComponentsTables`](../asts/check_components.md), one
`CheckComponentsTable` per context block, renders each to items, and emits them:

```rust
let tables: CheckComponentsTables = parse2(body)?;
let items = tables.to_items()?;
Ok(quote! { #( #items )* })
```

All real logic lives in `cgp-macro-core`. A malformed table fails while parsing. Attribute
validation also happens during parsing: an unknown table-level attribute (anything other than
`#[check_trait]` or `#[check_providers]`) fails with a spanned error, as do a repeated
`#[check_trait]`, a repeated `#[check_providers]`, and an empty `#[check_providers()]` (which would
otherwise emit a check trait with no impls that verifies nothing).

## Pipeline

The macro parses into the [`check_components` AST stack](../asts/check_components.md) and then calls
`to_items` on each table, which internally runs a single `eval` per table. Parsing splits each table
into its attributes, an optional leading generic list, the context type, an optional `where` clause,
and the brace-delimited check entries. `eval` builds the check trait once and then, for each
evaluated entry, emits one impl of that trait; there is no multi-stage lowering beyond this.

## Generated items

Each table emits one check trait followed by one empty impl per checked entry. The trait is an alias
whose sole supertrait is the assertion being made, and each impl compiles only if that supertrait
holds for the entry. A bare component with no parameters lowers to a unit `__Params__`:

```rust
// check_components! { Person { GreeterComponent } }
trait __CheckPerson<__Component__, __Params__: ?Sized>:
    CanUseComponent<__Component__, __Params__>
{}
impl __CheckPerson<GreeterComponent, ()> for Person {}
```

The impl holds only if `Person: CanUseComponent<GreeterComponent, ()>`, which routes through
`IsProviderFor` so an unsatisfied transitive bound (a missing `HasField`, say) is what the compiler
reports. The generic parameters are literally `__Component__` and `__Params__` in the output, and
the check trait name defaults to `__Check{Context}`, derived from the identifier of the context
type's final path segment.

A component with parameters places them in the `__Params__` slot: a single parameter directly,
multiple as a tuple. The `#[check_providers(...)]` form changes both the supertrait and the
implementing type: the trait takes a third parameter, `__Context__`, and supertraits
`IsProviderFor<__Component__, __Context__, __Params__>` instead of `CanUseComponent`, and one impl
is written for each listed provider rather than for the context, so each provider is asserted
independently. Each impl fills `__Context__` with the table's context type:

```rust
// #[check_trait(CheckGenProviders)] #[check_providers(RectangleArea)] <T> Gen<T> { AreaCalculatorComponent }
trait CheckGenProviders<__Component__, __Context__, __Params__: ?Sized>:
    IsProviderFor<__Component__, __Context__, __Params__>
{}
impl<T> CheckGenProviders<AreaCalculatorComponent, Gen<T>, ()> for RectangleArea {}
```

The context is a trait parameter rather than a type spelled into the supertrait because `eval`
merges the table's `impl_generics` and `where` clause only onto the impls. A context naming a
table generic, such as `Gen<T>`, therefore reaches the trait only through an impl that declares
`T`, which is what lets a generic table check its providers at every instantiation.

## Behavior and corner cases

**Array syntax expands to the cartesian product.** A bracketed key, a bracketed value, or both,
expand to one entry per combination before any impl is emitted, so `[A, B]: [P, Q]` yields four
impls. The key and value sides are parsed independently (`CheckKey`, `CheckValue`), and each
evaluated entry pairs one key with one value.

**Table-level generics and `where` clauses are merged onto every impl.** A
`<'a, I> Context where I: Clone { … }` table threads both onto each generated impl, and a check
parameter may itself be generic (`Component: &'a I` or a value carrying its own `<T>` list), whose
generics merge with the table's.

**The error span is moved onto the component.** For the context-checking form the macro overrides
the span of the context type in each impl with the span of the checked component (or parameter), so
an unsatisfied-constraint error is highlighted on the component the user wrote rather than on the
context. The `#[check_providers(...)]` form skips this, since it implements for the providers
instead.

**A component with no value** emits a single unit-params entry; a bracketed value that is empty is
treated the same way. An empty bracketed *key* is different: `[]` or `[]: P` has no key to pair
with, so it emits no entry at all.

**The check trait name is derived from the context type's final path segment.**
`derive_check_trait_ident` parses the context type through `PathWithTypeArgs` and prepends `__Check`
to the last segment's identifier, so a path-qualified context such as `some_mod::Context` yields
`__CheckContext` and is accepted rather than rejected, matching `delegate_components!`, which uses
the context type verbatim.

## Failure modes

A few `check_components!` inputs are accepted by the macro but rejected, or silently do nothing,
downstream, each intended behavior rather than a bug. Unlike the empty `#[check_providers()]` the
parser rejects outright, these are left to the compiler or to the user because catching them would
require second-guessing a legitimate, if degenerate, request.

An **unsatisfied dependency** is the central intended failure and the reason the macro exists: a
checked component whose provider has an impl-side dependency the context cannot meet fails at the
check site rather than lazily at the eventual call site. Its error anatomy (the `E0277` that names
the missing bound through `IsProviderFor`, and the contrast with the hidden call-site error the
unchecked wiring produces) is documented as the
[check-trait failure](../../errors/checks/check-trait-failure.md) error class in the catalog. What
*this* document pins is the **span**: the unsatisfied-bound caret lands on the component inside the
`check_components!` block, not on the shared context type, because the check impl re-spans that one
context token onto each listed component in turn with `override_span`. The `cargo-cgp` UI fixture
[`checks/check-trait-failure/fields/missing_dependency.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/fields/missing_dependency.rs)
is the regression test for that re-span; the
[`delegate_components!` counterpart](delegate_components.md) leaves the same wiring unchecked to
show the contrasting lazy error.

An **empty check table** (`Context { }`, an empty array key, or every entry checking nothing) emits
the check trait with no impls, so it compiles and verifies nothing. This is not rejected because a
table trimmed down to nothing during editing is indistinguishable from a deliberately empty one, and
an empty table causes no harm: it simply asserts nothing.

A **duplicate check entry**, the same component and parameters listed twice either directly
(`Context { FooComponent, FooComponent }`) or through array expansion (`[A, A]: P`), emits two
identical check impls and fails with `E0119`, the
[conflicting wiring](../../errors/wiring/conflicting-wiring.md) error class. The span override aims
the conflict at the repeated component.

**Two tables for the same context with no `#[check_trait]` override** both derive the same
`__Check{Context}` name and emit conflicting trait definitions, failing with `E0428` (the
[conflicting wiring](../../errors/wiring/conflicting-wiring.md) error class). The fix is a
`#[check_trait(Name)]` on one table, which is why the override exists.

## Known issues

`override_span` moves the context's own tokens, so an error on the name of the context stands on
each component, and an editor does not find the context's struct. The
[reference Known issues](../../reference/macros/check_components.md#known-issues) have the case. A
fix gives the component's span to a token of the macro's own, such as a helper item, and leaves the
context's tokens where they are.

`derive_check_trait_ident` parses the context type as a `PathWithTypeArgs` to take its last
identifier, so a context that is not a path, such as `&'a Person`, has no name to derive. Without
`#[check_trait(...)]` the table fails with `expected identifier` at the context type, which does not
say that a trait name is what is missing. A spanned error asking for `#[check_trait(Name)]` would be
the correct behavior. The
[reference Known issues](../../reference/macros/check_components.md#known-issues) give the
workaround.
