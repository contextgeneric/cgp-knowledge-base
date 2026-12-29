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

Grep the error headlines first. `grep -nE '^error' /tmp/cgp-error.txt` prints one line for each
error block, with its code and the trait it names. That is most of [the error's
shape](#read-the-errors-shape-before-its-contents), without scrolling. The end of the file, as
`tail -n 3` prints it, has the number of errors and any note on a `long-type-….txt` file.

Then look the code up in [the table by code](../errors/README.md#the-classes-by-code), which leads
to the document on the class. A code that several classes share has a search for most of them,
which you run on the same file:

```bash
grep -n 'HasField<.*is not implemented' /tmp/cgp-error.txt   # a missing field
grep -n '^error.*DelegateComponent<_>' /tmp/cgp-error.txt    # two namespaces that overlap
```

A hit often holds the cause itself. A `HasField<Symbol<N, Chars<…>>>` spells the name of the field
letter by letter on that one line, and a `PathCons<Symbol<…>>` key spells its path in the same way.
For an [ordinary trait bound](../errors/checks/ordinary-trait-bound.md) such as `f64: Eq`, and for
an [unregistered namespace path](../errors/checks/unregistered-namespace-path.md), the headline is
the cause.

One shape defeats grep. When the headlines hold only an `E0599`, "method … exists … but its trait
bounds were not satisfied", on a concrete context, you have a [hidden
dependency](../errors/hidden/unsatisfied-dependency.md). The output does not contain its cause, so
do not keep searching. [Promote the error with a check](#surface-the-mistake-with-checks) and run
the build again, which gives an `E0277` that the searches do find. The same `E0599` on
`&__Context__` is an undeclared dependency instead, and its `help:` names the trait.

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
then add the `for` loops and the context's own entries back one at a time to find which addition
conflicts.
