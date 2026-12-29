# The `cgp_producer` AST stack

The `cgp_producer` stack is the two AST types `#[cgp_producer]` moves through, `ItemCgpProducer` and
`PreprocessedCgpProducer`, ending in the `EvaluatedHandlerFn` intermediate representation (IR) it
shares with `#[cgp_computer]`. Data flows in one direction: an optional provider-name `Ident` plus a
`syn::ItemFn` become `ItemCgpProducer`, which `preprocess`es into `PreprocessedCgpProducer`, whose
`eval` builds the IR out of `cgp-macro-core` AST nodes for the entrypoint to lower. The
[entrypoint document](../entrypoints/cgp_producer.md) covers what the macro emits; this document
covers the types.

## `ItemCgpProducer`

`ItemCgpProducer` is the raw input stage: the attribute's optional provider name and the annotated
function. Its `preprocess` runs the producer's signature checks, each a private `check_*` method
that rejects through `Error::new_spanned` (no parameters, not `async`, no generic parameters),
rejects an `impl Trait` anywhere in the return type through the `find_impl_trait` visitor, and
then resolves the three facts the next stage needs. The provider name is the attribute identifier,
or the function name in PascalCase from [`pascal_case_ident`](../framework.md#derived-names). The
output type is the return type, read as `()` when omitted, by the shared `return_type` helper.
Whether the function is fallible comes from [`MaybeResultType`](cgp_computer.md#mayberesulttype),
which rejects a `Result` with one argument.

## `PreprocessedCgpProducer`

`PreprocessedCgpProducer` holds the resolved provider name, the function, the output type, and the
flag `is_fallible`. Its `eval` builds the
[`EvaluatedHandlerFn`](cgp_computer.md#evaluatedhandlerfn) IR:

- the provider as an `ItemCgpProvider` with `new` set and `ProducerComponent` given explicitly as
  its component, wrapping a `Producer<__Context__, __Code__>` impl whose `produce` calls the
  function, with its boundary tokens re-spanned onto the function identifier by
  `override_item_span`;
- the wiring as a `DelegateTable` mapping all eight handler components to `PromoteProducer<Self>`,
  or to `PromoteTryProducer<Self>` for a fallible function, with the `:` operator.

Both nodes are built with `parse_internal!` from quoted tokens, naming every CGP item through the
crate's `exports` markers.
