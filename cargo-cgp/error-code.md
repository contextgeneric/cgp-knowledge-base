# CGP Error Codes

`cargo-cgp` puts a stable code on every main message it rewrites into a CGP-specific one and on every
entry of the dependency tree it renders, and this catalog says what each code means, what it reads,
how to fix it, and which [error class](../cgp/errors/README.md) holds its example. The class document
shows the program behind a message, the raw compiler output, and the fixtures that pin it.

The hundreds digit says what a code classifies. A **`CGP-E0xx`** code names a main message, the
diagnostic's headline, and a **`CGP-E1xx`** code names one dependency-tree entry: `CGP-E101` to
`CGP-E109` for the steps of the chain, and `CGP-E110` onward for the root causes it ends at.

## The code scheme

A CGP error code is the letters `CGP-E` and three digits, in square brackets at the start of the
rewritten message:

```text
error[E0277]: [CGP-E001] missing field `height` on `Rectangle`
```

**The diagnostic's own Rust code is always kept,** because the rewrite restates the error rather than
reclassifying it. `E0277` still explains with `rustc --explain`, the prefix keeps the two namespaces
apart, and searching the output for `CGP-E001` confirms a class.

## When a code is assigned

A code is assigned only when `cargo-cgp` rewrote the main message and identified it as a class of CGP
error. A diagnostic whose main message is not a CGP class keeps rustc's message and plain header, even
when its sub-messages were rewritten. The [uncoded rewrites](#uncoded-rewrites) list each such rewrite.

## Codes

The headline codes come in family blocks of ten, and the block says how the tool recovers the mistake:

| Block | Family | How the tool recovers it |
| --- | --- | --- |
| `CGP-E001` to `CGP-E009` | A trait the context cannot use | The [typed resolver](implementation/typed-resolution/overview.md), with a `root cause:` note over the chain |
| `CGP-E010` to `CGP-E019` | Conflicting wiring and structural mistakes | The generated items at the caret; rustc's carets show the colliding entries |
| `CGP-E020` to `CGP-E029` | Endless lookups and coherence | A walk of the lookup, or the impls at the carets |
| `CGP-E030` to `CGP-E039` | Macro input mistakes | The generated item holding the failing token |
| `CGP-E040` to `CGP-E049` | Unresolved wiring names | The name's position in the wiring, read once name resolution is over |
| `CGP-E050` to `CGP-E059` | Extensible data | The typed resolver |
| `CGP-E060` to `CGP-E069` | Structural mistakes | The generated items at the caret |
| `CGP-E070` to `CGP-E079` | More macro input mistakes | The provider header at the caret, read once name resolution is over, the impl a composite lowers to, or the type of a module that the error names |
| `CGP-E080` to `CGP-E089` | Bodies that `#[handle_error]` and `#[handle_log]` rewrite | The magic method's or macro's expansion at the caret, in an impl that `#[cgp_fn]`, `#[cgp_impl]`, or `#[cgp_module]` lowered |

[Diagnostic reshapes](implementation/reshapes/README.md) explains how each family is
recognized. Each entry below gives the message, the mistake, what the tool does with rustc's output,
the fix, and the class.

### `CGP-E001`: consumer trait not implemented

- **Message:** `` [CGP-E001] <cause> ``, the root cause in the sentence its tree code words
  (`` [CGP-E001] missing field `height` on `Rectangle` ``).
  - **Several causes:** missing fields, wiring, or table entries on one owner, or data traits one type
    lacks, are stated together (`` missing fields `first_name` and `last_name` on `Person` ``). A list
    of more than four names the first three and counts the rest
    (`` missing fields `alpha`, `beta`, `gamma`, and 3 more on `App` ``).
  - **Mixed causes:** the class sentence with their count,
    `` the consumer trait `<Consumer>` is not implemented for context `<Context>`: 2 root causes ``,
    with `traits` and `are` when a failure spans several components.
- **Means:** the context cannot use a component it is expected to use. The wiring is missing, or a
  transitive dependency of the wired provider is unmet, so the blanket impl that gives the context its
  consumer trait does not apply.
- **From:** an unsatisfied `CanUseComponent` bound at a check entry, a consumer-method call (`E0599`)
  on a context or on a type parameter without the bound, a call to a generic function whose
  consumer-trait bound the context fails, a consumer-trait bound in an impl's own `where` clause, or a
  `Key -> Table` entry whose table lacks the key. A `CanUseComponent` failure the resolver declines
  keeps rustc's notes under the class sentence.
- **Fix:** follow the `root cause:` note. A `help` names each fix the tool can confirm.
- **Class:** [check-trait failure](../cgp/errors/checks/check-trait-failure.md).

### `CGP-E002`: provider trait not implemented

- **Message:** `` [CGP-E002] <cause> ``, by the rules of `CGP-E001`. The class sentence is
  `` the provider trait `<Provider trait>` with context `<Context>` is not implemented for provider `<Provider>` ``.
- **Means:** a provider fails to implement its provider trait for the context, because its impl-side
  dependencies do not hold.
- **From:** a failing `#[check_providers(...)]` entry, or a call through the provider's own path
  (`Add::try_compute(&App, …)`). The tree starts at that provider, whatever the context wires. Any
  other resolved failure takes its code from the trait its anchor recovered, even when rustc's headline
  stops on a provider's `IsProviderFor` bound, so such a block is `CGP-E001` or `CGP-E003`. A failure
  the resolver declines restates an `IsProviderFor` headline under this code and keeps rustc's notes.
- **Fix:** follow the `root cause:` note to the dependency the provider lacks.
- **Class:** [check-trait failure](../cgp/errors/checks/check-trait-failure.md), and
  [unsatisfied dependency](../cgp/errors/hidden/unsatisfied-dependency.md) for a direct call.

### `CGP-E003`: wrapper trait not implemented

- **Message:** `` [CGP-E003] <cause> ``, by the rules of `CGP-E001`. The class sentence is
  `` the trait `<Wrapper>` is not implemented for context `<Context>` ``, naming a foreign subject or a
  type without wiring plainly (`` for `Router<Arc<App>>` ``).
- **Means:** a trait that is not a CGP component cannot be implemented, because a component it depends
  on fails. The trait is a **wrapper** the programmer wrote, such as one adding a `Send` bound over a
  consumer supertrait, or a `#[cgp_fn]` or `#[blanket_trait]` **blanket trait**. It is the `CGP-E001`
  case without a provider trait behind the failing trait.
- **From:** a raw `E0271`, `E0277`, or `E0599` inside an `impl Wrapper for Context` block, or a blanket
  trait the context cannot satisfy, by a method call or a `where` bound on a called function.
- **Fix:** follow the `root cause:` note. The tree leads with the trait, then the traits it composes.
- **Class:** [check-trait failure](../cgp/errors/checks/check-trait-failure.md).

### `CGP-E004`: field has the wrong type

- **Message:**
  `` [CGP-E004] field `<field>` on `<Context>` has type `<actual>`, but `<expected>` is required ``.
- **Means:** the field exists and derives `HasField`, so the trait bound holds, but its type is not
  the one a provider needs, so the `Value` projection fails. A field that the context gives by
  `Deref` is named on the struct that declares it, or on the context for a generic impl of `Deref`.
  A field of a tuple struct goes by its position, as in ``field `0` on `Pair` ``. An owned
  `#[implicit]` read of such a field fails on the `Value` of its getter's `ValueGetter`, `CopyField`
  or `CloneField` over `UseContext`. That projection reads the same way.
- **Both forms of the required type:** a requirement written through an
  [abstract type](../cgp/concepts/abstract-types.md) shows the projection, which points at the wiring
  entry, and what it reduces to, which the reader compares with the field:
  `` field `database` on `App` has type `Pool<Sqlite>`, but `Pool<<App as HasDbType>::Db>` (`Pool<Postgres>`) is required ``.
  A concrete requirement reduces to itself and gets no parenthetical.
- **From:** an `E0271` the resolver traced through the wiring to a `HasField` projection, or to an
  owned read's `ValueGetter` projection.
- **Fix:** change the field's type, or change the provider to accept it. The `note` shows the chain.
  Where the provider lacks something else too, the `note` lists that cause beside the field's.
- **Class:** [check-trait failure](../cgp/errors/checks/check-trait-failure.md).

### `CGP-E005`: abstract type has the wrong type

- **Message:**
  `` [CGP-E005] abstract type `<assoc>` of `<Trait>` on `<Owner>` is `<actual>`, but `<expected>` is required ``,
  reading `associated type` when the trait is not a CGP abstract-type component. The required type
  shows both forms on the rule of `CGP-E004`
  (`` but `Tx<<App as HasDbType>::Db>` (`Tx<Postgres>`) is required ``).
- **Means:** the owner supplies one type for an associated type and a provider requires another. A
  context wires `ErrorTypeProviderComponent` to `UseType<String>`, while a provider pins
  `#[use_type(HasErrorType.{Error = AppError})]`. A `UseType` entry and a hand-written impl read alike.
- **From:** an `E0271` the resolver traced through the wiring to a projection other than that of a
  field with a name. A field whose tag is a type of the program's own arrives here, with the tag in
  the trait: ``associated type `Value` of `HasField<Volume>` on `App` ``.
- **Fix:** reconcile the two sides. For a `#[cgp_type]` component a `help` names both ways:
  `` wire `<Marker>` to `UseType<<expected>>` in the wiring for `<Owner>`, or change the provider to work with `<actual>` ``.
  The `help` writes the reduced type, since it is an edit the reader types. An ordinary trait's
  associated type has no wiring entry to name, so it gets no `help`.
- **Class:** [check-trait failure](../cgp/errors/checks/check-trait-failure.md).

### `CGP-E010`–`CGP-E014`: the duplicate-key wiring-conflict family

These five codes rewrite an `E0119` on a wiring entry's impls, and each shape of collision has its own
fix. The conflict arises when a `delegate_components!` block wires a key or overlapping keys more than
once, or when two namespace entries claim one key, from a `cgp_namespace!` body, a provider's
`#[default_impl(… in …)]`, or the inheritance blanket of a `new Child: Parent` header. The redundant
`IsProviderFor` half of a generated pair is dropped, and rustc's two carets point at the entries. An
`@`-path key reads as its entry wrote it, with a generic segment named by its parameter
(`@ComputerComponent.Code.u64`).

The classes are [conflicting wiring](../cgp/errors/wiring/conflicting-wiring.md),
[overlapping namespace forwarding](../cgp/errors/wiring/namespace-forwarding-conflict.md), and
[namespace override conflict](../cgp/errors/wiring/namespace-override-conflict.md).

- **`CGP-E010`: duplicate wiring.**
  `` [CGP-E010] conflicting wiring: `<Context>` wires <key> twice ``: the same key mapped twice. A
  key is worded as what it is (`` component `<Marker>` ``, `` type `String` ``, or `` `@a.b` ``),
  with a parameter by its name (`` type `Wrap<T>` ``), and the subject is the namespace lookup trait
  for a collision inside a namespace
  (`` `DefaultImpls1<ShowImplComponent>` wires type `String` twice ``). Two bare-key `for` loops
  over one table in a namespace wire `` every key forwarded through `<Table>` ``. **Fix:** remove
  one entry.
- **`CGP-E011`: overlapping wiring.**
  `` [CGP-E011] conflicting wiring: `<Context>` wires <key>, which <source> already covers ``: two
  distinct keys that overlap, whatever the entries map them to: a generic entry over a specific one, an
  `@`-path over a namespace forwarding, or a path covering another. The source is the key that covers
  the other, whichever comes first. When neither covers the other, the key is the one they share and
  the source is the first entry's. A child namespace redefining a key it inherits takes this code, with
  the namespace as subject and the parent as source. **Fix:** remove or narrow the entry.
- **`CGP-E012`: multiple namespaces.**
  `` [CGP-E012] conflicting wiring: `<Context>` joins both `<A>` and `<B>`, but a target type in `delegate_components!` can join only one namespace ``:
  two blanket forwardings of one context that each cover every key, from two joins, of one namespace
  or of two, or a join and a bare-key `for` loop. **Fix:** join one namespace and inherit the others
  into it, or move a bare `for` key into a path.
- **`CGP-E013`: redirect collision.**
  `` [CGP-E013] conflicting wiring: `<Context>` wires <component> directly, but it is redirected to `<path>` ``:
  a direct entry colliding with an `open` header, a `=>` redirect, a `namespace` join that maps the key
  to a redirected path, or, with a namespace as subject, a binding of a key its parent redirects, as a
  bare marker for a `#[prefix]`ed component does. **Fix (in the `help`):**
  `` wire the provider `<Provider>` with the key `<path>` ``. A redirect appends a component's type
  parameters to the path, so a generic component's key takes a generic segment for each:
  `` wire the provider `UseDelegate<AreaTable>` with the key `@AreaCalculatorComponent.<Shape> Shape` ``.
  The `help` is omitted when the direct entry names no provider a reader wrote, and when it is an
  impl for every key that the program writes without a bound on the key.
- **`CGP-E014`: duplicate redirect.**
  `` [CGP-E014] conflicting wiring: `<Context>` redirects <component> twice, to `<path>` and to `<path>` ``,
  or `` twice, both times to `<path>` ``: two `open`s or `=>` mappings, an `open` of a component the
  joined namespace already redirects, one `@`-path registered twice in a `cgp_namespace!` block, or two
  `#[prefix]` attributes into one namespace, whose carets both cover `#[cgp_component]`.
  **Fix:** keep one redirect.

### `CGP-E015`–`CGP-E019`, `CGP-E060`, and `CGP-E062`: structural mistakes

These codes name a mistake in the shape of what a macro was given, which the compiler rejects through
the generated items. The raw errors name those items (`__CheckApp`, an impl's type parameter) and
carry suggestions that do not fix the program, so each rewrite uses the program's terms, drops those
suggestions, puts the fix in a `help`, and reports the mistake once, however many errors rustc gives.
A `<key>` in `CGP-E017`, `CGP-E018`, or `CGP-E019` names each type without its module path.

The classes are [conflicting wiring](../cgp/errors/wiring/conflicting-wiring.md) for `CGP-E015` and
`CGP-E016`, [unconstrained generic](../cgp/errors/wiring/unconstrained-generic.md) for
`CGP-E017` to `CGP-E019`, and
[check-trait failure](../cgp/errors/checks/check-trait-failure.md) for `CGP-E060` and `CGP-E062`,
where a check
[names no parameters](../cgp/errors/checks/check-trait-failure.md#when-a-check-names-no-parameters) or
[names no component](../cgp/errors/checks/check-trait-failure.md#when-a-check-names-no-component).

- **`CGP-E015`: a check entry that conflicts with another check.**
  `` [CGP-E015] `<macro>` checks `<entry>` twice for `<Context>` ``, from an `E0119`, with rustc's
  carets kept. **Help:** `` remove one of the two `<entry>` entries ``. From three entries on, the
  message gives the count, as `` checks `<entry>` 3 times ``, and the help reads
  `` remove all but one of the 3 `<entry>` entries ``. The `<entry>` has each type as rustc prints
  it, with its lifetimes. An entry that is listed once can conflict too:

  - **With an entry that covers some of the same types:**
    `` the check of `<entry>` for `<Context>` overlaps another one ``. **Help:**
    `` remove `<entry>`, or the check that it overlaps ``.
  - **With an impl of the table's check trait by hand:**
    `` the check of `<entry>` for `<Context>` conflicts with an impl that the program writes ``.
    **Help:** `` remove that impl, since `<macro>` writes each impl of its check trait ``.
  - **With a check of the same provider,** which `#[check_providers(...)]` names again:
    `` `<macro>` checks the provider `<Provider>` more than once for `<Context>` ``, once for the
    table. **Help:** `` name each provider once in `#[check_providers(...)]` ``.

  A `delegate_and_check_components!` table that lists an entry twice also wires it twice, so it is
  reported as `CGP-E010` alone, and the check impls' `E0119` is dropped. For a parameter that
  `#[check_params(...)]` names twice, the message names this macro, and the help reads
  `` name each parameter once in `#[check_params(...)]` ``.
- **`CGP-E016`: two check tables sharing a check-trait name.**
  `` [CGP-E016] two `<macro>` tables in one module check `<Context>` ``, where `<macro>` is
  `check_components!` or `delegate_and_check_components!`, or
  `` … name their check trait `<Name>` `` when two `#[check_trait(...)]` attributes give one name,
  which reads `` a `check_components!` table and a `delegate_and_check_components!` table … `` for
  tables of different macros. It comes from an `E0428`, with the carets labelled as the first and
  the second table. **Help:**
  `` merge the two tables, or name one table's check trait with `#[check_trait(...)]` ``, or
  `` merge the two tables, or give one of them another `#[check_trait(...)]` name ``, or
  `` give one of the tables another `#[check_trait(...)]` name `` for tables of different macros.
- **Left as rustc wrote it:** a check table whose derived check trait collides with a trait the
  program declares itself, which is no pair of tables, and a check trait of the program's own that
  it implements twice for one context, which is no table's entry.
- **`CGP-E017`: a `for` loop whose key skips its variable.**
  `` [CGP-E017] the `for` loop in the wiring of `<Context>` binds `<T>`, but its key `<key>` does not use it ``,
  or `` … in the namespace `<Namespace>` … `` for a loop in a `cgp_namespace!` body, one block in
  place of rustc's `E0207`s, with the caret on the variable. **Help:**
  `` write `<T>` in the key where the type the loop covers goes ``.
- **`CGP-E018`: a `#[default_impl]` on a generic provider impl.**
  `` [CGP-E018] `#[default_impl]` cannot register `<Provider>` for `<key>`, because the provider's impl is generic over `<T>` ``,
  from an `E0207`, for a provider generic over a type, a const, or a lifetime, or written in the
  explicit-context form. **Help:**
  `` write `<Provider>`'s impl for `<key>` alone, in the concise `#[cgp_impl]` form without `<T>` ``.
  A provider struct generic over the parameter (`#[cgp_impl(ShowWith<T>)]`) with a type as key gets
  `` write the impl for `<key>` alone, as `#[cgp_impl(<Provider at key>)]` with `<key>` in place of `<T>` ``.
  One generic over a const or a lifetime gets
  `` write one value in place of `<N>` in `#[cgp_impl(<Provider>)]`, and remove `<N>` from the impl's generic parameters ``,
  with `` one lifetime such as `'static` `` for a lifetime.
- **`CGP-E019`: a wiring entry whose key skips its generic parameters.**
  `` [CGP-E019] the entry for `<key>` in the wiring of `<Context>` binds `<T>`, but its key does not use it ``,
  or `` … in the namespace `<Namespace>` … ``, naming every such parameter
  (`` binds `T` and `U`, but its key does not use them ``). It replaces the `E0207` for each
  parameter in every impl the entry lowers to, with the caret on the first. **Help:** by what uses
  the parameter,
  `` write a concrete type in place of `<T>` in `<Provider>`, and remove `<T>` from the entry's generic parameters ``,
  `` write a concrete type in place of `<T>` where the entry uses it, and remove `<T>` from the entry's generic parameters ``
  (a table a `->` entry forwards to), or `` remove `<T>` from the entry's generic parameters ``. For
  a const parameter it asks for `a value`, and for a lifetime for
  `` a lifetime such as `'static` ``. A lifetime counts only when the entry's value uses it, as in
  rustc's own rule.
- **`CGP-E060`: a check entry that names no parameters for a component that takes some.**
  `` [CGP-E060] the check of `<entry>` on `<Context>` names no parameters, so it checks the component at the unit parameters `()` ``,
  from an `E0277` on the check impl, which rustc reports as a provider without `IsProviderFor`. The
  component's parameters may be its own (`CanCalculateArea<Shape>`) or its key's
  (`<I> FooKeyComponent<I>`). **Help:**
  `` check it at the parameters its provider implements: `#[check_params(<P>)]` `` for
  `delegate_and_check_components!`, or `` `<entry>: <P>` `` (`` `<entry>: [<P1>, <P2>]` `` for several)
  for `check_components!`. It offers only parameters the context passes the check at, a lifetime as
  `Life<'a>`, and without one the error is not reworded this way. A check impl that the program
  writes by hand is no entry, so its error names the cause instead.
- **`CGP-E061`: reserved and unused.** The code names nothing. `#[cgp_auto_dispatch]` names each
  method's hidden walk after its trait and the method, so two dispatch traits in one module may
  share a method name.
- **`CGP-E062`: a check entry that names no component.**
  `` [CGP-E062] the check of `<type>` on `<Context>` names no component ``, from an `E0277` on the
  check impl, whose `CanUseComponent` bound rustc names instead. The `<type>` stands where the
  entry's key belongs and keys no provider trait, such as a provider or a type that a dispatch table
  is keyed by. **Help:**
  `` name the key that `#[cgp_component]` defines, such as `GreeterComponent` ``. An entry with
  several parameters is reported once. rustc's error stays for an entry that puts a check of another
  key at the same place, as `[NotAKey, ShowerComponent]: [u8, u16, u32]` does, for an associated
  type that the program does not settle, for a check trait that the program writes itself, and for a
  table with `#[check_providers]`.

### `CGP-E020`: wiring that leads back to itself

- **Message:**
  `` [CGP-E020] the wiring for the consumer trait `<Consumer>` on context `<Context>` never resolves, because the lookup leads back to itself ``.
- **Means:** resolving the wiring meets a requirement it is already resolving. A component wired to
  `UseContext` with no other implementation of its consumer trait is the plain case. An `open` error
  route that raises its own `String` through `DebugError`, and a recursive data type serialized through
  providers that re-enter the context, close the same kind of loop.
- **From:** an `E0275` overflow on a `CanUseComponent` bound at a check entry, or on the consumer trait
  at a consumer-method call, whose walk meets an obligation again. The note on the generated `__Check…`
  trait and rustc's advice to raise the recursion limit are dropped.
- **Left as rustc wrote it:** an overflow whose walk is not cut, such as one through a type the compiler
  could not resolve after an earlier `E0425` or `E0412`, which is the error to fix.
- **Fix (in the `help`):**
  `` wire a provider in place of `<Provider>`, which provides `<Provider trait>` for `<Context>` by requiring `<Requirement>` on `<Type>` again ``,
  naming the provider a wiring entry chose, directly or through a redirect. A loop closing inside a
  higher-order provider, such as a dispatcher's inner `UseContext`, or in the wiring of a context
  that is required over every lifetime, gets
  `` wire the component to a provider that does not require the consumer trait it provides ``.
- **Class:** [wiring cycle](../cgp/errors/wiring/wiring-cycle.md).

### `CGP-E021`: wiring that grows without end

- **Message:**
  `` [CGP-E021] the wiring for the consumer trait `<Consumer>` on context `<Context>` never resolves, because the lookup grows at every step (`<Larger>`, …) ``,
  naming the first larger requirement (`` `CanShow<Vec<u32>>` ``) or, when the lookup grows in the
  type the trait is required of, the first larger type (`` `Vec<u32>` ``). The lookup that grows can
  be that of another component, which the checked one leads to.
- **Means:** each step requires a consumer trait again for a larger type, so nothing repeats, and
  the compiler stops at its recursion limit. A provider of `CanShow<T>` that requires
  `CanShow<Vec<T>>` is the plain case.
- **From:** the same `E0275` as `CGP-E020`, when the walk meets requirements that hold the earlier
  ones and only grow, without a repeat. The same note and advice are dropped, since no limit ends a
  lookup that grows. A lookup that uses up a long list ends, so its error keeps the advice. Where
  the walk finds other causes beside the lookup, the error is about those, and a note without a code
  says ``the lookup also grows at every step (`<Larger>`, …)``.
- **Fix (in the `help`):**
  `` wire a provider in place of `<Provider>`, which provides `<Provider trait>` for `<Context>` by requiring `<Requirement>` on `<Type>`, a larger type at every step ``,
  or `` wire the component to a provider whose requirements do not grow with each step `` when the
  walk finds no provider above that requirement that a wiring entry chose.
- **Class:** [wiring cycle](../cgp/errors/wiring/wiring-cycle.md).

### `CGP-E022`: orphan-rule namespace registration

- **Message:**
  `` [CGP-E022] cannot register the foreign <key> into the foreign namespace `<Namespace>` ``, where
  `<key>` is `` component `<Marker>` ``, `` type `<Type>` ``, or `` path `@…` ``, naming each type without
  its module path.
- **Means:** the crate registers wiring into a namespace it does not own, keyed on something it does not
  own either. A registration lowers to `impl Namespace<_> for Key`, and the orphan rule rejects a
  foreign-trait impl with no local type covering it.
- **From:** an `E0210` on a `#[default_impl(… in Namespace)]` or `#[prefix(… in Namespace)]`
  registration (naming `__Components__`), or on a `cgp_namespace!` block re-opening a foreign
  namespace (naming `__Table__`), or an `E0117` on such an impl that the program wrote by hand.
- **Fix (in the `help`):** own one end. For a registration,
  `` own one end of the wiring: key it on a component defined in this crate, or register it from the crate that defines `<Namespace>` ``.
  For a re-open,
  `` to extend a foreign namespace, define a new local namespace that inherits it: `cgp_namespace! { new MyNamespace: <Namespace> { … } }` ``.
- **Class:** [orphan-rule violation](../cgp/errors/wiring/orphan-rule.md).

### `CGP-E023`: an impl beside a `#[cgp_auto_dispatch]` blanket impl

- **Message:**
  `` [CGP-E023] `#[cgp_auto_dispatch]` implements `<Trait>` for every extensible type, so the impl for `<Type>` overlaps it ``,
  with rustc's two carets kept.
- **Means:** the program implements a `#[cgp_auto_dispatch]` trait by hand for a type that the
  macro's blanket impl covers or may come to cover: `Nil`, the payload of a fieldless variant; a
  foreign payload such as `String`, whose crate may make it extensible; a built-in type such as
  `f64` or a tuple, which any other crate may make extensible; or the extensible enum itself. The
  impl can name the type through an associated type.
- **From:** an `E0119` between the macro's blanket impl and an impl of the program. For another
  crate's trait, the program's impl is for a type of its own, and the trait has a method. Of several
  impls that a macro of the program writes at one place, it is the one for the type that rustc's
  message names. An impl for a type parameter, and a conflict between two impls that the program
  wrote, keep rustc's error.
- **Note:** for `Nil` or a foreign type,
  `` `<Type>` belongs to another crate, which may make it an extensible type in a later version ``;
  for a built-in type, `` `<Type>` is a built-in type, which another crate may make an extensible type ``;
  for a type behind an associated type that the program does not define,
  `` another crate may make `<Type>` an extensible type ``;
  for the enum,
  `` `<Type>` is an extensible type, so the macro already implements `<Trait>` for it by calling each variant's payload ``.
- **Fix (in the `help`):** for `Nil`,
  `` give each fieldless variant a local payload struct, and implement `<Trait>` for that struct, or dispatch the enum with `#[derive_dispatch]` ``;
  for any other type that the program does not define,
  `` hold `<Type>` in a local payload struct, and implement `<Trait>` for that struct, or dispatch the enum with `#[derive_dispatch]` ``;
  for the enum,
  `` remove the impl for `<Type>`, or use `#[derive_dispatch]` on a component for an enum whose behavior differs from its payloads' ``.
- **Class:** [conflicting wiring](../cgp/errors/wiring/conflicting-wiring.md).

### `CGP-E030`: trait used but not declared

- **Message:** `` [CGP-E030] the trait `<Trait><Args>` is used but not declared as a dependency ``,
  with the arguments when the tool can read each one, as in the `help`. Otherwise it names the trait
  alone.
- **Means:** a `#[cgp_fn]`, `#[cgp_impl]`, or `#[cgp_module]` body calls a consumer or blanket trait
  on the context, through `self` or `Self`, without declaring it. The call can be on a clone of the
  context, or on a pointer to it, such as an `Arc<Self>`. A function that the body passes on
  as a value (`.map_err(Self::raise_error)`) counts as a call. The body lowers to an impl over a
  generated `__Context__`, so a trait it uses must be a `where` bound there.
- **From:** an `E0599`, either "the method `…` exists for reference `&__Context__`, but its trait bounds
  were not satisfied" or "no associated function or constant named `…` found for type parameter
  `__Context__`".
- **Left as rustc wrote it:** a call in an impl that none of these macros lowered, or on another
  type (`value: &Value`, or a `String`), since the fix is a bound `#[uses]` cannot give; a call by
  the trait's own path (`CanGreet::greet(self)`), whose error is an `E0277`; a constant of an
  undeclared trait (`Self::LIMIT`); and any `[T]: Sized` cascade an unresolved return type trails,
  which can land off the failing expression, so suppressing it could hide an unrelated error.
- **Fix (in the `help`):** `` declare it as a dependency with `#[uses(<Trait><Args>)]` ``, with the
  arguments the call uses (`#[uses(CanFormatPair<(u32, u64)>)]`). An argument the tool cannot read
  stays as the trait's parameter, and the `help` adds
  `` , with the type the call uses in place of `<Param>` ``. The trait has the name that the module
  imports it by, also in the message. When several traits declare the function, one in scope is
  named before the others. A last argument that equals its parameter's default is left out. A trait
  with a lifetime or const parameter gets no `help`, and neither does one whose name is not in scope
  at the definition.
- **Dropped:** a call whose trait the impl declares under its provider trait, one argument short, as
  [`CGP-E037`](#cgp-e037-provider-trait-in-uses) reports on the bound.
- **Class:** [undeclared dependency](../cgp/errors/lowering/undeclared-dependency.md).

### `CGP-E031`: inner provider used but not imported

- **Message:** `` [CGP-E031] the inner provider `<Inner>` is used but not imported ``.
- **Means:** a higher-order provider's body calls an inner provider as an associated function
  (`<Inner>::method(self)`), or passes its function on (`.map(<Inner>::method)`), and never imported
  it, so the parameter has no provider-trait bound. It is the inner-provider counterpart of
  [`CGP-E030`](#cgp-e030-trait-used-but-not-declared).
- **From:** an `E0599` "no associated function … found for type parameter `<Inner>`". rustc's suggestion
  leaks `__Context__` and offers the consumer trait, the wrong fix. `Self::method(…)` never qualifies,
  since its fix is a `#[uses]`, and neither does a call in a hand-written impl, whose fix is a bound.
- **Left as rustc wrote it:** a call through a parameter that is no part of the provider's own type,
  such as one that the component alone takes, or one of a function inside the impl. Its fix is a
  bound, which rustc suggests.
- **Limit:** a value's parameter that the provider's own type names (`ShowAs<Value>`), or that a
  `#[cgp_fn]` takes, gets this code too, though its fix is a bound.
- **Fix (in the `help`):** `` import it with `#[use_provider(<Inner>: <ProviderTrait><Args>)]` ``. A
  generic component's parameters follow the context, as in `#[use_provider(Inner: AreaCalculator<Shape>)]`.
  A parameter the call does not fix stays named, and the `help` adds
  `` , with the type the call uses in place of `<Param>` ``. A provider trait with a lifetime or const
  parameter gets no `help`, and neither does a generic component's in a `#[cgp_fn]`.
- **Limit:** every unbounded type parameter counts as an inner provider, so `Value::describe(value)`
  on a component's own parameter gets this code when one provider trait declares the function. The
  fix is then a bound on `Value`. The `help` names the provider trait by its declaration, also where
  another crate makes it public under a new name alone.
- **Class:** [undeclared dependency](../cgp/errors/lowering/undeclared-dependency.md); see also
  [higher-order providers](../cgp/concepts/higher-order-providers.md).

### `CGP-E032`: consumer trait used in a provider impl

- **Message:**
  `` [CGP-E032] `<Consumer>` is a consumer trait, but a `#[cgp_impl]` provider must implement its provider trait `<Provider>` ``.
- **Means:** a `#[cgp_impl]` header names the consumer trait where the provider trait belongs. The macro
  generates an inside-out impl and a `<Consumer>Component` marker that does not exist, so one mistake
  yields a burst of errors (`E0425`, `E0107`, `E0186`, `E0207`) and a downstream check failure.
- **From:** the `E0107` on the header, since the macro inserts the context as a leading generic. The
  sibling errors and the downstream re-report are dropped. One on another instance of a generic
  provider than the impl is for stays, and so does one for other arguments of the component than the
  header writes. A requirement of the impl that fails on its own, such as a
  field the context lacks, is a separate mistake and stays beside this error, as `[CGP-E001]` or
  `[CGP-E004]`.
- **Left as rustc wrote it:** a header that names its context, as
  `impl<Context> CanGreet for Context` does, one that a `macro_rules!` macro writes, and one for a
  provider that is an alias or is not declared.
- **Fix (in the `help`):**
  `` change the impl header to target the provider trait: `impl <Provider>` (not `impl <Consumer>`) ``.
  For a component with parameters, each trait carries the arguments the header wrote, without the
  inserted context, as in `impl AreaCalculator<Rectangle>`.
- **Class:** [wrong component half](../cgp/errors/lowering/wrong-component-half.md); see also
  [consumer and provider traits](../cgp/concepts/consumer-and-provider-traits.md).

### `CGP-E033`: `#[cgp_impl]` on a non-CGP trait

- **Message:**
  `` [CGP-E033] `#[cgp_impl]` can only implement a CGP component's provider trait, but `<Trait>` is not a CGP component ``.
- **Means:** the trait is neither a consumer nor a provider trait, so there is no provider trait to
  implement. Unlike [`CGP-E032`](#cgp-e032-consumer-trait-used-in-a-provider-impl), naming another trait
  does not help.
- **From:** the same `E0107` as `CGP-E032`.
- **Fix (in the `help`):**
  `` make `<Trait>` a component, as in `#[cgp_component(<Trait>Provider)]`, and implement its provider trait here (`impl <Trait>Provider`), or drop `#[cgp_impl]` and write a plain `impl` if it is an ordinary trait ``.
  Making it a component alone leaves the consumer trait in the header, which is `CGP-E032`.
- **Class:** [wrong component half](../cgp/errors/lowering/wrong-component-half.md); see also
  [`#[cgp_impl]`](../cgp/reference/macros/cgp_impl.md).

### `CGP-E034`: consumer trait in an inner-provider bound

- **Message:**
  `` [CGP-E034] `<Consumer>` is a consumer trait and cannot bound an inner provider; a higher-order provider imports its provider trait `<Provider>` ``.
- **Means:** an inner-provider bound names the consumer trait, usually through
  [`#[use_provider]`](../cgp/reference/attributes/use_provider.md). The attribute fills in the context
  argument, so `Inner: CanCalculateArea<Self>` gives the consumer trait one argument too many.
- **From:** the `E0107` on the bound. The `E0308` body cascade that mentions `__Context__` is dropped.
- **Left as rustc wrote it:** a consumer trait given the wrong number of arguments in `#[uses]`,
  whose bound is on the context rather than on an inner provider, so the `E0107` is an arity slip,
  and a bound on an impl whose header names its context.
- **Fix (in the `help`):**
  `` name the provider trait in the bound, idiomatically `#[use_provider(… : <Provider>)]` (not the consumer trait `<Consumer>`) ``.
  For a component with parameters, the provider trait carries the arguments the bound wrote, as in
  `AreaCalculator<Shape>`.
- **Class:** [wrong component half](../cgp/errors/lowering/wrong-component-half.md); see also
  [higher-order providers](../cgp/concepts/higher-order-providers.md).

### `CGP-E035`: abstract type used but not imported

- **Message:** `` [CGP-E035] the abstract type `<Type>` is used but not imported ``.
- **Means:** a CGP definition, such as a `#[cgp_fn]`, a `#[cgp_impl]`, a `#[cgp_component]`, a
  `#[cgp_module]`, or a `#[cgp_builder]`, names an abstract type of the context, as `Self::Error` or
  a bare `Error`, without [`#[use_type]`](../cgp/reference/attributes/use_type.md), which adds the
  bound and rewrites the bare name.
- **From:** an `E0220` "associated type `Error` not found", reported once per definition for each
  type, when exactly one abstract-type component declares the name. A bare `Error` is an `E0425`
  from name resolution, before anything says which trait declares it, so it takes this code only
  when a requirement of the component names that trait (see
  [`CGP-E036`](#cgp-e036-requirement-not-declared)), whose `E0277`s are then dropped.
- **Dropped:** the `E0425` of each bare `Error` in a definition whose `Self::Error` is reported,
  since the import fixes both.
- **Left as rustc wrote it:** a name two abstract-type traits declare, which makes the import
  ambiguous; a use in a type of a `#[cgp_module]`, where `Self` is no context yet; a use in a
  provider that names its own context (`impl<Context> … for Context`); and a bare `Error` alone that
  no requirement explains, or one in a struct of a `#[cgp_module]`, which keeps rustc's suggestion
  to import `std::error::Error`.
- **Fix (in the `help`):** `` import it with `#[use_type(<Trait>.<Type>)]` ``, and write the type bare.
  The trait has the name that the module imports it by, or else that of its declaration.
- **Class:** [undeclared dependency](../cgp/errors/lowering/undeclared-dependency.md).

### `CGP-E036`: requirement not declared

- **Message:**
  `` [CGP-E036] the provider trait `<ProviderTrait>` requires `<Trait>` of the context, but the provider `<Provider>` does not declare it ``
  (`them` for several, in the order of the provider trait: the bounds of the component's `where`
  clause, its supertraits, those of `#[extend(…)]`, and those of `#[use_type(…)]`).
- **Means:** a component requires a trait of every context, through
  [`#[extend(…)]`](../cgp/reference/attributes/extend.md), `#[use_type(…)]`, a supertrait, or a
  `where` clause, which lowers to a `where` clause on the provider trait. A `#[cgp_impl]` provider
  must satisfy it from its own declarations, even when its body never uses the trait.
- **From:** an `E0277` on `__Context__: <Trait>` in the provider, or on a bound that `<Trait>` needs
  there, checked with the solver in the impl's environment. It is reported once per provider,
  without rustc's note that the error originates in the macro. An abstract type the provider also
  uses unimported is [`CGP-E035`](#cgp-e035-abstract-type-used-but-not-imported) instead. A
  requirement naming the context writes it as `Self`, and one with a lifetime keeps the lifetime, as
  in `for<'a> CanBorrow<'a>` and `TagFor<&'a K>`. One that the component writes twice is listed
  once.
- **Left as rustc wrote it:** the requirement of a provider that names its own context
  (`impl<Context> … for Context`), one for a trait whose error has a message of its own, such as
  `Send` or `Iterator`, and an error of the provider on any other bound of the context, which the
  declaration does not satisfy.
- **Limit:** the report writes a requirement such as `Fn(&u8) -> u8` as `Fn<(&u8,)>`, whose
  declaration does not compile. Two required traits of one name are listed without their modules.
  A lifetime of the provider with the name of one in the requirement's `for<'a>` is not told apart
  from it.
- **No `help`:** for a requirement whose declaration would not compile as the report writes it: one
  for a trait of the `Fn` family, one over a lifetime that the provider leaves anonymous, as `'_`,
  one whose `for<'a>` repeats a lifetime name of the provider, and two that give one name to two
  items. The other requirements of the report then get none either.
- **Dropped:** each later `E0277` in the same impl that the declaration satisfies too, also one in a
  method's body, or on a supertrait of `<Trait>`. A requirement over every lifetime stands for the
  errors on any one of them, as `CanBorrow<'static>`. Two providers that one macro writes count as
  the same impl, in one call or in two, since they stand at one place in the macro. So are the
  errors on a type that only the declaration makes well-formed, as `<Self as HasErrorType>::Error`
  without the import, and the `E0276` on its method.
- **Fix (in the `help`s):** `` declare it as a dependency with `#[uses(<Trait>)]` `` for a trait, and
  `` import it with `#[use_type(<Trait>.<Type>)]` `` for an abstract-type component. Several read
  `` declare them as dependencies with `#[uses(<A>, <B>)]` `` and `` import them with `#[use_type(…)]` ``.
  Each trait has the name that the module imports it by, or else its public one.
- **Class:** [undeclared dependency](../cgp/errors/lowering/undeclared-dependency.md).

### `CGP-E037`: provider trait in `#[uses]`

- **Message:**
  `` [CGP-E037] `<Provider>` is a provider trait and cannot be a `#[uses]` dependency; a dependency names its consumer trait `<Consumer>` ``.
- **Means:** [`#[uses]`](../cgp/reference/attributes/uses.md) writes `Self: <Trait>`, so a provider trait,
  whose first parameter is the context, gets one argument too few. It is the mirror of
  [`CGP-E034`](#cgp-e034-consumer-trait-in-an-inner-provider-bound).
- **From:** an `E0107` "missing generics for trait `<Provider>`", whose rustc `help` adds the generated
  `<__Context__>`. A generic component's provider trait written with its own arguments
  (`AreaCalculator<Rectangle>`) gets an `E0107` one argument short instead, whose rustc `help` adds
  the component's parameter. The `E0599` on the body's call of the consumer trait, which that form
  adds, is dropped, since the one fix clears both.
- **Left as rustc wrote it:** a provider trait given any other number of type arguments, which is an
  arity mistake of its own, and a dependency of an impl whose header names its context.
- **Fix (in the `help`):**
  `` name the consumer trait instead: `#[uses(<Consumer>)]` (not the provider trait `<Provider>`) ``.
  For a component with parameters, the consumer trait carries the arguments the attribute wrote, as
  in `#[uses(CanCalculateArea<Rectangle>)]`.
  A generic component's provider trait written with no arguments gets the consumer trait bare, which
  still needs the argument the program means
  ([usability issue](issues/usability.md#errors-the-tool-cannot-settle)).
- **Class:** [wrong component half](../cgp/errors/lowering/wrong-component-half.md).

### `CGP-E038`: `#[cgp_impl]` provider not declared

- **Message:** `` [CGP-E038] the provider `<Provider>` is not declared ``.
- **Means:** `#[cgp_impl(GreetHello)]` without `new` implements the provider trait for a struct nothing
  declares. `new` makes the macro declare it.
- **From:** an `E0425` from name resolution on the `Self` of an impl declaring `__Context__`. The `E0425`
  of a wiring value naming the same provider, and the `E0275` a call then reports, are dropped.
- **Left as rustc wrote it:** a provider some module of the crate or a public module of a dependency
  declares, which is not in scope rather than undeclared, so rustc's import suggestion stands. An
  undeclared provider with arguments, or under a header that names its context, stays as well.
- **Fix (in the `help`):** `` declare it with `#[cgp_impl(new <Provider>)]` ``, or declare the struct.
- **Class:** [unresolved wiring name](../cgp/errors/wiring/unresolved-wiring-name.md).

### `CGP-E039`: provider impl without the macro

- **Message:**
  `` [CGP-E039] the impl of `<Trait>` for `<Provider>` is written without `#[cgp_provider]` ``.
- **Means:** a plain `impl` implements a provider trait. The trait has `IsProviderFor` as a supertrait,
  and only `#[cgp_provider]` or `#[cgp_impl]` writes the provider's impl of it.
- **From:** an `E0277` naming `IsProviderFor` on the `Self` of the impl. rustc's implementor list is
  dropped, and so is a later `E0277` on the same bound, such as the failing check of a context
  wiring it. One for another component, another context, or other arguments than the impl's stays,
  and so does one whose provider leaves out a default argument that the impl uses elsewhere too. A
  check of a provider that also needs something the context lacks is reported for that need.
- **Fix (in the `help`):**
  `` add `#[cgp_provider]` to the impl of `<Trait>`, or write the provider with `#[cgp_impl]` ``.
- **Class:** [provider impl without the macro](../cgp/errors/lowering/provider-impl-without-macro.md).

### `CGP-E040`: consumer trait as a wiring key

- **Message:**
  `` [CGP-E040] the wiring key `<Consumer>` is a consumer trait, but a key names a component ``.
- **Means:** a key names `CanGreet` where its marker `GreeterComponent` belongs, so a trait stands where
  `DelegateComponent` takes a type.
- **From:** an `E0782` "expected a type, found a trait" on the key. rustc's `dyn` suggestion is dropped.
- **Fix (in the `help`):** `` name its component instead: `<Component>` ``.
- **Class:** [unresolved wiring name](../cgp/errors/wiring/unresolved-wiring-name.md).

### `CGP-E041`: component not in scope

- **Message:** `` [CGP-E041] the component `<Component>` is not in scope ``, or
  `` [CGP-E041] the component `<Component>` is not in module `<module>` `` at a provider header that
  names its trait by a path, or
  `` [CGP-E041] the component `<Component>` is private in `<crate>` ``.
- **Means:** a component exists but is not in scope where it is named. A wiring key names it, such as
  `ErrorTypeProviderComponent`, which the prelude does not export, or a `#[cgp_impl]` or
  `#[cgp_provider]` header names it implicitly: the macro derives `GreeterComponent` from
  `impl Greeter`, so the module imports the key beside the trait. A header written as
  `impl crate::facade::Greeter` derives `crate::facade::GreeterComponent`, which fails when `facade`
  re-exports the trait without its key. A component is private when the crate that defines it
  exports its key by no path.
- **From:** an `E0425` from name resolution on a key, or on a whole segment of an `@`-path in a key or
  value, when exactly one marker of that name exists among the traits the crate can see; two of one name
  decline. At a header, an `E0425` on the trait's name, the span the macro gives the key, whose header
  resolves to a provider trait whose component has that name, or a private one of any name. A struct
  of the program can have the name that the header derives. For a private component, the errors of
  [`CGP-E070`](#cgp-e070-derived-component-names-no-component) then get this code. The component is
  read from the trait by `DefId`, so two components whose provider traits share a name stay
  distinct. A repeat at one span
  prints once, and rustc's suggestions are dropped. So is the `E0275` at each call of the
  component on the context whose key it is, unless another entry wires the component there.
- **Fix (a suggestion):** `import the component`, inserting `use <path>;` as a line where rustc
  puts its own import, before the module's first `use` line or at the start of a module without one.
  The path is a `crate::` path for a local component, and otherwise the shortest public path from a
  direct dependency's root that does not go through a `macro_prelude` module, since the compiler's
  own printing can name a re-exported crate by a name that does not compile. A second part keeps the
  name the error points at unchanged, so an editor offers the fix there, and the fix is
  machine-applicable, which an editor marks as its preferred fix, when one path imports the
  component into the module. Without a place for the line, such as a module a macro generated, the
  path is a `help`, `` import it with `use <path>;` ``. The module form's `note` says that the macro
  names the component through the module the header names, and its `help` names the trait through
  the module that defines its component, or re-exporting the component from the module. For a
  private component, the `help` is
  `` export `<Component>` from `<crate>` beside the trait `<Trait>` ``, which is a trait of the
  component that the crate exports.
- **Left as rustc wrote it:** a component that a crate exports and that no path of a direct
  dependency reaches. So is a private one that a wiring entry names, when its crate exports neither
  of its traits, or when a type of the program has that name too.
- **Class:** [unresolved wiring name](../cgp/errors/wiring/unresolved-wiring-name.md).

### `CGP-E042`: wiring key names no component

- **Message:** `` [CGP-E042] the wiring key `<Key>` names no component ``.
- **Means:** a key was guessed from a consumer trait's name with `Component` appended
  (`HasScalarTypeComponent`), while the marker follows the provider trait (`ScalarTypeProviderComponent`).
  Or the key misspells a component (`GreeterComponet`).
- **From:** an `E0425` from name resolution on a key, when no component has that name. The name
  without its suffix names exactly one consumer trait, or names none and the key is close to a
  component's name. A repeat at one key prints once, and the `E0275` that follows is dropped, as for
  `CGP-E041`.
- **Fix (in the `help`):** `` name the component of `<Consumer>` instead: `<Component>` ``. For a
  misspelled key, `a component with a similar name exists`, as an edit that an editor offers where
  the component is in scope and no macro writes the key, and otherwise with the name in the `help`.
- **Left as rustc wrote it:** a key close to a component's name when a type of the key's own name is
  declared elsewhere, since rustc's import is then the fix.
- **Class:** [unresolved wiring name](../cgp/errors/wiring/unresolved-wiring-name.md).

### `CGP-E043`: provider not declared

- **Message:** `` [CGP-E043] the provider `<Provider>` wired for `<Key>` is not declared ``.
- **Means:** a wiring value names a provider struct nothing declares, often a misspelling. The key
  reads as the program writes it, and an `@`-path of a group as the path of its own entry.
- **From:** an `E0425` from name resolution on a value. rustc's suggestion of a similarly named trait is
  dropped, and so is the `E0275` on the requirement the entry leaves unprovable, whatever parameters the
  component takes. An entry of `App<T>` explains the overflow on each `App<…>`, unless another entry
  can wire the component for one of them.
- **Left as rustc wrote it:** a provider declared elsewhere but not in scope, as for `CGP-E038`, and
  an undeclared provider with arguments, which rustc reports at its name alone.
- **Fix:** declare the provider or name one that exists. A `help` appears only for a near miss among the
  component's providers, `` a provider of `<Key>` with a similar name exists: `<Provider>` ``.
- **Class:** [unresolved wiring name](../cgp/errors/wiring/unresolved-wiring-name.md).

### `CGP-E044`: type in a wiring path not declared

- **Message:** `` [CGP-E044] the type `<Name>` in a wiring path is not declared ``.
- **Means:** an `@`-path in a key, or in the value of a `=>` redirect, names a type nothing declares. A
  segment that is not a lowercase identifier stays the type it spells, and only a lowercase one becomes a
  symbol.
- **From:** an `E0425` from name resolution on a type inside the path of a `DelegateComponent` impl's key
  or `Delegate`. A segment naming one component marker is `CGP-E041`. Only the header is replaced, so
  rustc's near miss for a type stays, while its "missing a type parameter" suggestion goes. A later report
  of one name prints once, and the `E0275` on a value's requirement is dropped.
- **Left as rustc wrote it:** a type declared elsewhere but not in scope, as for `CGP-E038`.
- **Fix (in the `help`):**
  `` declare or import the type `<Name>`, or write the segment in lowercase to make it a symbol ``, only
  when nothing else says how to fix the name, and only for a whole segment, since a type nested in a
  segment's arguments has no lowercase form.
- **Class:** [unresolved wiring name](../cgp/errors/wiring/unresolved-wiring-name.md).

### `CGP-E050`: extensible-data operation not implemented

- **Message:** `` [CGP-E050] <cause> `` (`` [CGP-E050] missing variant `Bar` on `Big` ``), by the rules of
  `CGP-E001`. The class sentence is `` the trait `<Trait>` is not implemented for `<Type>` ``, naming the
  data trait and its subject plainly.
- **Means:** a cast, builder, or extractor operation is called on a value whose field or variant is not in
  the state the operation needs, or on a type without the data derive it needs. The trait is implemented
  only for valid states, tracked by the presence markers of the partial types a derive generates. The tree's
  leaf names the cause: `CGP-E118` to `CGP-E126`, `CGP-E133`, a missing field as `CGP-E110`, or an
  ordinary bound as `CGP-E117`.
- **From:** a call to an operation of a trait `cgp-field` or `cgp-field-extra` defines (other than field
  access such as `HasField`), by method or type-relative path, on a value the
  [data-call anchor](implementation/typed-resolution/call-site.md#calls-to-extensible-data-operations)
  types. It fails as an `E0277`, an `E0271`, an `E0599`, or an `E0308` on a tag argument. The same causes
  reached through a check or a consumer keep `CGP-E001`, and a `#[cgp_auto_dispatch]` call keeps `CGP-E003`.
  A builder step's call takes `CGP-E051` instead.
- **Fix:** follow the cause. Drop a second setting or extraction, set an unset field, add a missing variant
  or align a payload type, add the derive a `help` names, or call the method a `help` names.
- **Class:** [extensible data](../cgp/errors/data/extensible-data.md).

### `CGP-E051`: builder step cannot run

- **Message:** `` [CGP-E051] <cause> ``
  (`` [CGP-E051] missing wiring for `AuditorComponent` on `App` ``), by the rules of `CGP-E001`. The
  class sentence is `` the builder step `<Step>` cannot run on <value> ``. It names a builder in
  words, as `` the builder of `App` with no field set ``, and an initializer's context type plainly.
- **Means:** a builder step, initializer, or composite from `#[builder]` or `#[cgp_builder]` is
  called on a value that it cannot run on. The step's source may read an unset field, set a field
  twice, or need wiring the context lacks. The tree's leaf names the cause.
- **From:** a call to a trait whose supertraits include one of `cgp-field`'s builder-step markers,
  `IsFieldBuilderStep<Tag>`, `IsRecordBuilderStep<Record>`, or `IsCompositeBuilderStep`, found by
  `DefId`. The call may be a method call or a call through the step's trait path. A program's own
  trait with a `BuildField` bound lacks a marker, so its call keeps `CGP-E003`.
- **Fix:** follow the cause. Call the step that sets a field before the step that reads it, drop one
  of two steps that set a field, or wire the component on the context.
- **Class:** [extensible data](../cgp/errors/data/extensible-data.md).

### `CGP-E070`: derived component names no component

- **Message:**
  `` [CGP-E070] the header derives the component `<Derived>` from the trait name `<Written>`, but the component of `<ProviderTrait>` is `<Component>` ``.
- **Means:** a `#[cgp_impl]` or `#[cgp_provider]` header derives its component from the trait name as
  written, and that name is not the component's. The trait is imported under another name
  (`use …::{Greeter as G}` and `impl G` derive `GComponent`), or the component's `name:` renames its
  key (`AreaComponent`) or gives it parameters (`AreaCalculatorComponent<Shape>`, or
  `ReaderComponent<'a>` with a lifetime). Another struct
  can also have the derived name where the header is, which the macro then takes for the key.
- **From:** an `E0425` on the trait's name in the header, which resolves to a provider trait whose
  component has another name, or an `E0107` "missing generics" there for a key with type parameters.
  rustc suggests nothing for the first, and an argument after the trait's name for the second, which
  does not reach the key. A key with a lifetime gives an `E0726` instead, during name resolution,
  and the `E0107` of the same header is then dropped. For another struct of the derived name, it
  comes from the `E0277` on the provider, whose `IsProviderFor` impl is for that struct. A struct
  that takes parameters gives the `E0107` too, and the second of the two errors is dropped. So is
  the check of a context that wires the provider, when nothing else keeps it from passing. A key of
  the same name as the struct is written by its path in the message and the fix. Where the program
  does not depend on the crate that exports the key, that is the path of its definition, and there
  is no fix. A key that its crate does not export is a
  [`CGP-E041`](#cgp-e041-component-not-in-scope) instead.
- **Fix (a suggestion):** `name the component in the attribute`, which binds the component
  explicitly in the header's own attribute: `: <Component>` after the provider of
  `#[cgp_impl(...)]`, as `#[cgp_impl(new UnitArea: AreaComponent)]`, or `(<Component>)` after a
  provider attribute, as `#[cgp_provider(GreeterComponent)]`. A key with parameters takes the
  header's arguments in their place, as
  `#[cgp_impl(new SquareArea: AreaCalculatorComponent<Square>)]`. A key the module does not import
  is imported by the same fix, `import the component and name it in the attribute`, with the `use`
  line of [`CGP-E041`](#cgp-e041-component-not-in-scope). A last part keeps the trait's name
  unchanged, so an editor offers the fix there. The fix is machine-applicable when the header writes
  an argument for each of the key's parameters and one path imports a key it imports, and maybe
  correct otherwise, as for `impl AreaCalculator` under a key `AreaCalculatorComponent<Shape>`,
  which keeps the parameter's name. A module without a place for the `use` line gets the fix with
  the key written by its path. An attribute that the tool cannot find in the source gets a `help`,
  `` name the component in the attribute: `<attribute>` ``. For a renamed import beside an import of
  the component, a `note` explains why rustc calls that import unused.
- **Class:** [unresolved wiring name](../cgp/errors/wiring/unresolved-wiring-name.md).

### `CGP-E071`: getter returns a non-`Copy` field by value

- **Message:**
  `` [CGP-E071] the getter `<name>` returns `<T>` by value, and `<T>` is not `Copy` ``, or for
  several getters that one macro call writes
  `` [CGP-E071] the getters `<a>` and `<b>` return fields by value whose types are not `Copy` ``.
  Where a bound on the trait would make a type `Copy`, both say "may not be `Copy`".
- **Means:** a `#[cgp_auto_getter]` or `#[cgp_getter]` method returns a field by value, and its
  type is not `Copy`, or is so only with a bound that the trait does not declare. The macro copies
  an owned return through `cgp-field`'s `copy_value`, which requires `Copy`.
- **From:** an `E0277` on `<T>: Copy` at the attribute, with a note on `copy_value`'s bound. The
  stage finds the `copy_value` calls that the outermost macro call at the caret wrote, by `DefId`.
  Each call's method gives a getter. The getters with a return type that is not `Copy` under the
  impl's bounds are named. A `copy_value` call that no macro wrote keeps rustc's error.
- **Fix:** `` return a reference, as `fn <name>(&self) -> <&T>` ``, one for each getter, with its
  own receiver, and with `&str` for a `String` and `Option<&str>` for an `Option<String>`. For a
  type that may be `Copy`, the help goes on with
  `` , or declare the bound `<Item>: Copy` on the trait ``, or for the trait's own type with
  `` , or add the bound `Copy` to the trait's `type <Title>` ``.
- **Class:** none yet; the fixtures sit under `uncataloged/implicit-arguments/`.

### `CGP-E072`: composite step called out of order

- **Message:**

  ```text
  [CGP-E072] the builder step `<step>` runs on `<Input>`, the output of `<producer>` in the chain that `#[use_builder]` declares
  ```

  For a step that has run, it is
  `` [CGP-E072] the builder step `<step>` is called again, after the chain that `#[use_builder]` declares has run it ``.

- **Means:** a `#[cgp_builder]` body calls a builder step out of the order of its `#[use_builder]`
  chain. In the first form, the step runs on the output of a step that the body has not called yet,
  because it calls the step on `self` first or skips the step before it. In the second, the body
  has run the step already.
- **From:** an `E0599` "no method named `<step>` found for type parameter" in an impl that
  `#[cgp_builder]` lowered. The impl's clauses lead from the type parameter to the called step
  through another step, or the body has reached the parameter only by running the step. rustc names
  only the type parameter, and its help suggests a bound on it.
- **Fix:** `` call `<producer>` first, as the chain declares ``, or `` remove this call of `<step>` ``
  for a step that has run.
- **Class:** [undeclared dependency](../cgp/errors/lowering/undeclared-dependency.md).

### `CGP-E073`: module type not open

- **Message:** `` [CGP-E073] the module type `<Type>` of `<Trait>` is not open here ``, or for
  several types in one mismatch,
  `` [CGP-E073] the module types `<A>` and `<B>` of `<Trait>` are not open here ``.
- **Means:** a definition of CGP's uses a type of a `#[cgp_module]` that its `#[use_type]` does not
  open. The type is an associated type of the module's trait there, and a value of it, such as the
  field of an open struct, has the hidden type behind it.
- **From:** an `E0308` whose two types are equal apart from such an associated type and its hidden
  item, both on one type parameter of the definition. Any other mismatch keeps rustc's error.
- **Fix (in the `help`):**
  `` open it in the definition's `#[use_type]`, as `#[use_type(<Trait>.{open <Type>})]` ``.
  Arguments that the program cannot write, such as an erased lifetime, read `…`. A second type of
  one name is renamed, as `open Tagged<u32> as Tagged2`. For a type parameter other than the
  definition's context, the import ends with `in <Param>`.
- **Class:** [module type parameter mismatch](../cgp/errors/lowering/module-type-parameters.md).

### `CGP-E074`: module type without its context

- **Message:** `` [CGP-E074] the context of the module type `<Type>` cannot be inferred ``.
- **Means:** a body names a type of a `#[cgp_module]` without its context, as `Slot::Outside`.
  Several contexts can share the type, so the compiler cannot tell which one is meant.
- **From:** an `E0284` on the parameter `Context` of the alias that the macro writes for the type.
  An alias that the program writes itself keeps rustc's error.
- **Note:** in a definition of CGP's, for a name inside the call of another macro in the body,
  `` CGP's macros write the context of a module type into a body, but not inside the call of another macro, such as this `<macro>!` ``.
- **Fix (in the `help`):** `` write the context after the type's name, as `<Type>::<App>` ``, with a
  `_` for each other parameter of the type, and the name as the body writes it. The context is the
  one that the signature around the name gives, or `Self` in a definition. Where it is not known,
  the `help` has `…` in its place.
- **Class:** [module type parameter mismatch](../cgp/errors/lowering/module-type-parameters.md).

### `CGP-E080`: `?` on a foreign error

- **Message:** `` [CGP-E080] `?` cannot convert a `<Source>` into the context's abstract `Error` ``.
- **Means:** a body that `#[cgp_fn]`, `#[cgp_impl]`, or `#[cgp_module]` lowered applies `?` to a
  `Result` whose error is a foreign type, such as `ParseIntError`. The function returns the
  context's abstract `Error`, which has no `From` impl for that type.
- **From:** an `E0277` "`?` couldn't convert the error to `<__Context__ as HasErrorType>::Error`",
  whose caret is the `?`. The function's return type is `cgp-error`'s `HasErrorType::Error` on the
  impl's context, for an `async` function through its future, and the expression typer reads the
  `?`'s operand as a `Result` of `<Source>`. rustc's help to bound the generated `__Context__` by
  `From` is dropped. A raw provider, a function with a concrete error or another context's, a nested
  function, and a `?` inside a closure or an `async` block keep rustc's error.
- **Fix:** `` raise it with `.raise_error()?`, a magic method of `#[handle_error]` ``. When the impl
  itself states no raise bound for the source, the help writes `.raise_error::<Source>()?`, since an
  untyped call fails next where nothing else declares the source. The help names the attribute, so
  it holds whether or not the body carries it. For an error that borrows, the call has no type, and
  the help goes on with `` , and declare the type for every lifetime, as `#[uses(for<'a>
  CanRaiseErrorWithContext<Misread<'a>>)]` ``, or with `CanRaiseError` for a function without a
  receiver.
- **Class:** none yet; the fixtures sit under `uncataloged/handle-error-bodies/`.

### `CGP-E081`: untyped raise without a declared source

- **Message:**
  `` [CGP-E081] `.raise_error()` raises a source error type that `<function>` does not declare ``,
  or the same for `.raise_and_wrap_error()`.
- **Means:** a `#[handle_error]` body calls the magic `.raise_error()` or `.raise_and_wrap_error()`
  without a type, and nothing declares the source type: neither the attribute's list nor another
  dependency.
- **From:** an `E0277` "the trait bound `__Context__: CanRaiseErrorWithContext<_>` is not
  satisfied", or `CanRaiseError<_>` without a receiver, whose caret is the name of `.raise_error()`
  or the `.` of `.raise_and_wrap_error()`. In a provider for a concrete context, the bound names
  that context. The call at the caret names `cgp-error`'s raise trait with its source written as
  `_`, the call the attribute writes for an untyped magic method. A raw provider's call of the same
  shape keeps rustc's error.
- **Fix:** list the source in the attribute, as `#[handle_error(<Source>)]`, or name it at the call,
  as `.raise_error::<Source>()` or `.raise_and_wrap_error::<Source>(…)`, with the receiver's error
  type when the expression typer reads it and `E` otherwise. For an error that borrows, declare the
  bound over every lifetime, as for `CGP-E080`.
- **Class:** [undeclared dependency](../cgp/errors/lowering/undeclared-dependency.md).

### `CGP-E082`: `.wrap_error()` on a foreign error

- **Message:**
  `` [CGP-E082] `.wrap_error()` wraps the context's abstract `Error`, but this `Result` holds a `<Source>` ``.
- **Means:** a `#[handle_error]` body calls the magic `.wrap_error()` on a `Result` whose error is a
  foreign type. `.wrap_error()` wraps an error that is already the context's abstract one.
- **From:** an `E0308` "expected associated type, found `<Source>`" at the call that the magic
  method lowers to. In a provider for a concrete context, rustc expects that context's error type
  instead. The call names `cgp-error`'s `CanWrapErrorWithContext` or `CanWrapError`. A
  `Result` already holding the abstract `Error` keeps rustc's error, since its `E0308` is another
  mismatch.
- **Fix:** raise and wrap the error in one call: replace `.wrap_error(…)` with
  `.raise_and_wrap_error::<Source>(…)`, or with `.raise_and_wrap_error(…)` where a bound declares
  the source. For an error that borrows, the help adds the bound over every lifetime, as for
  `CGP-E080`.
- **Class:** none yet; the fixtures sit under `uncataloged/handle-error-bodies/`.

### `CGP-E083`: log field that is not a `LogValue`

- **Message:** `` [CGP-E083] the log field `<field>` has the type `<T>`, which is not a `LogValue` ``,
  or for an abstract or generic type
  `` [CGP-E083] the log field `<field>` has the abstract type `<T>`, which `<function>` does not bound by `LogValue` ``,
  with `generic type` for a type parameter. Several fields of one type are named together, as
  `` the log fields `<field>` and `<field>` have the type `<T>` ``.
- **Means:** a `#[handle_log]` macro's field, such as `user = user` in `log_info!`, has a type that
  does not implement `cgp-log-extra`'s `LogValue`.
- **From:** an `E0277` "the trait bound `<T>: LogValue` is not satisfied" at the macro's call, one
  for each type that fails. The tool finds the expansion's cast of each field's value to
  `&dyn LogValue` by the trait's `DefId`, with the field's name in the keys of the same call. It
  reports the fields whose type is `<T>`. An error on a field whose type the tool cannot read keeps
  rustc's output.
- **Fix:** for a concrete type, the help logs the field with `#[handle_log]`'s macros through
  `Debug`, as `?<field>`, or through `Display`, as `%<field>`. It names each form only when the type
  implements that trait, and a type that implements neither gets no help. For an abstract type, the
  help bounds the type in `#[uses(…)]` by `LogValue`, with its `use`, or by `core::fmt::Debug` with
  `?<field>`. For a type parameter, it gives the same two bounds on the parameter. A form that would
  not compile gets no help: `?<field>` where the value is not a variable named `<field>`, a bound on
  an `impl Trait`, and one on the associated type of a parameter.
- **Class:** none yet; the fixtures sit under `uncataloged/log-fields/`.

## Dependency-tree entry codes (`CGP-E1xx`)

Each entry of a `root cause:` note's tree carries one code per rendering template, the root cause
included, and the `root cause:` line repeats the code of the cause it names:

```text
= note: root cause: [CGP-E110] missing field `name` on `App`
        this is required through the dependency chain:
          [CGP-E101] consumer trait impl `CanGreet` for context `App`
          └─ [CGP-E102] provider trait impl `Greeter` with context `App` for provider `GreetHello`
            └─ [CGP-E104] trait impl `HasName` for `App`
              └─ [CGP-E110] missing field `name` on `App`
```

These codes are the steps of the chain:

- **`CGP-E101`: consumer trait impl.** `` consumer trait impl `<Trait>` for context `<Ctx>` ``. A type
  without wiring of its own is not a context, so it is named plainly:
  `` consumer trait impl `HasScalarType` for `NoScalar` ``. A partial value of extensible data is
  named in words, as
  `` consumer trait impl `CanAudit` for the builder of `App` with no field set ``.
- **`CGP-E102`: provider trait impl.**
  `` provider trait impl `<Trait>` with context `<Ctx>` for provider `<Provider>` ``. Directly above a
  `CGP-E115` leaf for the same provider, which has no such impl, it reads
  `` provider trait `<Trait>` required of provider `<Provider>` with context `<Ctx>` ``. A context
  that is a partial value is named in words, after the provider:
  `` provider trait impl `<Trait>` for provider `<Provider>` on <value> ``, where the value reads
  as the builder of `Page` with no field set.
- **`CGP-E103`: redirect lookup.** `` redirect lookup to `@…` in `<Table>` ``, naming the table the path
  is looked up in: the context, or an aggregate provider that `open`s a component in its own table. Two
  lookups along one route for different dispatch keys read alike but keep separate branches and leaves.
- **`CGP-E104`: trait impl (general).** `` trait impl `<Trait>` for `<Type>` ``, for any other trait,
  named with all its arguments (`` trait impl `EncodeVariants<App>` for `Sum![u64, f64]` ``). A partial
  value of extensible data is named in words, since its type is generated:
  `` trait impl `BuildField<Symbol!("host")>` for the builder of `Config` with `host` and `port` set ``.
- **`CGP-E105`: dispatch step.**
  `` the dispatch of `<method>` to the variant `<Variant>` ``, for the step of a
  `#[derive_dispatch]` or `#[cgp_auto_dispatch]` walk that tries the variant whose requirement fails
  (`` the dispatch of `area` to the variant `Square` ``).

These codes are the root causes:

- **`CGP-E110`: missing field.** `` missing field `<f>` on `<T>` ``. **Helps:** a near miss first,
  `` a similar field exists on `<T>`: `<g>` ``; a tuple position written as a string tag,
  `` a field of the tuple struct `<T>` is keyed by `Index<0>`, not by `Symbol!("0")` ``; and, when the
  struct derives `HasField` for its other fields, `` add the field `<f>: <type>` to `<T>` ``. A type
  that borrows, whose lifetime the struct would have to name, takes that last help away. The same
  leaf states a field a builder operation names that its struct lacks (a `build_from` source's field),
  which gets the near miss alone, since adding it can leave another field the merge never sets.
- **`CGP-E111`: unimplemented accessor.** `` `HasField` not derived for field `<f>` of `<T>` ``, or
  `` … fields `<f>` and `<g>` of `<T>` ``, since the derive emits an impl per field and they are one
  mistake. **Help:** `` add `#[derive(HasField)]` to `<T>` ``.
- **`CGP-E112`: field type mismatch.** The leaf face of `CGP-E004`, with the same wording, so the two
  cannot state one requirement two ways.
- **`CGP-E113`: missing delegate entry.** `` missing wiring for `<key>` on `<Ctx>` ``: the context wires
  no provider for a component, or terminates no namespace path. The key has the module where another
  item has its name, as `metric::MeasurerComponent`, and its arguments. **Helps:** a near miss
  first, `` a similar key exists in the wiring of `<Ctx>`: `<key>` ``, then
  `` wire `<key>` to a provider in the wiring of `<Ctx>` ``. A near miss that lacks the segment of
  one of its component's parameters names that parameter and the generic key in place of the
  near-miss `help`:
  `` the key `<key>` lacks a segment for the parameter `<P>` of `<Component>`; write it as `<generic key>` ``.
  It is left out when the context keys the input under a concrete value at that position, which the
  generic key would overlap. A path holding a reference or an erased lifetime gets no entry `help`,
  since the reader could not paste it. A path that ends in `Nil` below a dispatch step to a
  fieldless variant gets a `help` before the wiring one:
  ``the variant `Empty` has no fields, so it dispatches its payload as `Nil`, which `use cgp::core::field::types::Nil;` imports``.
  A component whose entries the context wires where no lookup reaches them gets a `help` that adds
  the missing statement, before the wiring one, as the rustc-free `routing_hint` decides:
  - **Paths without the namespace:** entries under the path the component registers in
    `DefaultNamespace`, on a context that joins no namespace, get
    `` add `namespace DefaultNamespace;` to the wiring of `<Ctx>` ``.
  - **A namespace without the inheritance:** the same entries on a context whose namespace does not
    route the component get
    `` make `<N>` inherit `DefaultNamespace`, as `cgp_namespace! { new <N>: DefaultNamespace { … } }` ``.
  - **Per-type entries without `open`:** entries under the component's own key, as
    `@ErrorRaiserComponent.String`, on a context that joins no namespace, get
    `` add `open <Component>;` to the wiring of `<Ctx>`, before its entries ``.

  A context whose wiring holds another blanket entry, such as a bare-key `for` loop over
  `DefaultImpls1<Component>`, gets none of these, since a namespace join would overlap it. No
  `help` names a provider. These providers serve the components that `cgp`'s own calls need:
  `RaiseErrorWithoutContext` and `WrapErrorWithoutContext` serve
  `ErrorRaiserWithContextComponent` and `ErrorWrapperWithContextComponent` through the context's
  own raisers and wrappers, and an error backend's aggregate provider wires both.
  `LogWithoutContext` serves `LoggerWithContextComponent` through the context's own logger.
  `EnableLog` and `IgnoreLog` serve `LogFilterComponent`, which keeps or removes a level's calls.
- **`CGP-E114`: missing dispatch entry.** `` missing entry for `<key>` in provider `<T>` ``: the sibling of
  `CGP-E113` for a table that is not the context: an
  [aggregate provider](../cgp/concepts/aggregate-providers.md), including a table a `Key -> Table` entry
  forwards to, or a [`UseDelegate` or `UseInputDelegate`](../cgp/reference/providers/use_delegate.md)
  table lacking a branch, as a pipeline stage whose output no later dispatcher handles. A type that
  a bound looks a key up in counts as such a table too, also when it is empty or the provider's own.
  The key may be an `@`-path. **Help:** `` add an entry for `<key>` to `<T>` ``, unless the reader
  could not paste the key. The other way out is to feed the stage a type the table covers.
- **`CGP-E115`: not a provider.** `` `<X>` is not a provider of `<T>` ``: a type in a provider slot that
  does not implement the provider trait, such as a request type where a handler belongs. The owner is not a
  table missing an entry, so the fix is an actual provider. **Helps,** each when the program
  supports it:
  - **Adapter:** ``wire `WithProvider<ReadDisplayName>` in place of `ReadDisplayName` ``, with the `use`
    it needs when the prelude does not export it. Any impl of the provider trait whose `Self` is a type over
    one bounded parameter counts, when the solver confirms it, and no adapter is named by its name.
  - **`UseField` on a multi-method getter,** when the solver confirms `UseFields` serves it:
    ``wire `UseFields` in place of `UseField<…>`, which reads each method's field by the method's name``.
  - **`UseDelegate` on a component without `#[derive_delegate]`,** when its provider trait has a
    `RedirectLookup` impl:
    ``dispatch with `open AreaCalculatorComponent;` and one `@AreaCalculatorComponent.Shape: <provider>` entry per type, in place of `UseDelegate<AreaTable>` ``.
  - **A provider of other components,** confirmed for the same context:
    ``` `SayBye` provides `Farewell`: wire it under `FarewellComponent`, or wire a provider of `Greeter` here ```.
  - **`UseDispatch` or `UseDyn` on a component without its attribute,** named on the component's
    consumer trait:
    ``add `#[derive_dispatch]` to `CanEncode`, and mark the value each method dispatches on with `#[dispatch]` ``,
    or ``add `#[derive_dyn]` to `CanGreet` ``.
- **`CGP-E116`: associated type mismatch.** The leaf face of `CGP-E005`, with the same wording.
  Below a dispatch step, the leaf names what gives the variant's type: the provider the context
  wires for the payload, in place of `UseDispatch`'s inner `UseContext`, or the payload's own impl
  under `#[cgp_auto_dispatch]` and under receiver dispatch. For a payload that is an enum which
  that macro serves, it is the payload that the first variants lead to. **Help:**
  ``dispatch takes `Summary` from the first variant, so make `SummarizePen` give `String` ``, or
  ``… so make `Square`'s impl of `HasUnit` give `&str` ``.
- **`CGP-E117`: ordinary trait bound.** `` the trait bound `<S: Trait>` is not satisfied ``: the compiler's
  wording, with an empty CGP list written `Product![]` where the compiler prints `Nil`. When rustc's headline
  already states the bound, the tool keeps it, and the note carries the tree alone. A bare owned
  `#[implicit]` read of a field that is not `Copy` reads as `CGP-E131` instead, a
  `#[cgp_auto_dispatch]` payload without its trait as `CGP-E130`, and a source error without an
  error kind below an error raiser as `CGP-E132`. **Help,** for the bound of a
  `UseDyn` component on its field's value, when the bound's trait is the one `#[derive_dyn]`
  generates and the tag spells the field's name:
  ``the field `greeter` must hold `dyn DynGreeter<App>`, the trait `#[derive_dyn]` generates for `CanGreet` ``.
  On a builder's partial context, whatever the tag, it reads
  ``dyn providers are not supported on a partial context, such as the builder of `Service` with `greeter` set``.
- **`CGP-E118`: field already set.** `` field `<f>` of `<T>` is already set ``: a builder operation needs the
  field unset, as a second `build_field`, a second merge source, or a second builder step does.
  **Help:** `` remove one of the steps that set `<f>`: `<a>` or `<b>` ``, when at least two builder
  steps set it.
- **`CGP-E119`: fields not set.** `` field `<f>` of `<T>` is not set ``, or
  `` fields `<f>` and `<g>` of `<T>` are not set ``: an operation needs them set, such as a
  finalize, a `take_field`, or a builder step's source that reads them. **Help:**
  `` set `<f>` first, with `<step>` ``, or `` set `<f>` before `finalize_build`, with `<step>` ``,
  for each field that a builder step sets. The help leaves out the step whose own call fails.
- **`CGP-E120`: missing variant.** `` missing variant `<V>` on `<T>` ``: a cast between enums whose variants
  do not match, or a construction by a tag the enum lacks. **Help:** `` a similar variant exists on `<T>`: `<W>` ``.
- **`CGP-E121`: variants not extracted.** `` variant `<V>` of `<T>` is not extracted ``, or
  `` variants … of `<T>` are not extracted ``: an extractor is finalized while it may still yield them, as a
  matcher that leaves one out does.
- **`CGP-E122`: variant type mismatch.** `` variant `<V>` on `<T>` has type `<actual>`, but `<expected>` is required ``:
  a cast between enums whose same-named variants carry different payloads. An `E0271` block states it as its
  headline, under its anchor's class code.
- **`CGP-E123`: data trait not implemented.** `` `<T>` does not implement `<Trait>` ``: a trait only a data
  derive implements, on a type that is not a partial value, several merging into one sentence. **Help:**
  `` add `#[derive(HasFields, ExtractField)]` to `<T>` ``, when the type is a struct or enum the crate defines,
  of a kind each derive accepts.
- **`CGP-E124`: variant already extracted.** `` variant `<V>` of `<T>` is already extracted ``: rustc reports
  it as an `E0308` on the tag argument, since only the other variants' impls remain.
- **`CGP-E125`: field not optional.** `` field `<f>` of `<T>` is not optional ``: an optional builder's
  operation on a field a core builder holds set or unset. **Help:**
  `` call `to_optional` on the builder first to hold each field as optional, with `use cgp::extra::field::impls::ToOptional;` in scope ``,
  when the builder takes it.
- **`CGP-E126`: builder or extractor in the wrong place.** `` an extractor of `<T>` does not implement `<Trait>` ``
  (`` a builder of `<T>` … ``): a partial value given to an operation that needs a trait only the struct or
  enum implements, as `downcast` on the remainder of a downcast. **Help:**
  `` call `downcast_fields` in place of `downcast` on an extractor, with `use cgp::core::field::impls::CanDowncastFields;` in scope ``,
  when one holds.
- **`CGP-E127`: provider for other arguments.** `` `<P>` implements `<Trait>` only for `<A>`, not `<B>` ``, or
  `` `<P>` implements `<Trait>` only with `<Param> = <A>`, not `<Param> = <B>` ``: a provider whose impls differ
  from the wiring in exactly one argument: the context, as for
  `#[cgp_impl(new GreetPerson)] impl Greeter for Person` wired on `Robot`, or a component parameter, as for a
  pipeline stage that takes `u64` after one that returns `String`. Several impls join with "or", and an impl's
  own generic parameters print as `_`. An associated type in the header reads as the type that it
  stands for, unless a parameter of the impl decides it. Unlike `CGP-E115`, the type is a provider,
  so the cause names no `help`.
- **`CGP-E128`: wiring without `IsProviderFor`.** `` the wiring of `<C>` on `<X>` has no `IsProviderFor` impl ``:
  a hand-written `DelegateComponent` impl without the `IsProviderFor` impl `delegate_components!` writes beside
  each entry. A check passes, since it needs only the delegate's impl, but every consumer call fails. **Help:**
  `` replace the hand-written `DelegateComponent` impl with `delegate_components! { <X> { <C>: <P> } }` ``, when
  the source holds the impl. An impl that a macro writes gets none.
- **`CGP-E129`: unbounded type parameter.** `` the type parameter `<T>` of `<f>` is not bounded by `<Trait>` ``:
  a consumer method called on a value of a type parameter without the bound. A parameter of an impl,
  which has no name, keeps rustc's error, whose own help writes the bound. rustc's advice to use
  associated-function syntax is dropped. **Help:** `` add the bound `<T>: <Trait>` to `<f>` ``. It
  is left out when `<T>` is an `impl Trait`, or when the name `<Trait>` is not in scope at `<f>`.
- **`CGP-E130`: dispatched payload without its trait.**
  `` the payload `<P>` of the variant `<V>` does not implement `<Trait>` ``, or
  `` the fieldless variant `<V>` has no payload that implements `<Trait>` ``: a
  `#[cgp_auto_dispatch]` trait's walk dispatches a variant to its payload's impl of the trait, which
  the payload lacks. A fieldless variant's payload is `Nil`. The walk's step for the variant sits
  directly above the bound, and the payload has no impl of the trait beside the macro's blanket
  impl. A payload whose own impl fails deeper keeps `CGP-E117`. Several payloads that lack one
  trait read as `` the payloads `<P>` and `<Q>` do not implement `<Trait>` ``.
  **Help,** by the payload:
  - **A payload of the checked crate,** also behind a reference and in a `#[fundamental]` struct
    such as `Box`, or a trait object of one of the crate's traits:
    `` implement `<Trait>` for `<P>`: `#[cgp_auto_dispatch]` implements it for `<Enum>` by calling each variant's payload ``,
    one help naming every such payload.
  - **A foreign payload:**
    `` hold `<P>` in a payload struct, as `<V>(<V>)` with `pub struct <V>(pub <P>);`, and implement `<Trait>` for `<V>`; an impl for `<P>` conflicts with the macro's blanket impl ``.
    The struct is named `<V>Payload` where `<P>` names a type like the variant. Where `<P>` is
    printed without its lifetime, as `&str`, the help reads
    `` hold `<P>` in a payload struct that the variant `<V>` takes in its place, and implement `<Trait>` for that struct ``,
    with the same end.
  - **A fieldless variant:**
    `` give the variant `<V>` a payload, as `<V>(<V>)` with `pub struct <V>;`, and implement `<Trait>` for `<V>`, or dispatch the enum with `#[derive_dispatch]`; an impl for `Nil` conflicts with the macro's blanket impl ``.
- **`CGP-E131`: copied field not `Copy`.** `` the field `<f>` of `<T>` is read by value, and `<F>` is not `Copy` ``:
  a bare owned `#[implicit]` argument reads its field through `CopyField`, whose `ValueGetter` impl
  requires `Copy`. The `ValueGetter` node states the cause when its `Copy` clause alone fails. An
  `Option<String>` field therefore reads alike, and a missing field keeps `CGP-E110`. **Help:**
  `` borrow the field, as `<f>: &str`, or clone it, as `#[implicit(CloneField)] <f>: <F>` with `use cgp::core::field::impls::CloneField;` ``,
  with `Option<&str>` for an `Option<String>` and `&<F>` otherwise, and the clone only when `<F>`
  is `Clone`. The clone depends on what the argument reads from:
  - **Another argument,** as `#[implicit(in request)]` does:
    `` or clone it and keep the `in`, as `#[implicit(CloneField in ...)] <f>: <F>` ``. The error has
    the type of that argument and not its name.
  - **Different sources in different functions:**
    `` or clone it through `CloneField` in its `#[implicit]` attribute ``.
- **`CGP-E132`: source error without an error kind.**
  `` `<E>` has no error kind: it does not implement `core::error::Error` ``: an error raiser such as
  a backend's `RaiseAnyhowError` dispatches its source on `ErrorImplKind`, which every
  `core::error::Error` type has. The cause applies only below an `ErrorRaiser` impl, so a
  program's own `ErrorImplKind` bound stays `CGP-E117`. **Helps:**
  - **A type the program owns:** `` implement `core::error::Error` for `<E>` ``.
  - **A raiser wired by its bare key,** which conflicts with `open` if kept beside it:
    `` replace `ErrorRaiserComponent: <P>` with `open ErrorRaiserComponent;` and one entry for each source type the context raises, with `<E>`'s routed to a raiser that formats it through `<Display or Debug>` ``.
  - **A raiser key redirected,** by `open` or by a `=> @path` entry, to the path `<path>`:
    `` route `<E>` to a raiser that formats it through `<Display or Debug>`, with its entry `<path>.<E>` ``,
    where `open` gives `@ErrorRaiserComponent`.

  A route help opens with "or" after the impl help, names no provider, and takes `Display` before
  `Debug`. It is left out for a type with neither trait, for a namespace's wiring, and for a source
  that holds a reference.
- **`CGP-E133`: fields held as optional.** `` field `<f>` of `<T>` is held as optional, but has to be unset ``,
  or `has to be set`: a call on an optional builder needs the field in a plain state. A builder
  step, a `build_field`, and a merge need it unset, and a `take_field` or a step's source that reads
  it needs it set. A `finalize_build` needs every field set, and names several as
  `` fields `<f>` and `<g>` of `<T>` are held as optional, but have to be set ``.

## Uncoded rewrites

These rewrites improve a diagnostic's readability without classifying its main message, so they carry no
code of their own:

- **Root-cause notes and dependency chains:** one `root cause: …` note over the chains of every recovered
  cause, and a `help` for each fix, on a coded or a kept rustc message.
  [The transformed diagnostic](implementation/typed-resolution/output.md) owns them.
- **Obligation-note renaming:** the `required for … to implement …` notes of an unresolved diagnostic name
  the consumer and provider traits instead of the wiring traits. A generated parameter such as `__Context__`
  is never called a context.
- **Path stripping:** rustc's module paths go (`cgp::macro_prelude::Chars` becomes `Chars`), but a
  qualifier that tells two types apart stays (`std::io::Error` beside a crate's own `Error`), and so
  does the path of a `use` statement a `help` writes. It applies to every rewritten message, and to
  any other only when a resugaring below fired there.
- **Resugaring:** `Symbol!`, `Product!`, `Sum!`, `Struct!`, `Enum!`, and `Path!` restore the surface syntax of
  their expansions. An open-ended path, which rustc prints with `_` for the tail the macros append, has no
  `Path!` spelling, so it stays a list, and a rewritten message names it as its key (`@foo.bar`).
  [Resugaring](implementation/resugaring.md) owns the rules.
- **Missing-field clauses:** an unmet `` `HasField<Symbol!("name")>` `` clause in a sub-message becomes
  `` missing field `name` on `Context` `` when the diagnostic shows the context implementing `HasField` for
  another field.
- **Method-probe advice removal:** rustc's "this is an associated function, not a method" framing and its "use
  associated function syntax instead" suggestion go from a consumer-method `E0599` the resolver declined, both
  artifacts of CGP's `self`-less provider methods, so the unmet wiring bound leads.
- **A misspelled `#[use_type]` import's help:** on an `E0576` at a bare alias in a generated item,
  the compiler's suggestion to respell the alias, which does not compile, becomes
  `` rename `<Type>` to `<Similar>` in the `#[use_type]` import from `<Trait>` and in each use of `<Type>` ``,
  without the last clause when the import gives an `as` alias. The class is
  [unresolved imported abstract type](../cgp/errors/lowering/unresolved-imported-type.md).

## Maintaining this catalog

The codes are defined in the code, so this catalog tracks them under the
[synchronization rule](../AGENTS.md#keeping-each-section-in-step-with-its-source). Each
constant is in the crate that words its message. `CGP-E001`, `CGP-E003` to `CGP-E005`, `CGP-E050`,
and `CGP-E051`, the classes of a resolved failure, are in
[`cargo-cgp-diagnosis-plan`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-diagnosis-plan).
`CGP-E002` is in
[`cargo-cgp-rewrite`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-rewrite),
which also words it from a message's text, `CGP-E020` and `CGP-E021` are in
[`cargo-cgp-wiring-overflow`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-wiring-overflow),
and `CGP-E101` to `CGP-E105` are in
[`cargo-cgp-cause`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-cause).
Every other code, of a class of mistake or of a root cause, is in the crate of its
[domain](implementation/architecture.md#the-domain-crates), under
[`crates/domain/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain). Each `help`
is worded beside its message, from what
[the reader crates](implementation/architecture.md#the-reader-crates) recover.

A new main-message class takes the next free number in its family's block, and a family that
outgrows its block takes the next free one; `CGP-E030` to `CGP-E039` is full. A new tree step takes
the next number from `CGP-E101` to `CGP-E109`, and a new root cause the next from `CGP-E110` onward.
Add the constant and register the code here in the same change, and list it in
[`codes.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/model/cargo-cgp-wording-wiring/tests/wording_wiring/codes.rs),
the test that no two constants share a code. A rewrite that does not classify its main message goes
under [uncoded rewrites](#uncoded-rewrites) instead.
