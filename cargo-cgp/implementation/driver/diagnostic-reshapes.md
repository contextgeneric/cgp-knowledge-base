# Reshapes by class

Each section describes the reshape of one class of CGP mistake. [Diagnostic
reshapes](../reshapes/README.md) holds the rules and the order of the stages.

## Naming the traits behind a component marker

The text rewrite serves a diagnostic the resolver declined. It renames the compiler's marker-based
notes to the traits a reader thinks in, because a component marker names neither trait:

```text
required for `RectangleArea` to implement `IsProviderFor<AreaCalculatorComponent, Rectangle>`
required for the provider `RectangleArea` to implement the provider trait `AreaCalculator` for the context `Rectangle`
```

An unsatisfied `IsProviderFor` main message also gains `[CGP-E002]`, and a check's `CanUseComponent`
header stays the resolver's to word. The full dispatch applies only to a main message and the note
rename to its children, since a code belongs on a main message alone. A message whose marker is
absent from the map passes through.

**The name map inverts two links `#[cgp_component]` generates.** A provider trait carries
`IsProviderFor<Marker, …>` as a supertrait, matched by `DefId` to `cgp_component`, which yields each
provider and marker. A consumer's blanket reads `impl<C> Consumer for C where C: Provider<C>`, and
requiring the bound's self type to be the impl's tells it from the provider blanket, which bounds a
projected `Delegate`. The resolver does not use this map, since it reads names off the `DefId`s it
walks.

These points are easy to break:

- **Entries are keyed by the marker's full path,** because rustc prints a marker bare when its name
  is unique and qualified when two share it. When the keys a printed name matches stand for
  different traits, the lookup declines, so a note never names the other component's trait
  ([`same_name_marker_rename`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/resolution/same_name_marker_rename.rs)).
- **The map is lazy and consulted last, after the message parses as a wiring form,** so the walk
  over every trait never runs for a diagnostic that mentions no wiring, and the emitter needs no "is
  this CGP?" pre-check. Its initializer is a plain `fn` pointer reaching the `TyCtxt` through
  thread-local scope, so `ComponentNameMap` itself holds no compiler type. It stays valid for the
  compilation, since the traits and impls it reads are fixed by then.
- **A header reattaches a generic component's parameters while a note elides them.** The map records
  each component's parameter count, because a one-parameter component whose parameter is a tuple
  arrives in the shape of two parameters (`CanFormatPair<(u32, u64)>`).
- **The subject is named as the obligation gives it.** It is usually a provider, but a context that
  stands in as its own provider reads `` the provider `Rectangle` … for the context `Rectangle` ``.
- **A generated parameter in the context's place is not called a context:** the provider note leaves
  `__Context__` out, and the consumer note names it plainly.

**A declined consumer-method `E0599` loses rustc's method-probe advice first.** Meeting CGP's
`self`-less provider methods, the probe frames the failure as a call-syntax mistake, with a "use
associated function syntax" suggestion that is actively wrong, while the unmet bound sits in a later
note. `strip_method_probe_advice` drops that suggestion only, so rustc's others stay
([`generic_consumer_unwritten_arg`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/use-site/generic_consumer_unwritten_arg.rs),
[`undeclared_trait_on_non_context_parameter`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/undeclared_trait_on_non_context_parameter.rs)).

### Wiring overflows

**An `E0275` is worded by why the lookup never resolves, which its text does not say.** The emitter
walks the consumer obligation at the caret first, a check entry's or a consumer-method call's, and
the walk reports how it was cut:

- **A cycle** (`[CGP-E020]`, "the lookup leads back to itself"): an obligation met again among its
  ancestors
  ([`use_context_cycle`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/use_context_cycle.rs),
  [`use_context_cycle_call`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/use_context_cycle_call.rs)).
- **A lookup that grows** (`[CGP-E021]`): the depth cap reached with no repeat, worded with the
  first larger requirement
  ([`divergent_wiring`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/divergent_wiring.rs),
  [`divergent_self_wiring`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/divergent_self_wiring.rs)).

The emitter then drops the note on the generated `__Check…` trait and rustc's advice to raise the
recursion limit, which no limit satisfies. Its `help` names the provider that closes or grows the
loop, but only when a wiring entry chose that provider, so a provider held inside a higher-order
provider is not named
([`dispatcher_cycle`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/dispatcher_cycle.rs)).

**An overflow the walk does not cut keeps rustc's wording,** as does one on a check that carries a
generic parameter, whose wiring the walk cannot read
([`generic_check_cycle`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/generic_check_cycle.rs)).
The resolver never takes an `E0275`, because a walk that stops at a bound means that bound's own
evaluation overflowed, which no root cause states truly
([`cross_context_cycle_reuse_distinct`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/cross_context_cycle_reuse_distinct.rs)).
An overflow can also follow from an unresolved name, whose `{type error}` makes a lookup overflow
with no cycle. When the name is a wiring entry's, the emitter drops the overflow as
[that entry's consequence](../reshapes/wiring-names.md).

## Dropping a question-mark cascade

Once a consumer call fails and its result meets `?`, the type of `expr?` cannot be resolved, so
rustc adds a `Try` or `FromResidual` error that restates the failure and dumps the unresolved
projection. The emitter records the primary span of every CGP failure it recognizes, before
de-duplication so a dropped re-report still anchors its cascade, and drops a `?` error whose span
overlaps one. A `?` error that arrives before its failure is held, and the flush drops it once every
span is recorded, so the drop does not depend on which of the two arrives first.

The scope is deliberately tight: a `?` misuse elsewhere stays, and the resolver declines every `?`
error, since it would otherwise re-anchor one onto the call it overlaps. Only the `?` cascade is
dropped, never a `[T]: Sized` one, which can land off the failing expression, where suppressing it
would risk hiding an unrelated error
([`cascade_after_use_site`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/cascade_after_use_site.rs)).

## Rebuilding the `--explain` footer

**The `rustc --explain` footer is rebuilt for every flush, not only here.** rustc builds it from
every code it registered, a superset of what survives the emitter's drops and merges.
`rebuild_explain_footers` filters the footer's own codes rather than building a fresh set, since
rustc lists only codes with an extended explanation. If it parses no code from any footer line,
rustc reworded them, so it leaves the footer as written, a stale footer being a smaller fault than a
deleted one.

## Dropping a suggestion that names a generated identifier

A CGP macro spells the names it declares only in its expansion as reserved identifiers
(`__Context__`, the lifetime `'__a__`). rustc may suggest inserting one into the user's source,
where it does not resolve, so the suggestion is wrong as it stands. For a `Cow<str>` return of a
`#[cgp_auto_dispatch]` method, `E0106` suggests `Cow<'__a__, str>`, the lifetime of the walk's
method.

**A generated lifetime in an `E0106` suggestion becomes `'_`.** The walk lacks a lifetime that the
user's own signature elides. The tool therefore writes the suggestion's generated lifetime as the
elided `'_` and words the suggestion `` write the lifetime as `'_` ``. The help then gives the
`Cow<'_, str>` that compiles
([`auto_dispatch_hidden_return_lifetime`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/uncataloged/macro-defects/auto_dispatch_hidden_return_lifetime.rs)).
The tool does not check the fix, so the fix is `MaybeIncorrect`. These cases take another form:

- **Other alternatives:** a suggestion that also offers a lifetime the program declares keeps
  rustc's wording, which names no single lifetime.
- **Equal alternatives:** alternatives that the elision makes equal are kept once.
- **Other generated names:** a substitution that also names a generated identifier other than a
  lifetime is dropped, as for any other error.
- **An owned receiver:** its walk has no generated lifetime, so its `E0106` keeps rustc's
  `'static` suggestion.

**The edit and the drop run in two places, only in a crate that uses CGP.** The emitter applies
them as each diagnostic arrives. Lifetime errors arrive during name resolution, before an emitted
diagnostic can ask whether the crate uses CGP, so the `after_expansion` hook runs them again over
what was buffered.

**It reads the suggestion's text, because the span sits in the user's own code,** where nothing
marks it as the macro's. It removes each substitution holding a reserved name the edited file does
not contain, since a name the file spells is one the user wrote
([`reserved_lifetime_written`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/pass-through/reserved_lifetime_written.rs)).
rustc offers alternative bounds as one suggestion with several substitutions, so the wrong ones go
and the rest stay
([`generic_fn_consumer_not_in_scope`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/generic_fn_consumer_not_in_scope.rs)).
A suggestion left with none goes too, or JSON would still show its message
([`provider_trait_in_inner_bound`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/wrong-component-half/provider_trait_in_inner_bound.rs)).

Three limits follow from reading one file: a comment there that spells the name keeps the
suggestion, a reserved name the program declares in another file counts as generated, and a
suggestion left with one bound keeps rustc's plural message.

## Dropping a suggestion spliced after an attribute macro

An attribute macro's generated code carries the attribute's span, so rustc can suggest an insertion
right after its `]`, such as `#[cgp_auto_getter].as_deref()`, which no edit of the user's source can
apply
([`auto_getter_mut_option`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/uncataloged/macro-defects/auto_getter_mut_option.rs)).
`drop_attribute_splices` recognizes it by the span it edits, never its text: an insertion at a span
an attribute macro's expansion carries, exactly where that expansion's call site ends.

Three neighbors must keep their suggestions: a crate without CGP
([`attribute_splice_without_cgp`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/pass-through/attribute_splice_without_cgp.rs)), a token an attribute macro re-spanned, which is still the
user's code
([`respanned_token_suggestion`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/pass-through/respanned_token_suggestion.rs)), and the end of a function-like macro's call, a valid edit
([`function_macro_suggestion`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/pass-through/function_macro_suggestion.rs)).

## Tests

- [`tests/driver/generated_names.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/tests/driver/generated_names.rs):
  an `E0106` suggestion's generated lifetime written as `'_`, alone, beside another alternative,
  and twice, and dropped outside an `E0106`.
- [`tests/error_processing/rewrite/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-error-processing/tests/error_processing/rewrite):
  the text rewrite over a hand-built name map, including that the lazy map is not forced when no
  message matches.
- [`tests/ui/checks/check-trait-failure/generic/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/checks/check-trait-failure/generic):
  the rewrite's parameters end to end.
- [`tests/ui/wiring/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/wiring) and
  [`tests/ui/lowering/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/lowering):
  each class above, cataloged by the [error classes](../../../cgp/errors/README.md).

## Source

- [`emitter/name_resolution.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/emitter/name_resolution.rs),
  [`generated_names.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/emitter/generated_names.rs),
  [`use_type_misspelling.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/emitter/use_type_misspelling.rs),
  and
  [`attribute_splice.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/emitter/attribute_splice.rs):
  the passes, the suggestion drops, and the generated lifetime written as `'_`.
- [`component_map.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/component_map.rs)
  and
  [`cargo-cgp-error-processing/src/rewrite/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-error-processing/src/rewrite):
  the name map and the string rewrite.
