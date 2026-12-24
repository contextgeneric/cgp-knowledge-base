# `#[use_type]`: the AST stack

`#[use_type(HasErrorType.Error)]` imports an abstract associated type: it rewrites the bare alias
(`Error`) everywhere in the host's signatures into its fully-qualified
`<Self as HasErrorType>::Error` form, and adds the owning trait as a bound so those paths are
well-formed. It is the richest of the attribute modifiers, with a small stack of AST types and a
three-step transform driven off them. This page covers that stack; the shared collection mechanism
lives in the [attribute-modifier overview](README.md). For the user-facing syntax and expansion,
read the reference document
[reference/attributes/use_type.md](../../../reference/attributes/use_type.md).

## The stack at a glance

An import parses into a `UseTypeAttribute` per spec, each carrying one or more `UseTypeIdent`
entries, and the specs a host collects are held together in a `UseTypeAttributes`. Application then
runs in three steps off `UseTypeAttributes`: **ground** each spec's own type positions,
**substitute** every bare alias in one traversal with the `SubstituteAbstractTypes` visitor, and
**add the bounds** to the trait or impl. The type-equality (`= T`) pins and the open pins are
derived separately by `derive_use_type_predicates`, and on an impl, an open import's
[`OpenModuleTypes`](#openmoduletypes) rewrite runs before the substitution. The sections below
follow the data through those types in order.

Grounding and the validation it needs are one step rather than two. `forbid_duplicate_aliases` runs
first, establishing the one property the resolution assumes (that an alias has exactly one owning
spec), and then [`ground_specs`](#ground_specs) both resolves the specs and rejects a cyclic import
list, because a cycle *is* the failure of grounding rather than a separate condition to check
beforehand.

## `UseTypeIdent`

`UseTypeIdent` is one imported associated type within a spec. It captures five pieces: the
`type_ident` (the associated type's name, e.g. `Error`), an optional `as_alias` (the `as NewName`
rename), an optional `equals` (the `= ConcreteType` pin), `open`, set by an [open
import](#openmoduletypes), and an open import's own `args`, as `V` in `open Tagged<V>`. Its
`alias_ident()` returns the alias when one is written and the type identifier otherwise; this is the
name that appears bare in the host's signatures and that the substitution matches against. Parsing
reads an optional `open`, then the identifier, then an open import's angle-bracketed arguments, then
optionally `as <ident>`, then optionally `= <type>`, so the grammar is
`open Ident GenericArgs? (as Ident)?` or `Ident (as Ident)? (= Type)?`. `open` is a contextual
keyword: the parser takes it only when another identifier follows, so a type named `open` stays a
plain import. An open name's arguments parse as `TypeArgs`, the crate's list of lifetimes, types,
and consts. `TypeArgs` rejects a binding or a bound with its own message, since no associated
type's arguments take either, and keeps a lifetime, since an open import can name a hand-written
trait's associated type. The parser also rejects a plain import followed by `<`, since only an open
import names a generic associated type, and an open import followed by `= Type`.

## `UseTypeAttribute`

`UseTypeAttribute` is one import spec: a trait path, the types imported from it, and the context
they are projected against. It holds a `context_type` (the type whose associated type is imported,
defaulting to `Self` or set by a trailing `in Context`), the `trait_path` (a `PathWithTypeArgs`, so
the owning trait may be a full path or carry generic arguments such as `HasFooType<X>`), and a
`Vec<UseTypeIdent>` of the types imported from that trait.

Its parser is where the `.`-versus-`::` separation is decided. It parses the trait path, consumes a
`.`, and reads either a single `UseTypeIdent` or a brace-delimited comma list of them
(`HasTypes.{A, B as C}`); it then reads an optional `in Context` suffix, parsing `Context` as a
`PathWithTypeArgs`, with no suffix defaulting the context to `Self`. The `.`, not `::`, is what
separates the trait from the associated type, so a trait that is itself a path keeps its `::` inside
`trait_path` while the `.` unambiguously marks where the associated type begins; the `in` keyword,
reserved in Rust, marks the context clause just as cleanly since it can never appear inside a type
or path:

```rust
// #[use_type(foo::bar::HasScalarType.Scalar in Context)]
//            └────trait_path────┘ └assoc┘    └─ctx─┘
```

`UseTypeAttribute` also carries `replace_ident`, the per-spec lookup the substitution visitor calls:
given an identifier, it returns the replacement path segment, the imported type's own name with an
open import's own arguments, if the identifier matches one of the spec's `alias_ident()`s, and
**stamps the user's original span onto the replacement**. Preserving the span is what makes a caret
on a mistyped imported type point at the identifier the user wrote rather than at the whole macro
block.

Its third pair of methods, `groundable_types` and `groundable_types_mut`, names the spec's own type
positions that *grounding* resolves: the `context_type`, the type arguments of the `trait_path`, and
each open import's own type arguments. Each ends up inside an emitted
`<Context as Trait<Args…>>::Assoc<Own…>` path or an open import's alias, so an alias left bare in
one resolves to nothing, which is why the set is one notion rather than two. Naming it on the
spec keeps the three things that walk it in agreement: the grounding pass that rewrites those
positions, the bounds derived from them, and the cycle check that reads dependency edges out of
them. A lifetime or const argument is skipped, since neither can name an abstract type.

Its `open_alias_path` gives the path of the module's alias an open import pins its type to: the
trait's path with its last segment replaced by the type's own name, whatever its alias, and for
arguments the trait path's lifetimes, then the spec's context, then the trait path's type and const
arguments, then the open name's own, as `ledger::Amount<Self>`, `Tagged<Self, u8, V>` for
`Tags<u8>.{open Tagged<V>}`, or `Tag<'a, Self, u8, 3>` for `Tags<'a, u8, 3>.{open Tag}`, or in the
turbofish form `ledger::Amount::<Self>` that expressions and patterns need. The order is the one a
`#[cgp_module]` alias declares, so a trait argument the import omits is missing from the alias's
arguments, which the alias's default fills only for a type without type or const parameters of its
own.

## `UseTypeAttributes` and the three-step transform

`UseTypeAttributes` holds the `Vec<UseTypeAttribute>` a host collected and owns the transform that
applies them. It exposes two entry points, `transform_item_trait` for a generated trait and
`transform_item_impl` for a generated impl, and both run the same three steps, differing only in the
bounds they add at the end. Each returns early when there are no specs, then calls `resolved_specs`,
which pairs `forbid_duplicate_aliases` with [`ground_specs`](#ground_specs). A third method,
`resolved_specs_for`, returns the resolved specs with each `Self` in their groundable positions
replaced by a given type, so `#[cgp_module]`'s context aliases project the abstract types on their
own `Context` parameter, as in `<Context as HasCurrencyType>::Currency`.

**Step one, resolution.** `ground_specs` rewrites each spec's
[groundable positions](#usetypeattribute) into fully-qualified form up front, so the later steps
agree on one grounded context and one grounded trait path. An `in Context` whose `Context` is itself
imported by another spec, as in `HasTypes.Types, HasScalarType.Scalar in Types`, becomes
`<Self as HasTypes>::Types`, and a trait argument naming an alias is grounded identically, so
`HasDbType.Db, HasPoolType<Db>.Pool` projects against `HasPoolType<<Self as HasDbType>::Db>`. A
position naming a real generic parameter or `Self` matches no alias and is left alone. The resolved
specs keep their source order, so the supertraits and predicates derived from them read in the order
the author wrote the imports.

**Step two, substitution.** A single `SubstituteAbstractTypes` traversal, holding *every* grounded
spec at once, rewrites each bare use of an alias into its fully-qualified associated type:

```rust
// #[use_type(HasErrorType.Error)]  turns a bare `Error` into:
<Self as HasErrorType>::Error
```

Grounding the contexts up front is what lets one pass suffice: the replacement a spec emits already
contains no bare alias, so the visitor never revisits its own output, and because aliases are unique
(guaranteed by `forbid_duplicate_aliases`) the order among specs is irrelevant. The visitor's
matching rules are covered under [SubstituteAbstractTypes](#substituteabstracttypes) below.

**Step three, adding the bounds.** This is where the two entry points diverge:

- `transform_item_trait` pushes each `Self`-context spec's trait path onto the consumer trait's
  *supertraits*, so the abstract type is available to every signature. For a foreign `in Context`
  spec it instead adds a plain `Context: Trait` predicate to the trait's `where` clause, so the
  substituted `<Context as Trait>::Assoc` signatures are well-formed without the author declaring
  the bound. The type-equality (`= T`) form is an impl-side pin and is deliberately *not* added to a
  trait here.
- `transform_item_impl` first runs [`OpenModuleTypes`](#openmoduletypes) when the specs hold an
  open import, then the substitution, and derives the impl-side `where` predicates through
  `derive_use_type_predicates` and extends the impl's `where` clause with them. These carry the
  `= T` equality pins and the open pins as associated-type bindings; the pins are impl-side only and
  never reach the trait.

A host may add predicates to an impl after `transform_item_impl` has run, and that transform
rewrites only the predicates the impl already has. `add_late_predicates` therefore substitutes the
imports in the later ones before it appends them, so the `Message` of
`Inner: Encoder<Self, Message>` becomes `<Self as HasMessageType>::Message`. `#[cgp_impl]` passes it
the `#[use_provider]` bounds, and `BlanketTraitBuilder` passes it those and its extra predicates. An
open import takes its projection there, not the module's alias.

## `derive_use_type_predicates` and the equality pins

`derive_use_type_predicates` (in `type_predicates.rs`) turns a set of grounded specs into the
impl-side `where` predicates they contribute: one `context_type: trait_path` bound per spec,
carrying any `= T` pins as associated-type bindings inside the trait path
(`Context: Trait<Assoc = T>`). It reads each spec's already-grounded positions directly rather than
re-resolving aliases, which is why grounding must run first.

The pins become associated-type bindings on the trait, and merging them into the trait path is
`PathWithTypeArgs::to_bound_tokens`'s job rather than this function's. That matters as soon as the
imported trait is generic: a pin on `HasFooType<u8>` has to render as `HasFooType<u8, Foo = u32>`,
because the path's arguments followed by a *second* group, `HasFooType<u8><Foo = u32>`, is not a
trait bound in any position. Since `PathWithTypeArgs` renders its own arguments as a trailing group,
a caller that appends bindings after the whole path produces exactly that invalid form, which would
fail inside the macro with a bare
``failed to parse internal tokens to type `syn::generics::WherePredicate` `` naming no cause.
Keeping the merge with the type that owns the rendering is what stops a caller from producing it,
and it also collapses the pinned and unpinned cases into one path here, since an empty binding list
renders the path unchanged.

The pins can also **unify two imported abstract types**, and they do it by the same substitution the
rest of the attribute uses rather than by a special case. `find_type_equality` runs
`SubstituteAbstractTypes` over the pin's right-hand side, so an imported alias is grounded *wherever
it occurs inside it*: `HasHashedPasswordType.{HashedPassword = Password}` grounds a right-hand side
that *is* an alias into `<Self as HasPasswordType>::Password`, and
`HasTransactionType.{Transaction = Tx<Db>}` grounds one *nested in a generic argument* into
`Tx<<Self as HasDbType>::Db>`, as does an alias inside a qualified path
(`<Db as Database>::Transaction`). A right-hand side naming no alias is used as written. Treating
the target as an ordinary type is what makes the two shapes one rule. Comparing the whole right-hand
side against each alias instead would ground only the first shape, passing a nested alias through as
a bare identifier that resolves to nothing.

The one exclusion is the pinned alias itself: `specs_excluding_alias` drops it from the substitution
set for its own pin, so a degenerate self-pin (`{Foo = Foo}`) stays an unresolved-name error rather
than silently becoming a vacuous `Self: HasFooType<Foo = <Self as HasFooType>::Foo>` bound.

The module also holds `forbid_duplicate_aliases`, which runs before the resolution and is what lets
it assume one owning spec per alias. It rejects any two imports that resolve to the same identifier
or alias: it flattens every `UseTypeIdent` across all specs into one list and compares every pair by
`alias_ident()`, so the check catches a collision across separate specs *and* within a single braced
list, uniformly for components, impls, and functions. A shared alias would make the substitution
silently pick the first match and drop the rest, so it must be an error.

An open import's pin comes from `open_alias_path` rather than from a right-hand side, so
`find_type_equalities` gives it the binding `Amount = Amount<Self>`, or
`Tagged<V> = Tagged<Self, u8, V>` with the open name's own arguments on the bound side, beside the
equality pins, and one spec's open, pinned, and plain imports share one predicate. The spec is
grounded, so a context or an argument that names another import is already its projection in the
alias's arguments.

## `ground_specs`

`ground_specs` (in `grounding.rs`) is the resolution step: it grounds every spec and rejects an
import list whose positions resolve through one another in a cycle. The two are one function because
they are one question. Grounding a spec means resolving the specs it depends on first, so the order
it needs is a topological order of the dependency graph, and a cycle is exactly the graph having no
such order. Checking acyclicity separately would traverse the same graph twice and leave the
grounding relying on a precondition established elsewhere.

The dependency graph is built once. Each spec's groundable positions are walked with
[`collect_bare_aliases`](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/visitors/collect_bare_aliases.rs),
and every collected identifier that another spec imports becomes an edge to that spec, labelled with
the referencing token. Because the collector and the substitution visitor share
[`bare_alias_ident`](#substituteabstracttypes), a position the substitution would rewrite is always
a position the graph can see, so the two cannot disagree about what counts as a reference.

A single depth-first walk then does both jobs. A spec is grounded once its dependencies have
returned, which is post-order and therefore dependency order; an edge into a spec still on the walk
is a cycle, reported on the token that closes the loop and worded with the aliases along it
(`` `B` -> `A` -> `B` ``, or `` `A` -> `A` `` for a self-reference). Two properties follow
structurally rather than from an argument about iteration counts: the walk visits each spec once, so
it terminates; and **a spec is substituted only against specs that are already fully grounded**, so
a replacement can never itself carry a bare alias.

That second property is worth dwelling on, because the obvious alternative violates it and fails in
a way that is hard to see. The natural way to resolve specs that refer to one another is to iterate
to a fixpoint, substituting each pass against the *previous* pass's results, in which a dependency
may still be ungrounded. On an acyclic list that converges to the right answer. On a cycle it
neither converges nor loops forever, and that is the trap: each pass wraps one more layer instead of
leaving the alias bare, so a two-spec cycle reaches the compiler as

```rust
pub trait Deep
where
    <<<A as HasB>::B as HasA>::A as HasB>::B: HasA,
    <<<B as HasA>::A as HasB>::B as HasA>::A: HasB,
{
    fn deep(&self) -> <<<<A as HasB>::B as HasA>::A as HasB>::B as HasA>::A;
}
```

with the bare `A` and `B` surviving only four levels down, where the compiler reports `E0425` on
them. Two things follow, and they are why the design is what it is. The spiral's depth grows with
the number of specs, so there is no fixed bound at which to stop iterating; and the natural way to
detect the problem afterwards, asking whether a context is "still a bare alias", finds nothing,
because by then it is a deep projection. Resolving in dependency order removes the shape instead of
guarding against it: there is no previous pass to read a half-resolved spec out of, so the cycle has
to be reported from the graph, where it is plainly visible.

## `SubstituteAbstractTypes`

`SubstituteAbstractTypes` (in
[visitors/substitute_abstract_type.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/visitors/substitute_abstract_type.rs))
is the `VisitMut` that performs the bare-alias rewrite in a single traversal. Holding every spec at
once, rather than running one visitor per spec, is what lets one pass over the item handle all
imports regardless of the order they were written. It rewrites a type only when the type is a **bare
alias reference** whose identifier matches a spec's `alias_ident()`, replacing it with
`<context_type as trait_path>::replacement_ident`. The visitor holds nothing but the specs and
reports nothing back: resolving in dependency order means one traversal always finishes the job, so
there is no "did anything change?" signal for a caller to loop on.

What counts as a bare alias reference is decided by one shared function, `bare_alias_ident`, which
reports the identifier of an unqualified, single-segment, argument-free type path (`qself: None`, no
leading colon, one segment, `PathArguments::None`) and `None` for anything else. The strictness is
deliberate: a path that already carries a qualifier, arguments, or more than one segment is not a
bare alias and is left untouched, so a genuine `Self::Error` or the head of a generic `Foo<Error>`
is not disturbed. Factoring the guard out of the visitor rather than inlining it is what lets
[`ground_specs`](#ground_specs) build its dependency graph from exactly the references the
substitution would rewrite, through the read-only `CollectBareAliases` counterpart that shares it.

## `OpenModuleTypes`

`OpenModuleTypes` (in
[visitors/open_module_types.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/visitors/open_module_types.rs))
rewrites a consumer's expressions and patterns for its open imports. It maps each opened alias as
written to its turbofish path, and replaces the first segment of a struct expression's and a struct
pattern's path, and of a path expression's, a tuple-struct pattern's, and a path pattern's of two or
more segments, when that segment is an opened alias written bare: `Amount { .. }` becomes
`Amount::<Self> { .. }`, and `Outcome::Held { .. }` becomes `Outcome::<Self>::Held { .. }`. A call
or a tuple pattern of a single-segment opened name becomes the braces form,
`Pair::<Self> { 0: a, 1: b }`, since a tuple struct can be neither called nor matched through an
alias; a trailing `..` stays as the pattern's rest, and a `..` before another element leaves the
pattern as written.

The visitor cannot see whether a name is a tuple struct or an enum, since the module is another
item, so it reads a single-segment call or tuple pattern as a tuple struct and a longer path as a
variant. It runs before `SubstituteAbstractTypes`, whose qualified-type rewrite of a multi-segment
expression path would name a variant through a qualified path, unstable in a struct expression
(`E0658`). It runs on impls alone: no trait that `#[use_type]` transforms holds both an open import
and a body, since the trait hosts that allow default methods reject the import.

## Behavior and corner cases

**An open import is rejected on `#[cgp_component]`, `#[cgp_getter]`, and `#[cgp_auto_getter]`.**
`CgpComponentAttributes::parse`, which all three use, returns "Open imports cannot be used in
component trait definition" for an imported `UseTypeIdent` with `open`, as it rejects an equality,
since the trait has no impl to carry the pin.

**A `=` equality is rejected outright on `#[cgp_component]`.** `CgpComponentAttributes::parse` scans
each imported `UseTypeIdent` for an `equals` and returns a spanned "Type equality constraints cannot
be used in component trait definition" error, because a component *definition* cannot pin an
abstract type to a concrete one; the pin belongs on an impl. The impl and function collectors accept
the equality form.

**A foreign `in Context` bound reaches the trait.** On a component or function trait,
`transform_item_trait` adds the `Context: Trait` predicate to the trait's `where` clause for a
foreign spec. Without this the constraint would be silently dropped, leaving a signature that only
compiles when the author happens to supply the bound elsewhere; adding it is what makes the
substituted `<Context as Trait>::Assoc` paths well-formed by construction.

**The rewrite reaches type positions and expression-path qualifiers.** `SubstituteAbstractTypes`
implements two visits. `visit_type_mut` rewrites an alias wherever a `syn::Type` occurs (a
signature, a `where` predicate, a `let` annotation, an implicit-argument annotation, a pin's
right-hand side), and `visit_expr_path_mut` rewrites an alias that *qualifies* an expression path,
so `Transaction::begin_from(pool)` becomes
`<<Self as HasTransactionType>::Transaction>::begin_from(pool)` (a qualified-type path, since
`<Self as Trait>::Assoc::method` is not valid syntax). Covering both is what makes the alias mean
one thing throughout the item. An alias that worked in a `let` annotation but not as the qualifier
of the call on the next line would be an inconsistency, not a boundary: the author claims the name
by importing it, and `forbid_duplicate_aliases` guarantees nothing else in the import list claims it
too.

**The boundary that remains is arity.** Only an expression path of *two or more* segments is
rewritten. A multi-segment `Transaction::foo` can only mean an associated item of the type, while a
bare single-segment `Transaction` in expression position names a **value** (a unit struct or an enum
variant), which an abstract type can never be, so it is left alone. That keeps the one genuinely
ambiguous case out of the rewrite: an alias may share a name with a unit struct the body constructs,
and the arity test tells the two apart without guessing.

**Nested-import order does not matter, and an arrangement with no order is rejected.** Grounding
resolves each spec against its dependencies rather than in the order they were written, so a spec's
`in Context` may name an alias imported by any other spec regardless of where it sits in the list:
`HasC.C in B, HasB.B in A, HasA.A` grounds exactly like the front-to-back
`HasA.A, HasB.B in A, HasC.C in B`. A shared context is equally fine:
`HasA.A, HasB.B in A, HasC.C in A` is a diamond rather than a chain, and both dependents pick up the
one grounded `A`. The only arrangement with no valid order is a cycle, which
[`ground_specs`](#ground_specs) rejects with a spanned error.

**Grounding deliberately stops at the trait path's *head*.** It reaches the context and the trait's
generic arguments, but not the trait name itself, so `#[use_type(HasFooType.Foo, Foo.Bar)]` leaves
the second spec's `Foo` alone. This is not the missing third case the adjacency test would call for,
because the head is the one position where an alias can never be meant: it must name a **trait**,
and an alias names a **type**. Grounding it would turn a plain trait-resolution error on the token
the user wrote (`E0405` "cannot find trait `Foo`", with the caret on that `Foo`) into the
unparseable `<Self as <Self as HasFooType>::Foo>::Bar`, making a clear error worse. The check keeps
the same boundary (the head is not among the spec's [groundable positions](#usetypeattribute)), so a
trait path that happens to match an alias raises no false cycle either.

**A circular type-equality pin is lowered faithfully, unlike a circular context.** Two pins naming
each other, `#[use_type(HasFooType.{Foo = Bar}, HasBarType.{Bar = Foo})]`, emit
`Self: HasFooType<Foo = <Self as HasBarType>::Bar>` alongside
`Self: HasBarType<Bar = <Self as HasFooType>::Foo>`, and the compiler answers with `E0275` "overflow
evaluating the requirement". That is deliberately *not* treated as the pin-side analogue of a
context cycle, because the two differ in kind. A context cycle has no grounding order, so the macro
cannot produce well-formed output at all; a pair of circular pins grounds in one pass and produces
output whose meaning is perfectly well defined: it asserts that two abstract types are equal, which
some context may well satisfy. What fails is the solver's ability to discharge the assertion, and
whether a bound is dischargeable is exactly the information a macro cannot obtain at expansion time.
Rejecting it would refuse a meaningful constraint on the strength of a guess, so the pin is emitted
and the compiler decides.

## Known issues

**`SubstituteAbstractTypes` does not descend into macro bodies, so an alias inside a type-level
macro stays bare.** The visitor rewrites every `syn::Type` it reaches, but `syn` keeps a macro
invocation's body as an opaque `TokenStream`, so in

```rust
#[cgp_fn]
#[use_type(HasErrorType.Error)]
fn fail_in_list(&self) -> Product![Error] { … }
```

the `Error` inside `Product![…]` is never visited and the expansion fails with `E0425`. The same
holds for `Sum!`, `Struct!`, and `Enum!`. This fails the adjacency test: the `Self` rewrite of
`#[cgp_impl]` already reaches into macro bodies, through `replace_self_type`'s `visit_macro_mut`
token-level pass, so declining here is an inconsistency rather than a boundary. The fix is a
matching `visit_macro_mut` that rewrites a bare alias token at the token level. It must skip a
`Struct!` or `Enum!` field name followed by `:`, since a field or variant may share an alias's
name, and it must leave an identifier that is part of a longer path alone, as the type-level rule
already does.

## Tests

The behavioral tests span every host and every form the attribute accepts:

- [abstract_types/use_type_component.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/abstract_types/use_type_component.rs)
  covers the `#[cgp_component]` supertrait form;
  [use_type_foreign.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/abstract_types/use_type_foreign.rs)
  the `in Context` foreign form on a component (with an *unbounded* generic parameter, guarding that
  the foreign bound reaches the trait); and
  [use_type_auto_getter.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/abstract_types/use_type_auto_getter.rs)
  that a getter macro (`#[cgp_auto_getter]`) accepts `#[use_type]` through the same collector.
- [abstract_types/use_type_fn_alias.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/abstract_types/use_type_fn_alias.rs),
  [use_type_fn_equality.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/abstract_types/use_type_fn_equality.rs),
  and
  [use_type_fn_foreign.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/abstract_types/use_type_fn_foreign.rs)
  cover the alias, equality, and foreign-context (`in`) forms on `#[cgp_fn]`, the last also using an
  unbounded generic parameter.
- [use_type_fn_equality_cross_trait.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/abstract_types/use_type_fn_equality_cross_trait.rs),
  [use_type_fn_foreign_equality.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/abstract_types/use_type_fn_foreign_equality.rs),
  [use_type_fn_foreign_equality_cross_trait.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/abstract_types/use_type_fn_foreign_equality_cross_trait.rs),
  and
  [use_type_fn_nested_foreign.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/abstract_types/use_type_fn_nested_foreign.rs)
  cover cross-spec and nested-foreign equality (the last combining a nested-foreign import with
  `#[extend_where]`);
  [use_type_fn_equality_nested.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/abstract_types/use_type_fn_equality_nested.rs)
  is the generalization of the cross-trait case, pinning both shapes an alias can hide in on the
  *inside* of a pin's right-hand side, nested in a generic argument (`Tx<Db>`) and inside a
  qualified path (`<Db as Database>::Transaction`), each grounded to the projection rather than left
  as a bare identifier, and the nested shape again with the import order reversed, so the pin's
  right-hand side names an alias declared after it;
  [use_type_fn_deep_foreign.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/abstract_types/use_type_fn_deep_foreign.rs)
  pins a three-hop foreign chain front-to-back, and
  [use_type_fn_reverse_order.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/abstract_types/use_type_fn_reverse_order.rs)
  writes the same chain back-to-front and asserts a value flows through it at runtime; together they
  exercise the transitive context grounding and pin its order-independence.
- [use_type_fn_extend.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/abstract_types/use_type_fn_extend.rs)
  combines an abstract type imported with `#[use_type]` with a supertrait added by `#[extend]` on a
  `#[cgp_fn]`.
- [use_type_foreign_getter.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/abstract_types/use_type_foreign_getter.rs)
  uses the foreign `in App` form on a `#[cgp_auto_getter]`, rewriting the return type to
  `<App as HasUserIdType>::UserId` and adding the `App: HasUserIdType` bound to the trait;
  [use_type_uses_supertrait.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/abstract_types/use_type_uses_supertrait.rs)
  re-imports an abstract type that already arrives as the supertrait of a trait pulled in by
  `#[uses]`, so the body can name the bare alias.
- [use_type_fn_expr_path.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/abstract_types/use_type_fn_expr_path.rs)
  covers the expression-path rewrite and its arity boundary: an alias qualifying an
  associated-function call and an associated-const read are both rewritten to the qualified-type
  form (with a `let` annotation in the same body pinning that the type-position rewrite still works
  alongside), while a bare single-segment alias naming a unit struct in expression position is left
  as the value it is.
- [use_type_generic_param.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/abstract_types/use_type_generic_param.rs)
  covers an alias that collides with a generic parameter,
  [use_type_path_qualified.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/abstract_types/use_type_path_qualified.rs)
  the path-qualified trait form the `.` separator enables, and
  [implicit_arguments/cgp_fn_multi_and_use_type.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/implicit_arguments/cgp_fn_multi_and_use_type.rs)
  the generic-argument trait form (`HasFooType<X>.Foo`).
- [use_type_fn_trait_arg_alias.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/abstract_types/use_type_fn_trait_arg_alias.rs)
  pins that a trait path's *own generic argument* is grounded like a context (`HasPoolType<Db>`
  becoming `HasPoolType<<Self as HasDbType>::Db>` in the rewritten signature and the appended
  supertrait alike), that grounding composes with pinning the type imported from that trait, and
  that a three-hop chain threaded entirely through trait arguments grounds level by level, the
  trait-argument analogue of the context chain in `use_type_fn_deep_foreign`;
  [use_type_trait_arg_component.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/abstract_types/use_type_trait_arg_component.rs)
  carries the same import across the `#[cgp_component]` and `#[cgp_impl]` pair, so both the
  supertrait path and the predicate path are exercised on one wired context.
- [use_type_fn_generic_trait_equality.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/abstract_types/use_type_fn_generic_trait_equality.rs)
  pins the pin-into-argument-list merge: a pin on the generic `HasFooType<u8>` emits
  `Self: HasFooType<u8, Foo = u32>`, two pins on one trait land in the same list while a plain
  generic import beside them keeps its bare bound, and a pin on a *lifetime*-carrying trait emits
  `Self: HasRefType<'a, Ref = &'a str>`, the ordering-sensitive case, since Rust requires the
  lifetime to lead the list and the binding to trail it.
- [use_type_fn_shared_context.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/abstract_types/use_type_fn_shared_context.rs)
  pins a diamond in the grounding graph (two imports naming one alias as their context), which is
  the acyclic shape the cycle check must not mistake for a cycle.
- [use_type_fn_stacked_attributes.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/abstract_types/use_type_fn_stacked_attributes.rs)
  pins that several `#[use_type]` attributes stacked on one item behave as the combined
  comma-separated form, in the case where the equivalence could plausibly break: a pin whose
  right-hand side names an alias imported by a *different attribute* (`{Foo = Vec<Bar>}` above
  `HasBarType.Bar`). Both stacking orders are pinned, since resolution grounds a spec against its
  dependencies rather than against the specs preceding it: the collector flattens every attribute's
  specs into one list before any of them is resolved.

The open import has tests of its own:

- The [`use_type_desugar`](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/use_type_desugar_tests.rs) target of
  `cgp-macro-tests` checks the contextual `open` keyword and an open name's own arguments, a
  lifetime included (`open_parse.rs`), the pin of each import form, with the trait's and the
  type's own arguments (`open_bound.rs`), and the rewrite of each written form against the rewrite
  table, with the forms it leaves as written and the arguments' order (`open_rewrite.rs`).
- [abstract_types/use_type_fn_open.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/abstract_types/use_type_fn_open.rs)
  snapshots a consumer's expansion with an opened struct, enum, and tuple struct.
- The `open_*` files of `cgp-tests`' `cgp_modules` target run consumers of module types: structs and
  a tuple struct beside a context field of the alias (`open_structs.rs`), enum variants
  (`open_enums.rs`), a type alias (`open_aliases.rs`), renamed and foreign imports and
  `#[cgp_impl]` (`open_paths.rs`), an open import on `#[cgp_module]` (`open_in_modules.rs`), host
  and body forms (`open_forms.rs`), a generic module's types opened by the trait's and the type's
  own arguments (`open_generic_modules.rs`), and a hand-written trait's associated type opened with
  a lifetime argument (`open_hand_written.rs`).

The rejection cases are pinned in
[parser_rejections/use_type.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/parser_rejections/use_type.rs):
a `=` equality on a component; a plain import of a generic associated type; an open import with a
binding or a bound among its own arguments; an open import with an equality, on a component with a
default method, on the getters, and beside a plain import of the same type; a duplicate identifier
or alias across specs, within one braced list, and on a component; and five grounding cycles: a
self-referential context, a two-spec cycle, a three-spec cycle (which a check comparing only
adjacent pairs would miss), a cycle running through a trait argument rather than an `in` clause, and
a cycle on a component trait rather than a function.

Five `cargo-cgp` UI fixtures pin the post-codegen behavior the attribute defers to the compiler
(`cargo-cgp` files each by the quality of the output it renders):

- [`checks/check-trait-failure/use-type/use_type_foreign_unsatisfied.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/use-type/use_type_foreign_unsatisfied.rs)
  (a foreign `in Types` bound *enforced* on the trait rather than dropped) and
  [`checks/check-trait-failure/use-type/use_type_nested_unsatisfied.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/use-type/use_type_nested_unsatisfied.rs)
  (the same at a nested two-hop depth) are both the
  [check-trait-failure](../../../errors/checks/check-trait-failure.md) class.
- [`lowering/unresolved-imported-type/use_type_unknown_assoc.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/unresolved-imported-type/use_type_unknown_assoc.rs)
  (a misnamed imported associated type lowered into an unresolvable path, whose caret confirms the
  substitution preserves the user's identifier span) is the
  [unresolved-imported-type](../../../errors/lowering/unresolved-imported-type.md) class.
- [`ok/use_type_alias_in_expr_path.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/ok/use_type_alias_in_expr_path.rs)
  is the end-to-end regression pin for the expression-path rewrite: one program reading an alias as
  a call qualifier, in a `where` predicate, in an `#[implicit]` annotation, and in a return type,
  and compiling silently. Its macro-level counterpart, which also pins the arity boundary, is the
  `use_type_fn_expr_path` snapshot.
- [`ok/use_type_pin_nested_alias.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/ok/use_type_pin_nested_alias.rs)
  is the end-to-end regression pin for the pin substitution described above: a nested alias in an
  equality pin's right-hand side, compiling silently. Its macro-level counterpart is the
  `use_type_fn_equality_nested` snapshot.

## Source

- The `use_type/` submodule in
  [cgp-macro-core/src/types/attributes/use_type/](https://github.com/contextgeneric/cgp/tree/main/crates/macros/cgp-macro-core/src/types/attributes/use_type/):
  `attribute.rs` (`UseTypeAttribute`, its parser, and the `groundable_types` positions), `ident.rs`
  (`UseTypeIdent`), `attributes.rs` (`UseTypeAttributes`, `resolved_specs`, `resolved_specs_for`,
  and the two `transform_item_*` entry points), `grounding.rs` (`ground_specs` and the depth-first
  `Grounding` walk that grounds in dependency order and rejects a cycle), and `type_predicates.rs`
  (`derive_use_type_predicates`, `forbid_duplicate_aliases`, and the equality-unification helpers).
- The open import's rewrite is `OpenModuleTypes` in
  [cgp-macro-core/src/visitors/open_module_types.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/visitors/open_module_types.rs).
- `PathWithTypeArgs::to_bound_tokens` in
  [cgp-macro-core/src/types/ident/path_with_type_args.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/ident/path_with_type_args.rs)
  renders a trait path with associated-type bindings merged into its own argument list, the form a
  pinned bound requires.
- The substitution visitor is `SubstituteAbstractTypes` in
  [cgp-macro-core/src/visitors/substitute_abstract_type.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/visitors/substitute_abstract_type.rs),
  which also holds the shared `bare_alias_ident` guard; its read-only counterpart
  `CollectBareAliases` is in
  [collect_bare_aliases.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/visitors/collect_bare_aliases.rs).
- The hosts that drive it: [entrypoints/cgp_component.md](../../entrypoints/cgp_component.md),
  [entrypoints/cgp_impl.md](../../entrypoints/cgp_impl.md), and
  [entrypoints/cgp_fn.md](../../entrypoints/cgp_fn.md).
