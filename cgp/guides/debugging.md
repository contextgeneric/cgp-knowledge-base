# Debugging CGP compile errors

A broken CGP wiring rarely fails where it is wrong; it fails wherever the wiring is finally used,
often as a wall of errors naming deeply nested types; this guide is the playbook for tracing such an
error back to its cause. The fastest path, though, is usually not to trace it by hand at all: **run
[`cargo-cgp`](../../cargo-cgp/reference/usage.md) first**, since it does this tracing for you, and
treat the hand techniques in this guide as the fallback for when it is unavailable or leaves an
error unrewritten.

## The shape of CGP errors

The first thing to internalize is that CGP wiring is resolved *lazily*, so a single missing or wrong
entry does not error at the entry; it errors at every place that transitively needs it. A context
assembles its behavior from a table of
[`DelegateComponent`](../reference/traits/delegate_component.md) entries, and the compiler only
checks that a provider's dependencies are met when something actually calls the consumer trait. One
unsatisfied dependency deep in the graph therefore surfaces as a cascade of failures on
unrelated-looking lines, and the *count* of errors tells you nothing about the number of mistakes: a
dozen errors are usually one broken link seen from a dozen angles. Fix the first root cause and the
cascade collapses.

The second thing is that the errors quote *generated* code, so they name types you never wrote. A
component's wiring runs through [`IsProviderFor`](../reference/traits/is_provider_for.md),
`DelegateComponent`, [`CanUseComponent`](../reference/traits/can_use_component.md),
`RedirectLookup`, and the type-level `PathCons`/`Symbol`/`Chars` lists, and a failure prints these
in full. The nested types are noise until you learn to read past them to the one trait and the one
context that actually failed. The techniques below are all ways to cut through that noise: read the
error's shape, move the error to where the mistake is, or shrink the program until the mistake is
the only thing left.

## Reach for cargo-cgp first

Before applying any technique in this guide, reach for [`cargo-cgp`](../../cargo-cgp/README.md),
CGP's first-class error toolchain, because it automates by machine exactly what the rest of this
guide does by hand. Run `cargo cgp check` in place of `cargo check`: it compiles on a pinned nightly
whose next-generation trait solver *un-hides* the buried dependency errors that stable Rust
suppresses, and it rewrites the classes it recognizes into a compact, root-cause-first form: a
`[CGP-Exxx]` headline over a `cargo tree`-style dependency chain that names the real cause. For the
common wiring mistakes (a missing field, an unwired component, an unmet dependency), the cause you
would otherwise trace through a cascade is already at the top of the output.
[Installation](../../cargo-cgp/reference/installation.md) says how to install it, and
[usage](../../cargo-cgp/reference/usage.md) how to run it.

**The rest of this guide is the fallback.** Reach for the hand techniques below when `cargo-cgp` is
not available on the machine, when it leaves an error largely as `rustc` wrote it (it reshapes the
common classes but not every one, so a getter over `Option<&Path>`, for instance, still gets the
compiler's `E0277` on the macro attribute), or when you want to understand the raw diagnostic
behind a reshaped one. In every such case the shape-reading, grepping, check-promotion, and
reduction moves that follow still apply to the underlying compiler output, which is the same output
`cargo-cgp` starts from.

## Read the error's shape before its contents

Most CGP errors are one of a few shapes, and recognizing the shape tells you what kind of mistake
you are looking for before you decode a single nested type. Learn to read the *trait* in the error
and ignore the type arguments on a first pass.

An unsatisfied **`IsProviderFor<Component, Context, Params>`** bound means "this provider is not a
valid provider for this component, because one of its own dependencies is missing." The macros
attach `IsProviderFor` to every provider under the same `where` clause the provider needs, precisely
so that a missing transitive requirement is named here rather than swallowed. When you see
`SomeProvider: IsProviderFor<FooComponent, MyContext, ...>` is not satisfied, read it as
"`MyContext` is missing something `SomeProvider` needs to implement `Foo`," and look at the
provider's dependencies for the one the context does not supply.

An unsatisfied **`DelegateComponent<Key>`** or **`Namespace<Table>`** bound means the *lookup*
failed: the context (or namespace) has no entry for that key. A `CanUseComponent<Component>` failure
is the same thing one level up, the check assertion that a context can actually use a component, and
its cause is always further down the note chain, at the `IsProviderFor` or `DelegateComponent` that
really failed.

One error shape is especially worth recognizing: **"the trait `X` is not implemented for `T`"
immediately followed by a `help:` note saying "the trait `X` is conditionally implemented for `T`"**
(often with a slightly different generic parameter name). This near-contradiction means an impl exists but a
nested requirement inside it is unmet, or two candidate impls make the choice ambiguous: the
compiler found the impl but could not commit to it. Do not trust the `help:`; the real cause is a
bound the impl carries that does not hold. The same shape appears when a generated impl carries a
bound that can never hold, such as a `Self`-keyed bound landing on an impl whose `Self` is a
`PathCons<..>` path.

When a type in the error is elided as `...`, the full form is written to a file the compiler names
in a final note (`the full name for the type has been written to '….long-type-….txt'`). Reading that
file is how you recover *which* path or *which* context the error is really about; the elided middle
is frequently the one segment that reveals the mistake, as when a dependency's context parameter
turns out to be a `PathCons<..>` path rather than the real context.

## Grep for the suspected line

When you already suspect what went wrong, grep the captured error output for the one line that would
confirm it rather than reading the cascade top to bottom. A CGP failure routinely runs to hundreds
of lines, one mistake repeated at every dependent provider, each block naming generated types you
never wrote, so reading all of it to recover a fact you could have searched for wastes both effort
and context. Capture the build output to a file first, targeting the smallest failing unit so the
cascade does not multiply across crates, then work the file with `grep -n` so every match carries a
line number you can open directly:

```bash
cargo check -p <crate> 2>&1 | tee /tmp/cgp-error.txt   # or a single --test / example
```

This is the cheap alternative to handing the whole log to a sub-agent: grep when a targeted search
answers your question, and
[delegate](https://github.com/contextgeneric/cgp-skills/blob/main/cgp/references/error-extraction.md)
only when it will not. It pays off most when your suspicion is right (a field you think you forgot,
a key you think you wired twice, a cycle you think you introduced), because then a single grep
either confirms the cause and points at the fix, or rules it out and redirects you, for the price of
a few lines.

Grep the error headlines first, because that one search classifies everything.
`grep -nE '^error' /tmp/cgp-error.txt` prints one line per error block, the code and the trait it
names, which is the whole of [reading the error's shape](#read-the-errors-shape-before-its-contents)
recovered without scrolling. From the headlines alone you know whether you face a dependency error
(`E0277`/`E0599`), a coherence conflict (`E0119`), a cycle (`E0275`), an orphan violation (`E0210`),
an unconstrained generic (`E0207`), a name-resolution failure (`E0576`/`E0433`/`E0425`), or a
mistake in how a CGP definition names its dependencies (`E0107`/`E0220`) or a wiring entry its key
(`E0782`), and the [decoder below](#common-errors-and-their-causes) says what each
means. Pair it with the tail of the file (`tail -n 3`), which shows the error count and any
`the full name for the type has been written to '…long-type-….txt'` note telling you a cause is
hiding behind an elided `...`.

Then grep one class-specific pattern to confirm the cause, because each class has a signature line
the headline points you to. Once the headline names the class, the second grep either finds the
cause or proves it absent:

| To confirm | Grep for | What the hit tells you |
|---|---|---|
| a surfaced dependency leaf (missing field or trait) | `grep -n 'help:'` | the concrete unmet bound; a `HasField<Symbol<N, Chars<…>>>` spells the field name letter-by-letter on that one line, and the paired "but trait `HasField<…>` *is* implemented" hint names the field the context *does* have |
| an unwired component | `grep -n 'DelegateComponent<.*is not implemented'` | the `help:` line ``the trait `DelegateComponent<FooComponent>` is not implemented for `App` ``, naming the component with no wiring |
| a duplicate key or generated name (`E0119`/`E0428`) | `grep -n 'conflicting implementation\|defined multiple times'` | the two carets are the two entries to reconcile |
| whether an `E0119` is on one key or between two blanket forwardings | `grep -n 'DelegateComponent<_>'` | present → two namespaces, or a namespace and a bare-key `for` loop, joined; absent → the key in the headline is claimed twice: by two entries, by an entry and the namespace that binds it, or by a path that covers a longer one |
| a lookup that passes the recursion limit (`E0275`) | `grep -n 'overflow evaluating'` | read the requirements in the notes: a cycle repeats one, a growing lookup asks for a larger type that holds the earlier one, and a long lookup gets shorter; only the last ends, and only there the `recursion limit` help is right |
| an orphan-rule violation (`E0210`/`E0117`) | `grep -n 'must be used as an argument to some local type\|only traits defined in the current crate'` | a registration into a foreign namespace with no local type |
| an unconstrained entry generic (`E0207`) | `grep -n 'is not constrained'` | the caret sits on the `<T>` that must reach the key |
| an ill-formed lowered type (`E0277` `Sized`) | `grep -n 'size for values of type\|Sized'` | an `Option<&T>` shorthand over an unsized type the macro cannot see (e.g. `Option<&Path>`); the `within` help names the type you wrote |
| a `#[use_type]` imported-name typo (`E0576`) | `grep -n 'cannot find associated type'` | the caret sits on the misspelled name |
| a dependency a CGP definition uses without declaring it | `grep -nE '^error.*__Context__\|associated type .* not found for'` | a headline on the generated context (an `E0599` on `&__Context__`, an `E0277` on `__Context__: Trait`), or an `E0220` "not found for `__Context__`", which reads "for `Self`" in a `#[cgp_fn]`, means a `#[cgp_fn]`/`#[cgp_impl]` lacks the `#[uses]`, `#[use_type]`, or component requirement for the trait or type it names; see [undeclared dependency](../errors/lowering/undeclared-dependency.md). An `E0207` on `__Context__` beside an `E0107` is a [wrong component half](../errors/lowering/wrong-component-half.md) instead |
| a `#[cgp_module]` type's parameters (`E0392`/`E0091`/`E0309`/`E0277`/`E0107`/`E0308`/`E0284`) | `grep -nE 'E0392\|E0091\|E0309\|E0284'` | a module generic, lifetime, or `Context` the type leaves unused takes a `PhantomData` field, and an associated type on `__Context__` that "may not live long enough" needs the module's outlives bound; an `E0277` "size for values of type `Self`" with a note "in `holders_types::Holder`" needs `where Self: Sized` on the function, not the `?Sized` suggestion; an `E0107` on an opened name is an open import with the wrong arguments; an `E0308` between a module trait's associated type and `labels_types::Label<…>` needs `open Label`, and an `E0284` on a type alias's `Context` needs the context written; see [module type parameter mismatch](../errors/lowering/module-type-parameters.md) |
| the wrong half of a component (`E0107`) | `grep -n 'E0107'` | the caret's trait is a consumer trait in a `#[cgp_impl]` header or a `#[use_provider]` bound, or a provider trait in `#[uses]`; name the other half, per [wrong component half](../errors/lowering/wrong-component-half.md) |
| a name a macro lowered out of scope (`E0433`/`E0425`) | `grep -nE 'E0433\|E0425'` | both print "cannot find type", so the **code** tells them apart. `E0433` (`use of undeclared type`) comes for a name before a `::`, such as an `#[impl_generics]` parameter in `Db::Row`, named in a signature where only the generated impl declares it; `E0425` (`not found in this scope`) comes for a type named alone: that parameter, or a generated name, most often the `…Component` key a `#[cgp_impl]` or `#[cgp_provider]` header derives from its trait, not imported or derived from the wrong trait |
| a getter's type shadowing its own bound (`E0404`) | `grep -n 'expected trait, found'` | the associated type of a `#[cgp_auto_getter]` or `#[cgp_getter]` trait named after the trait bounding it; write the trait by its path. The paired "you might have meant to refer to this trait" note names the trait |
| a field type disagreeing with a *wired* abstract type (`E0271`) | `grep -n 'type mismatch resolving'` | the required side is printed normalized, so a `Value == Pool<Postgres>` requirement may come from a wired `Db` rather than from anything written in the provider, so check the wiring before the provider |
| a dyn type of a `#[derive_dyn]` component that is not dyn compatible (`E0038`) | `grep -n 'is not dyn compatible'` | a note saying "because method … is `async`" means that the component declares an `async fn` under CGP's `#[async_trait]`; use the `async-trait` crate below `#[cgp_component]`, per [dyn-incompatible generated trait](../errors/lowering/dyn-incompatible-trait.md) |
| an enum dispatched through `UseDispatch` or `#[cgp_auto_dispatch]` whose variant is not served (`E0277`/`E0271`) | `grep -nE '__CgpDispatchWalk__|__CgpDispatchType__'` | a `required for` note on a walk trait such as `__CgpDispatchWalk__Encoder__encode`, for an `Either<Field<Symbol<…>, Bar>, …>`, names the variant whose step failed, and the error that holds it names the payload's missing provider, impl, or mismatched type; a `__CgpDispatchType__` bound on `Void` means an empty enum, per [check-trait failure](../errors/checks/check-trait-failure.md#when-an-enum-dispatches-through-usedispatch) |

The leaf is not always in a `help:` note: for an
[unsatisfied ordinary trait bound](../errors/checks/ordinary-trait-bound.md) (`f64: Eq`) and an
[unregistered namespace path](../errors/checks/unregistered-namespace-path.md)
(`PathCons<..>: DefaultNamespace<Ctx>`) the concrete cause *is* the `^error` headline itself, so the
first grep already carries it. A `PathCons<Symbol<…>>` key, like a field `Symbol`, spells its path
segments out on one line, so reading that single hit decodes the unbound path.

One shape defeats grep entirely, and recognizing it saves a fruitless search. If the headline grep
returns only an `E0599` "method … exists … but its trait bounds were not satisfied" (or an `E0277`
on a bare consumer trait) on a concrete context, with no `CanUseComponent`/`IsProviderFor` block
beneath it, you are looking at a [hidden dependency](../errors/hidden/unsatisfied-dependency.md):
the root cause is *absent from the output*, not merely far down it, so no grep can find it. (The
same `E0599` on `&__Context__` is an undeclared dependency instead, whose trait the `help:` names.) Do not keep searching;
[promote the error with a check](#surface-the-mistake-with-checks) and re-run,
which turns it into a surfaced `E0277` whose leaf the greps above do find.

Spawn a sub-agent instead of grepping when the search will not converge. Grep is the right tool when
you have a hypothesis to test or a single fact to pull from a class you have already identified;
hand the whole log to a sub-agent, per the
[error-extraction skill](https://github.com/contextgeneric/cgp-skills/blob/main/cgp/references/error-extraction.md),
when the headline grep shows several unrelated classes tangled together, when the cause hides behind
an elided `...` that forces you to cross-reference the `long-type-….txt` file and decode a deep
`PathCons` list, or when you have no hypothesis and the cascade is large. The dividing line is
whether you know what you are looking for: a targeted question is a grep, an open-ended read is a
delegation.

## Surface the mistake with checks

Because a lazy failure surfaces far from its cause, the most reliable first move is to force the
check *at the wiring site* with [`check_components!`](../reference/macros/check_components.md). A
standalone check trait asserts `CanUseComponent` for each component you name, so a missing
dependency errors on the checked component's line, walking through `IsProviderFor` to name the real
cause, instead of at some distant call site. Adding a check for the component you suspect turns a
confusing downstream error into one anchored at the wiring you control. The
[check-traits concept](../concepts/check-traits.md) explains why this works.

For a [higher-order provider](../concepts/higher-order-providers.md), a provider wrapping another
provider, a plain check tells you the stack is broken but not which layer, though its diagnostic
shape already leans one way: an inner-layer failure runs the `required for …` chain through both
providers' `IsProviderFor` (with a `redundant requirement hidden` note), while an outer-layer
failure stops at the outer provider and never names the inner one, as the
[higher-order provider layer failure](../errors/checks/higher-order-provider-layer.md) class
details. To force the boundary rather than read it, the `#[check_providers(...)]` attribute changes
the assertion from `CanUseComponent` on the context to `IsProviderFor` on each named provider, so a
dependency missing only from the outer wrapper errors on its line alone while one missing from the
inner provider errors on both, pinpointing the layer. When a component has generic parameters, check
it with concrete ones (`FooComponent: (Rectangle, f64)`) so the check actually instantiates the
wiring you doubt rather than leaving it generic and unchecked.

## Reduce the failure to a minimal reproduction

The single most effective technique, and the one to reach for before theorizing, is to reproduce the
symptom in the smallest self-contained program you can. A large wiring cross-cuts, so a mistake in
it produces entangled errors; the same mistake in a ten-line module produces one. Copy the failing
construct into a fresh test file, strip everything the symptom does not need, and confirm it still
fails. If it stops failing as you strip, the last thing you removed is implicated; if it keeps
failing, you now have a tractable case to reason about.

Two habits make this fast. Build the reproduction *up* rather than *down* when you are unsure what
triggers it: start from a version that compiles and add one variable at a time (one dependency, one
generic parameter, one namespace entry) until it breaks, so the last addition is the trigger. And
when two forms *should* behave identically but one fails, put both in one file as separate modules
and compile once; a side-by-side that isolates the single difference is worth more than any amount
of reasoning about why they "must" be the same. Reasoning about Rust's coherence and trait
resolution on paper is unreliable enough that a compile-and-observe loop almost always settles the
question faster than argument.

A scratch module or throwaway test is the natural place for this: it compiles quickly, and a
compile-time wiring check needs no assertions to be a test, since successful compilation *is* the
pass. Delete the scratch once it has told you what you need, or promote it to a regression test if
it pins a fixed bug.

## Inspect what the macro actually emitted

When a reproduction still puzzles you, stop guessing about the expansion and look at it. The wiring
failure is always "the emitted impls do not resolve," and you cannot reason about why until you see
the impls. [`cargo cgp expand`](../../cargo-cgp/reference/usage.md#expanding-a-target) is the way to
see them: it prints the crate after macro expansion with CGP's type-level constructs resugared, so a
key that the error rendered as a `Symbol<6, Chars<'h', …>>` list reads `Symbol!("height")` here.
Narrow it to the construct in question rather than reading a whole crate; naming a provider trait
gives you every impl of it, which is exactly "what did this component generate":

```sh
cargo cgp expand --lib --item AreaCalculator        # a trait: its definition and every impl of it
cargo cgp expand --lib --item contexts::MockApp     # a type: its HasField impls and its wiring entries
```

Reading the generated `where` clauses and the exact key types is often enough to spot the defect: a
bound on the wrong type, a path with a segment too many, a parameter that should not be there. Where
`cargo cgp expand` is unavailable, plain `cargo expand` shows the same expansion without the
resugaring; and in a project set up with the CGP test utilities, the `snapshot_*!` helpers in
`cgp-macro-test-util` (`snapshot_cgp_impl!`, `snapshot_delegate_components!`,
`snapshot_cgp_namespace!`, …) additionally emit the real generated code into the module *and*
pretty-print it into an inline snapshot you can review and keep.

Comparing two expansions side by side localizes a difference precisely. When one form works and
another does not, expand both and diff the output; the delta is the bug. A registration that fails
where an equivalent namespace body entry succeeds, for instance, shows its extra bound as a line
only one of the two expansions has. Capturing the expansion as a snapshot doubles as a permanent
regression test, so the effort is not throwaway.

## Bisect a wiring table

For a large `delegate_components!` or `cgp_namespace!` table that fails as a whole, bisect it.
Comment out entries until it compiles, then add them back a few at a time; the entry that
reintroduces the failure is the culprit, or interacts with one that is. Because the entries are
mostly independent, this converges quickly, and it works even when the error message points nowhere
useful. The same approach applies to a context that joins a namespace *and* adds its own entries:
reduce the context to just the `namespace N;` join first to confirm the namespace alone resolves,
then add the `for` loops and overrides back one at a time to find which addition conflicts.

## Common errors and their causes

A handful of specific compiler errors recur in CGP code, and each maps to a small set of causes. Use
this as a lookup once you have the error code and the trait it names.

- **`E0599` "method exists but its trait bounds were not satisfied"**: the *hidden* form of an
  unsatisfied dependency: a consumer-trait method called on a context whose wiring will not resolve.
  It names the consumer and provider traits but **hides** the dependency that actually failed,
  because the compiler drops the nested bound when a blanket impl sits among the candidate impls. Do
  not scan it for a root cause; there is none in it, so promote it with a
  [`check_components!`](../reference/macros/check_components.md) to surface one. See
  [Unsatisfied dependency (hidden)](../errors/hidden/unsatisfied-dependency.md). The exception is a
  receiver of `&__Context__`, or "no associated function … found for type parameter `__Context__`":
  that is a `#[cgp_fn]`/`#[cgp_impl]` body calling a trait it does not declare, and the `help:` names
  the trait to add to `#[uses]`; see [Undeclared dependency](../errors/lowering/undeclared-dependency.md).
- **`E0277` on `IsProviderFor<…>`, `CanUseComponent<…>`, or a consumer trait**: a dependency is
  unmet or a component is unwired. Either the context has no `DelegateComponent` entry for the
  component (wire it), or the chosen provider needs something the context does not supply (read the
  note chain to the innermost failing bound and satisfy it, or add a
  [`check_components!`](../reference/macros/check_components.md) to name it). A bound whose *key* is
  a `PathCons<..>` path (`PathCons<..>: DefaultNamespace<Ctx>` or
  `Ctx: DelegateComponent<PathCons<..>>` unsatisfied) means a namespace redirect landed on a path no
  entry binds; bind a provider there (a `#[default_impl]`, a namespace body entry, or a direct
  `@path:` line), per
  [Unregistered namespace path](../errors/checks/unregistered-namespace-path.md). A bound like
  `SomeType: IsProviderFor<…>` where `SomeType` looks like a `RedirectLookup` means the lookup
  instead resolved to a delegate that is not actually a provider for that component. The surfaced
  (checked) form names the real bound in a `help:` note; see
  [Check-trait failure](../errors/checks/check-trait-failure.md); a repeated wall of these over a
  single cause is a [verbose cascade](../errors/checks/verbose-cascade.md). When the unmet leaf is
  an *ordinary* trait (`f64: Eq`, `T: Clone`) on an abstract type or impl generic rather than a
  `HasField`, reported as its own primary `E0277` with a `help:` list of conforming standard types,
  the fix is to satisfy or relax that trait, not to wire a component; see
  [Unsatisfied ordinary trait bound](../errors/checks/ordinary-trait-bound.md).
- **`E0119` conflicting implementation of `DelegateComponent<…>` (or a namespace trait)**: two
  impls overlap for one key. The plain case is the same key *declared twice*: two
  `delegate_components!` entries for one key, two `cgp_namespace!` entries for one path, an `open`
  header colliding with a mapping; remove one (see [Conflicting
  wiring](../errors/wiring/conflicting-wiring.md)). Two namespace-specific cases have their own
  remedies: a *fully-generic* `DelegateComponent<_>`/`IsProviderFor<_, _, _>` conflict means two
  blanket forwardings overlap (joining two namespaces, or a namespace join plus a bare-key `for`
  loop); inherit rather than join, or move the loop key into a path (see [Overlapping namespace
  forwarding](../errors/wiring/namespace-forwarding-conflict.md)); a conflict on a *concrete* key
  means an entry claims a path or key the namespace already claims (a context re-wiring a
  registered path, or a child namespace redefining an inherited entry); bind only a path the
  namespace leaves unbound, and check first that the key is not simply mis-written, since a
  prefixed component must be addressed by its path rather than its bare marker (see [Namespace
  override conflict](../errors/wiring/namespace-override-conflict.md)).
- **`E0210`/`E0117` orphan-rule violation on a generated impl**: a namespace registration is being
  written for a foreign trait and foreign types. A `#[default_impl]` for a *prefixed* component
  expands to `impl Namespace for PathCons<..>` (all foreign), an unprefixed
  `#[default_impl(ForeignComponent in ForeignNamespace)]` to `impl Namespace for ForeignComponent`,
  and a `cgp_namespace!` block without `new` re-opening a foreign namespace to
  `impl ForeignNamespace for Key`, none of which a downstream crate can write. Register from the
  crate that owns the namespace, key on a local component the crate owns, use a namespace body
  entry, or inherit the namespace into a new local one (see
  [`DefaultNamespace`](../reference/traits/default_namespace.md)). See
  [Orphan-rule violation](../errors/wiring/orphan-rule.md).
- **`E0275`/overflow evaluating a requirement**: usually a resolution cycle. The classic case is
  delegating a component to [`UseContext`](../reference/providers/use_context.md) when the
  context's only implementation of that component *is* that delegation, so the lookup chases its
  own tail; break it by wiring the component to a concrete provider. This form surfaces only when
  *forced through a check* (a plain method call hides it as the `E0599` above); see [Wiring
  cycle](../errors/wiring/wiring-cycle.md). A second form is a circular namespace parent chain
  (`cgp_namespace! { new A: B }` with `new B: A`), which overflows *at the `cgp_namespace!`
  definitions* on stable Rust, and only at the use of a context that joins one under `cargo-cgp`
  (the macro rejects a self-inheriting `new A: A`); see [Namespace inheritance
  cycle](../errors/wiring/namespace-inheritance-cycle.md). For either, ignore the
  `help: increase the recursion limit` suggestion: a true cycle never terminates, so no limit
  clears it. A lookup that grows at every step, as `CanShow<Vec<T>>` for `CanShow<T>`, never ends
  either. A lookup over a long type-level list does end, and there the suggestion is the fix: its
  requirements get shorter from step to step. [The entry on
  `E0275`](../errors/error_codes/e0275.md#the-rule-behind-it) tells the three apart.
- **`E0207` unconstrained type parameter on a generated impl**: a generic parameter appears only in
  an associated-type position and so does not constrain the impl. This shows up when a *generic*
  provider is registered as a per-type default, since the provider's parameter lands only in the
  `Delegate` type; register a concrete provider instead. See
  [Unconstrained generic](../errors/wiring/unconstrained-generic.md).
- **`E0277` "the size for values of type `…` cannot be known at compilation time" on a getter or
  implicit-argument macro**: not a wiring error but a *lowering* one: an `Option<&T>` shorthand over
  a type whose size the macro cannot see (such as `Option<&Path>`) was lowered into a bound naming
  the unsized `Option<T>`. The macro rejects the shapes it can see, `Option<&[T]>` and
  `Option<&dyn Trait>`, itself. Read the sized owner instead (`Option<&PathBuf>`), or write the
  accessor by hand. See
  [Ill-formed generated type](../errors/lowering/ill-formed-generated-type.md).
- **`E0433`/`E0425` "cannot find type" on a name you expected a macro to supply**: not a wiring
  error but a *lowering* one: the name is real, and the macro put it where it does not resolve. The
  headline text is the same for both, so the code tells you where to look. An `E0433`
  (`use of undeclared type`) comes for a name before a `::`, as for an
  [`#[impl_generics]`](../reference/attributes/impl_generics.md) parameter in `Db::Row`, named in
  the trait's *signature*, where only the generated impl declares it; promote the type to an
  [abstract type](../concepts/abstract-types.md), or keep it out of the signature. An `E0425`
  (`not found in this scope`) comes for a type named alone: that parameter, or a generated
  identifier, most often the `…Component` key that a
  [`#[cgp_impl]`](../reference/macros/cgp_impl.md) or
  [`#[cgp_provider]`](../reference/macros/cgp_provider.md) header derives from its trait, with the
  caret on the trait's name. When that trait is a provider trait, the module lacks its key: import
  the key beside the trait, as `use crate::components::{Greeter, GreeterComponent};`, or name the
  trait by its path; for a trait imported under another name, or a key that `name:` renames or
  gives parameters, name the key in the attribute, as
  `#[cgp_impl(new GreetHello: GreeterComponent)]`. `cargo cgp check` reports these as `[CGP-E041]`,
  with the import as a fix, and as `[CGP-E070]`, whose `help` writes the attribute (see [Unresolved
  wiring name](../errors/wiring/unresolved-wiring-name.md)). When the trait is a component's
  *consumer* trait, or a trait that is no component at all, its *provider* trait belongs there (see
  [Wrong component half](../errors/lowering/wrong-component-half.md)). An `E0425` whose caret sits
  on a key or a value inside `delegate_components!` is a wiring name that does not resolve: a
  component not imported, a key guessed from a trait's name, or a provider never declared (see
  [Unresolved wiring name](../errors/wiring/unresolved-wiring-name.md)). An `E0425` on a bare
  `Error` is an abstract type written without its `#[use_type(HasErrorType.Error)]` import,
  whatever the `help:` says about `std::error::Error` (see [Undeclared
  dependency](../errors/lowering/undeclared-dependency.md)). See also [Out-of-scope generated
  name](../errors/lowering/out-of-scope-generated-name.md) and [Unresolved imported abstract
  type](../errors/lowering/unresolved-imported-type.md).
- **`E0107` "trait takes N generic arguments but N+1 … were supplied" or "missing generics for
  trait"**: a component's trait named in the wrong position. The CGP attributes add the context
  argument to a provider trait and leave it off a consumer trait, so a consumer trait in a
  `#[cgp_impl]` header or a `#[use_provider]` bound receives one argument too many, and a provider
  trait in `#[uses]` one too few. Name the other half; ignore the `help:` to remove or add generics.
  See [Wrong component half](../errors/lowering/wrong-component-half.md).
- **`E0392`, `E0091`, or `E0309` on a `#[cgp_module]`, or `E0107` on an open import's name**: a
  module type's generated parameters do not match its body or the import. A module generic or
  lifetime "is never used" on the `#[generics]` parameter, or `Context` on the type's name, means
  the type leaves it unused: add `PhantomData<U>`, `PhantomData<&'a ()>`, or `PhantomData<Self>`. An
  associated type on `__Context__` that "may not live long enough" for a module lifetime needs
  `#[uses(HasCurrencyType<Currency: 'a>)]` on the module, whatever rustc suggests. An `E0277` "the
  size for values of type `Self`" on the attribute, with a note on a private module type, needs
  `where Self: Sized` on the function whose signature names the type. An `E0107` on an opened name
  means the pin gives the alias the wrong arguments: open only a type with abstract types, write a
  trait argument that a default would fill, and drop a lifetime the alias lacks. An `E0308` between
  `<__Context__ as HasShapeTypes>::Label` and `shape_types::shape_types_types::Label<…>` means the
  body does not open `Label` in `#[use_type]`. An `E0284` "cannot infer type for type parameter
  `Context` declared on the type alias" means the name lacks its context, as `Amount::<App>`, or
  `Amount::<Self>` inside the call of another macro. See
  [Module type parameter mismatch](../errors/lowering/module-type-parameters.md).
- **`E0038` "the trait `DynFetcher` is not dyn compatible" on a field's dyn type**: a method of the
  trait that [`#[derive_dyn]`](../reference/attributes/derive_dyn.md) generates is an `async fn`,
  as the component declares it under CGP's `#[async_trait]`. A trait object cannot serve an
  `async fn`. Declare the method with the `async-trait` crate placed below `#[cgp_component]`,
  which boxes the future. See [Dyn-incompatible generated
  trait](../errors/lowering/dyn-incompatible-trait.md).
- **`E0782` "expected a type, found a trait" on a `delegate_components!` key**: the key names a
  consumer trait (`CanGreet`) where its component marker (`GreeterComponent`) belongs; ignore the
  `dyn` suggestion. See [Unresolved wiring name](../errors/wiring/unresolved-wiring-name.md).
- **`E0220` "associated type `Error` not found for `__Context__`"**, or "for `Self`" in a
  `#[cgp_fn]`: `Self::Error` (or another abstract type) in a CGP definition that does not import
  it; add `#[use_type(HasErrorType.Error)]`. An `E0277` on `__Context__: Trait` "required by a
  bound in" a provider trait is the related mistake of a provider omitting a requirement its
  component declares with `#[extend]` or `#[use_type]`. See [Undeclared
  dependency](../errors/lowering/undeclared-dependency.md).
- **`E0404` "expected trait, found type parameter"**: the associated type of a getter trait has the
  name of the trait that bounds it (`type Error: Error`), and the generated impl has a parameter of
  that name, which hides the trait. Write the trait by its path, as `type Error: std::error::Error`.
  See
  [a getter's type named like its bound](../errors/lowering/out-of-scope-generated-name.md#a-getters-type-named-like-its-bound).
- **`E0271` "type mismatch resolving `<Ctx as HasField<…>>::Value == T`"**: a field whose name
  matches but whose type does not. Read the required side with suspicion before hunting through the
  provider: rustc prints it *normalized*, so a requirement shown as a concrete `Pool<Postgres>` may
  have been written as a projection through an abstract type the context wires, in which case the
  two things disagreeing are both the context's own decisions: its wiring and its field. This is one
  of the few places `cargo cgp check` tells you strictly more than the raw output rather than the
  same thing more compactly: it prints both forms,
  `` `Pool<<App as HasDbType>::Db>` (`Pool<Postgres>`) ``, so the wiring to change and the type to
  compare are on the same line. The non-field sibling, where a provider pins an abstract type the
  context binds differently, has no field in it at all. Both are faces of
  [check-trait failure](../errors/checks/check-trait-failure.md).
- **A dependency demanded of a `PathCons<..>` path rather than the context**: a bound like
  `PathCons<..>: HasErrorType` means a `Self`-keyed impl-side bound leaked onto an impl whose `Self`
  is a path key. This is a macro-level defect rather than a wiring mistake; capture it as a minimal
  reproduction and check the emitting macro's lowering.

## Related documentation

- [cargo-cgp](../../cargo-cgp/README.md): CGP's error toolchain, the recommended first move this
  guide defers to; install and run it, and fall back to the hand techniques here only when it cannot
  help.
- [Error catalog](../errors/README.md): the reference companion to this guide, with one document per
  class of post-codegen error, recording the diagnostic's shape, whether the root cause is present,
  and where it sits. Where this guide is the tracing playbook, the catalog is the per-class
  reference it indexes into, including the
  [hidden unsatisfied-dependency](../errors/hidden/unsatisfied-dependency.md) class, whose
  diagnostic omits the root cause entirely.
- [Check traits](../concepts/check-traits.md): why wiring is lazy and how checks force a readable
  error at the wiring site.
- [`check_components!`](../reference/macros/check_components.md): the full checking surface,
  including `#[check_providers]` and checking generic components with concrete parameters.
- [`IsProviderFor`](../reference/traits/is_provider_for.md) and
  [`DelegateComponent`](../reference/traits/delegate_component.md): the two traits every wiring
  error is ultimately about.
- [`cgp_namespace!`](../reference/macros/cgp_namespace.md) and
  [`DefaultNamespace`](../reference/traits/default_namespace.md): the namespace-specific conflicts
  and orphan restrictions the decoder above references.
