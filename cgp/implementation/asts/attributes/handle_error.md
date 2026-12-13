# `#[handle_error]`: the AST stack

`#[handle_error]` imports the abstract error of a `#[cgp_fn]` function or a `#[cgp_impl]` provider
as `Error` and rewrites their magic methods into calls of `CanRaiseErrorWithContext` and
`CanWrapErrorWithContext` in a method with a receiver, and of `CanRaiseError` and `CanWrapError` in
one without, adding the bounds they need. It is a modifier attribute that the `#[cgp_fn]` and
`#[cgp_impl]` collectors gather and the component collector rejects, and the
[attribute-modifier overview](README.md) describes the shared collection mechanism. This page covers
the attribute's AST type, the visitor that rewrites the body, and what each host injects. For the
user-facing syntax, expansion, and known issues, read the reference document
[reference/attributes/handle_error.md](../../../reference/attributes/handle_error.md).

## `HandleErrorAttribute`

The attribute parses into `HandleErrorAttribute`, which holds the comma-separated list of source
error types written in its argument, empty for a bare `#[handle_error]`. A host that takes the
attribute lowers it through these shared functions:

- **`HandleErrorAttribute::parse_into`:** parses the attribute into the collector's `Option`, and
  rejects a second `#[handle_error]` on the same item with
  `handle_error attribute can only be defined once`.
- **`HandleErrorAttribute::desugar_body`:** desugars one body through `desugar_error_handlers` and
  returns its bounds: a raise bound for each listed type, through `to_source_error_bounds`, then the
  body's bounds not already among them. The receiver picks the bound,
  `CanRaiseErrorWithContext<Type>` with one and `CanRaiseError<Type>` without, so a `#[cgp_impl]`
  block that mixes both kinds of method gets both.
- **`HandleErrorAttribute::desugar_impl_items`:** desugars each method of a `#[cgp_impl]` block
  through `desugar_body`, under its own receiver, and returns the bounds of every method, in the
  methods' order, each once; it combines the rejections of every method rather than stopping at the
  first.
- **`add_error_import`:** adds the `#[use_type(HasErrorType.Error)]` import that
  `use_error_type_attribute` builds, unless a spec already imports `Error` from a trait named
  `HasErrorType` for `Self`, under any alias, or another spec takes the alias `Error`. A spec with
  `in Context` imports another context's error, so it does not count as the item's own.

`CgpComponentAttributes`, the collector of the trait macros, rejects the attribute with a message
naming the hosts that take it.

## The visitor

`desugar_error_handlers` rewrites the magic methods of one function body and returns the bounds they
need. It takes the body, the function's receiver, whose presence alone decides between the traits
with a context and the plain ones, and a `QualifiedSelf`, the type the expansion names as the
context: `QualifiedSelf::SelfType` emits `Self`, as `#[cgp_fn]` passes, and `QualifiedSelf::Type`
emits a given context type in its place. The visitor, `ErrorHandlingVisitor`, makes these choices:

- **Order:** it rewrites an expression's receiver and arguments before the expression, so a chained
  call such as `x.raise_error::<A>().wrap_error("…")` rewrites the inner call first.
- **Bounds:** it collects them in a `Vec` without duplicates, in the order of the calls that need
  them, so the `where` clause is the same on every run.
- **Nested items:** its `visit_item_mut` does nothing, so a nested item, which has its own `Self`,
  keeps its magic methods, as the `replace_self` visitors skip nested items too.
- **Statement macros:** a `raise_error!` in statement position, such as a body's tail, parses as a
  statement macro, and `visit_stmt_mut` turns it into an expression first.
- **Macro bodies:** `visit_macro_mut` looks for a magic name at any depth of a macro's tokens: a
  magic method's name after a `.`, or a bare `raise_error` before a `!`. A body without one stays
  as written. A body with one is parsed as comma-separated expressions, rewritten, and re-emitted,
  and a body that does not parse is rejected on the magic name.
- **Errors:** it combines every rejection with `syn::Error::combine` and keeps walking, so the
  compiler reports each malformed call at once.

Each magic method's expansion is built with `parse_internal!`, every CGP item through an `exports`
marker, and the `match` arms bind `__value__` and `__error__`. With a receiver, each call passes
`Borrow::<C>::borrow(&self)` first, where `C` is the `QualifiedSelf`'s type, and every message is a
`FormattedArguments`. The visitor module's documentation holds the expansion table. The message
bounds use the binder `for<'__message>`, whose double-underscore name follows the convention for
generated names, where `'a` would shadow the lifetime a `&'a self` receiver puts on the impl. The
`match` is built with a placeholder scrutinee that the receiver replaces on the parsed `ExprMatch`,
so printing it parenthesizes a struct literal in the receiver, as
`match (Outcome { code: 1 }).into_result() { … }`.

## Spans

The expansion's spans keep locations and carets on the magic method rather than on `#[cgp_fn]`:

- **The name:** the generated call's method name, and its self type through
  `QualifiedSelf::respanned`, take the span of the magic method's name, or of `raise_error!`'s name,
  so a missing bound inside the body is reported there. In rust-analyzer, the name therefore stands
  for both the method and the self type. Go-to-definition offers the error trait's method and the
  self type's definition: the host macro and its attribute for `Self` and for the context a bare
  `impl Trait` header inserts, or the header's own `Context` in `impl<Context> Trait for Context`.
  Hover shows the method, except on `.raise_and_wrap_error` under a bare `impl Trait` header, where
  it shows the inserted context type parameter.
- **The rest:** `override_synthesized_span_deep` moves every other synthesized token, at every depth,
  onto the call's `.` or `raise_error!`'s `!`, so the `#[track_caller]` location of the call nested
  in a `match` arm is the user's line. The user's own tokens, such as the receiver and the message,
  keep their spans. In rust-analyzer, which gives no span a source text,
  `override_synthesized_span_deep` moves no token, so hover and go-to-definition work on the
  receiver and the turbofish type.
- **`.raise_and_wrap_error`:** the outer wrap call takes the name's spans, and the inner raise call
  stays synthesized and moves onto the `.`.
- **The bounds:** each bound's synthesized tokens move onto the `.` or `!` of the first call that
  needs it, so the compiler's note "unsatisfied trait bound introduced here" points at that call.
  The `.` and `!` are tokens no name resolves to, as `override_synthesized_span_deep`'s precondition
  requires.

## What the host injects

Each host runs the [`#[handle_log]`](handle_log.md#what-the-host-injects) pass first when the item
carries both attributes, so the magic methods inside a log call's fields and message are ordinary
expressions when this pass reaches them.

`#[cgp_fn]` lowers the attribute once, in `ItemCgpFn::preprocess`, after the implicit arguments'
bindings are prepended to the body:

- **The import:** `add_error_import` adds the error import to the `#[use_type]` list, which both
  `BlanketTraitBuilder::to_item_trait` and `to_item_impl` apply, so `HasErrorType` becomes the
  trait's supertrait and the bare `Error` is rewritten in the signature and the body.
- **The body:** `desugar_body` desugars the function's body with `QualifiedSelf::SelfType` and its
  receiver, and `PreprocessedItemCgpFn` keeps the bounds in `error_bounds`.
- **The impl:** `BlanketTraitBuilder::to_item_impl` joins those bounds into one `Self:` predicate,
  when there are any, placed after the `#[extend]`, `#[uses]`, and `#[extend_where]` predicates and
  before the `#[handle_log]` predicate and the implicit-argument bounds.

`#[cgp_impl]` lowers the attribute in `ItemCgpImpl::lower`, after the implicit-argument and
`#[uses]` bounds and before the `#[use_type]` transform and the provider rewrite:

- **The import:** `add_error_import` adds the error import, which the `#[use_type]` transform then
  applies to every method.
- **The bodies:** `desugar_impl_items` desugars each method with its own receiver, under the
  `QualifiedSelf` that `ItemCgpImpl::qualified_self` reads from the header:
  `QualifiedSelf::Type` with the type after `for` or `__Context__`, or `QualifiedSelf::SelfType`
  for `#[cgp_impl(Self)]`.
- **The impl:** the bounds of all methods, each once, form one `Self:` predicate, when there are
  any, which `ReplaceSelfTypeVisitor` rewrites to the context with the rest of the `where` clause
  and `#[cgp_provider]` copies to the `IsProviderFor` impl.

The expansion names the context type rather than `Self` for the spans alone: the emitted type keeps
the span of the magic method's name, while a `Self` that `ReplaceSelfTypeVisitor` replaced would
take the context type's own span. The expansion's text is the same either way.

## Tests

The unit tests drive `desugar_error_handlers` and the lowering's shared functions directly, and
compare their output with expressions written from the expansion table as token text:

- [error_handling_desugar/expansion.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/error_handling_desugar/expansion.rs)
  checks every magic-method form, `raise_error!` at a body's tail and inside an expression included,
  against every receiver form and none, under `QualifiedSelf::SelfType` and two
  `QualifiedSelf::Type` contexts.
- [error_handling_desugar/bound_order.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/error_handling_desugar/bound_order.rs)
  checks that the bounds follow the order of the calls that need them, each once, through repeats
  and a call nested in another's message.
- [error_handling_desugar/desugar_body.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/error_handling_desugar/desugar_body.rs)
  checks that `desugar_body` puts the listed source errors' bounds first, in the attribute's order,
  and joins the body's bounds once each, a listed type named again in a turbofish included, that
  `desugar_impl_items` joins the bounds of a block's methods in order, once each, under each
  method's receiver, and, in `listed_bounds_follow_each_methods_receiver`, that a listed type gives
  the bound with a context to a method with a receiver and the plain bound to one without.
- [error_handling_desugar/qualified_self.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/error_handling_desugar/qualified_self.rs)
  checks the context type `ItemCgpImpl::qualified_self` reads from each `#[cgp_impl]` header form,
  which the integration tests cannot tell apart, since the provider rewrite turns an emitted `Self`
  into the same text.
- [error_handling_desugar/error_import.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/error_handling_desugar/error_import.rs)
  checks that `add_error_import` adds the import exactly when no spec imports the error type for
  `Self` or takes the alias `Error`, an import with `in Context` included.
- [error_handling_desugar/scope.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/error_handling_desugar/scope.rs)
  checks that a nested item and path calls stay as written, that a macro body is rewritten only when
  it holds a magic method, which a plain `wrap_error` name or a path-qualified `raise_error!` is not, that a closure is rewritten, and that a struct literal in the receiver is
  parenthesized.
- [parser_rejections/handle_error.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/parser_rejections/handle_error.rs)
  pins each rejection with its message: a message on `.raise_error()`, an empty, doubled, lifetime,
  or `_` turbofish, a turbofish on `.wrap_error()`, a missing or non-literal message, a magic method
  in a macro body that does not parse, a `raise_error!` body that does not parse, a second
  `#[handle_error]` on a function or a provider, and the attribute on each trait macro, and checks
  that every rejection in a body, and in every method of a provider, is reported.

The integration tests run `#[handle_error]` functions on contexts with test-local error providers,
and one with an error backend:

- [error_handling/magic_methods.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/error_handling/magic_methods.rs)
  runs each magic method end to end, with a receiver, through the components with a context whose
  providers read the context, and without one, through the plain components, then a message under
  each other receiver form, `&'a self` included, in a function generic over a type, and with a named
  format argument.
- [error_handling/locations.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/error_handling/locations.rs)
  checks that every raise and wrap records the line of its magic method, for both halves of
  `.raise_and_wrap_error`, in a function and in a provider.
- [error_handling/evaluation.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/error_handling/evaluation.rs)
  checks that a message's arguments run only on the error path, with an `.await` among them in an
  `async fn` whose future is `Send`, and that a `?` among them returns from the function.
- [error_handling/cgp_impl.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/error_handling/cgp_impl.rs)
  runs providers with the bare header, with `for Context` and a pinned import, and in the
  `#[cgp_impl(Self)]` form, with a `&self`, a `&mut self`, and without a receiver.
- [error_handling/error_import.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/error_handling/error_import.rs)
  runs functions that import the error type themselves, plainly, pinned, and under an alias.
- [error_handling/hygiene.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/error_handling/hygiene.rs)
  compiles a function with a receiver, one without, and a provider in a module that does not import
  the prelude.
- [error_handling/impl_generics.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/error_handling/impl_generics.rs)
  runs a function that also carries `#[impl_generics]`, and whose message formats an implicit
  argument of the impl-only type.
- [error_handling/scope.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/error_handling/scope.rs)
  runs a magic method inside `vec![…]`, a nested item's own `raise_error!`, and a path call to a
  method named `wrap_error`.
- [error_handling/context_details.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/error_handling/context_details.rs)
  raises a message from a context that borrows, through a higher-order raiser with a context that
  adds the context's session before `DisplayError` raises it as a `String`.
- [error_handling/without_context.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/error_handling/without_context.rs)
  checks that `RaiseErrorWithoutContext` and `WrapErrorWithoutContext` serve a raise and a wrap with
  a receiver through the context's plain raiser and wrapper, wired by bare keys and by
  `@cgp.core.error` paths.
- [error_handling/display_error_messages.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/error_handling/display_error_messages.rs)
  and
  [error_handling/display_error_forwarding.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/error_handling/display_error_forwarding.rs)
  check that `DisplayError` formats a `FormattedArguments`, and a `Display` source or detail, into a
  `String` and forwards it to the context's own `String` raiser or wrapper.

Build checks outside the integration targets cover the expansion:

- [cgp-no-std-tests/src/lib.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-no-std-tests/src/lib.rs)
  builds a `#[handle_error]` function for `x86_64-unknown-none`, with and without `alloc`.
- [cgp-tests/src/generated_docs.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/src/generated_docs.rs)
  denies `missing_docs` over a `#[handle_error]` function and provider.

The snapshots that use every magic method are indexed in
[entrypoints/cgp_fn.md](../../entrypoints/cgp_fn.md#snapshots) for `#[cgp_fn]` and
[entrypoints/cgp_impl.md](../../entrypoints/cgp_impl.md#snapshots) for `#[cgp_impl]`.

## Source

- `HandleErrorAttribute`, `add_error_import`, `to_source_error_bounds`, and
  `use_error_type_attribute` are in
  [cgp-macro-core/src/types/attributes/handle_error/](https://github.com/contextgeneric/cgp/tree/main/crates/macros/cgp-macro-core/src/types/attributes/handle_error/).
- `desugar_error_handlers`, `ErrorHandlingVisitor`, and `QualifiedSelf` are in
  [cgp-macro-core/src/visitors/handle_error.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/visitors/handle_error.rs).
- `override_synthesized_span_deep` is in
  [cgp-macro-core/src/functions/override_span.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/functions/override_span.rs).
- The collector is `FunctionAttributes` in
  [function.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/attributes/function.rs),
  and the host that drives it is [entrypoints/cgp_fn.md](../../entrypoints/cgp_fn.md);
  `CgpImplAttributes` and `ItemCgpImpl::lower` are in
  [cgp_impl_attributes.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/attributes/cgp_impl_attributes.rs)
  and [cgp_impl/item.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/cgp_impl/item.rs); the
  rejection is in `CgpComponentAttributes`, in
  [cgp_component_attributes.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/attributes/cgp_component_attributes.rs).
