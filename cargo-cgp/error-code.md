# CGP Error Codes

`cargo-cgp` puts a stable code on every main message that it rewrites into a CGP-specific one, and
on every entry of the dependency tree beneath it. This catalog says what each code means and what to
do about it. The [error class](../cgp/errors/README.md) that an entry links shows the program behind
the message and rustc's own error.

## The code scheme

A code is the letters `CGP-E` and three digits, in square brackets at the start of the rewritten
message:

```text
error[E0277]: [CGP-E001] missing field `height` on `Rectangle`
```

**The hundreds digit says what the code classifies.** A `CGP-E0xx` code heads a main message. It
says at which trait the failure stands, or which mistake the compiler rejected. A `CGP-E1xx` code
names one entry of the tree: `CGP-E101` to `CGP-E109` for the steps of the chain, and `CGP-E110`
onward for the root causes that it ends at.

**Look up the code of the root cause when a message has two.** A failure headed by `[CGP-E001]` can
end at `[CGP-E110]`, and the second code leads to the fix.

**rustc's own code always stays,** because the rewrite restates the error and does not reclassify
it. `rustc --explain E0277` still works.

**A message without a code is no recognized mistake of CGP.** It keeps rustc's wording, although the
tool may have changed the notes below it, as [the uncoded rewrites](#uncoded-rewrites) list.

## Codes

The headline codes come in blocks of ten, one for each family of mistakes:

| Block | Family | New codes |
| --- | --- | --- |
| `CGP-E001` to `CGP-E009` | A trait that the context cannot use | open |
| `CGP-E010` to `CGP-E019` | Conflicting wiring, and tables of a wrong shape | full |
| `CGP-E020` to `CGP-E029` | Lookups without an end, and coherence | open |
| `CGP-E030` to `CGP-E039` | A definition that names or declares the wrong trait | closed |
| `CGP-E040` to `CGP-E049` | Names in the wiring that do not resolve | closed |
| `CGP-E050` to `CGP-E059` | Extensible data | open |
| `CGP-E060` to `CGP-E069` | More tables of a wrong shape | open |
| `CGP-E070` to `CGP-E079` | More mistakes in what a macro was given | closed |
| `CGP-E080` to `CGP-E089` | Bodies that `#[handle_error]` and `#[handle_log]` rewrite | closed |

A closed block words mistakes inside one definition or one table, which fail without any other code.
[The tool leaves](README.md#what-the-tool-is-for) further mistakes of that kind to rustc, so the
block takes no new code.

### `CGP-E001`: consumer trait not implemented

- **Message:** `` [CGP-E001] <cause> ``, which is the root cause in the words of its own code, as in
  `` [CGP-E001] missing field `height` on `Rectangle` ``.
  - **Several causes of one kind:** they are stated together, as in
    `` missing fields `first_name` and `last_name` on `Person` ``. A list of more than four names
    the first three and counts the rest.
  - **Mixed causes:**
    `` [CGP-E001] the consumer trait `<Consumer>` is not implemented for context `<Context>`: 2 root causes ``,
    or `` the consumer traits … are not implemented `` when the failure spans several components.
- **Means:** the context cannot use a component that a check, a call, or a bound expects it to use.
  Either the wiring is missing, or the wired provider needs something that the context lacks.
- **Fix:** follow the `root cause:` note to its last entry, and look up that code.
- **More:** [check-trait failure](../cgp/errors/checks/check-trait-failure.md) has the programs and
  rustc's errors, and [typed resolution](implementation/typed-resolution/overview.md) how the tool
  finds the cause.

### `CGP-E002`: provider trait not implemented

- **Message:** `` [CGP-E002] <cause> ``, in the forms of
  [`CGP-E001`](#cgp-e001-consumer-trait-not-implemented). For mixed causes it reads
  `` the provider trait `<ProviderTrait>` with context `<Context>` is not implemented for provider `<Provider>` ``.
- **Means:** the provider that a `#[check_providers(...)]` entry or a direct call such as
  `Add::try_compute(&App, …)` names does not serve the context, because one of its own requirements
  is unmet. The context's wiring has no part in it. A check that carries a type parameter, as
  `<T> App<T>`, gives it too, [without a root cause](issues/usability.md#checks).
- **Fix:** follow the `root cause:` note to what the provider lacks. Without one, read the notes
  below the headline, or check a concrete type.
- **More:** [check-trait failure](../cgp/errors/checks/check-trait-failure.md), and
  [unsatisfied dependency](../cgp/errors/hidden/unsatisfied-dependency.md) for a direct call.
  [typed resolution](implementation/typed-resolution/overview.md) says how the tool finds the cause.

### `CGP-E003`: wrapper trait not implemented

- **Message:** `` [CGP-E003] <cause> ``, in the forms of
  [`CGP-E001`](#cgp-e001-consumer-trait-not-implemented). For mixed causes it reads
  `` the trait `<Wrapper>` is not implemented for context `<Context>` ``. A type without wiring is
  not called a context.
- **Means:** a trait that is no CGP component cannot be used, because a component that it depends on
  fails. It is a wrapper of your own, such as one that adds a `Send` bound over a consumer trait, or
  the blanket trait of a `#[cgp_fn]` or `#[blanket_trait]`.
- **Fix:** follow the `root cause:` note. The tree starts at the wrapper and goes on to the traits
  that it is made of.
- **More:** [check-trait failure](../cgp/errors/checks/check-trait-failure.md), and
  [typed resolution](implementation/typed-resolution/overview.md) for the tool.

### `CGP-E004`: field has the wrong type

- **Message:**
  `` [CGP-E004] field `<field>` on `<Context>` has type `<actual>`, but `<expected>` is required ``.
  A field of a tuple struct goes by its position, as in ``field `0` on `Pair` ``.
- **Means:** the field exists and derives `HasField`, but a provider needs another type. The message
  names the struct that declares the field, which can be one that the context dereferences to.
- **Both forms of the required type:** a type that a provider writes through an
  [abstract type](../cgp/concepts/abstract-types.md) is shown as written, with what it stands for in
  parentheses: `` but `Pool<<App as HasDbType>::Db>` (`Pool<Postgres>`) is required ``. The first
  form leads to the wiring entry, and the second is the type to compare with the field's.
- **Fix:** change the type of the field, bind the abstract type to the type that the field has, or
  change the provider to accept it.
- **More:** [check-trait failure](../cgp/errors/checks/check-trait-failure.md), and
  [the fields](implementation/causes/fields.md) for how the tool decides.

### `CGP-E005`: abstract type has the wrong type

- **Message:**
  `` [CGP-E005] abstract type `<assoc>` of `<Trait>` on `<Owner>` is `<actual>`, but `<expected>` is required ``.
  It reads `associated type` for a trait that `#[cgp_type]` did not define. The required type has
  both forms, as for [`CGP-E004`](#cgp-e004-field-has-the-wrong-type).
- **Means:** the owner supplies one type, and a provider requires another. For example, a context
  binds `type Error = String;`, while a provider pins
  `#[use_type(HasErrorType.{Error = AppError})]`. A field whose tag is a type of your own comes here
  too, as ``associated type `Value` of `HasField<Volume>` on `App` ``.
- **Fix:** bind the required type, in the `type` statement or the entry that binds the type now, or
  change the provider to work with the type that the owner gives. For the associated type
  of an ordinary trait, change the impl that sets it.
- **More:** [check-trait failure](../cgp/errors/checks/check-trait-failure.md), and
  [the unmet bounds](implementation/causes/bounds.md) for how the tool decides.

### `CGP-E006`: abstract type bound to a type without its bound

- **Message:**
  `` [CGP-E006] the abstract type `<assoc>` of `<Trait>` is bound to `<type>` on `<Context>`, but it requires `<Bound>` ``.
  Where the type is the component's own key, it reads
  `` … is bound to its own key `<Marker>` on `<Context>` … ``.
- **Means:** the trait declares the type with a bound, as `type Scalar: Copy;`, and the type that
  the context chose does not meet it. `type Scalar = Scalar;` binds the type to its own key, since
  both names are the short name. `type Error = UseType<String>;` binds it to `UseType<String>`.
- **Fix:** choose a type that meets the bound, or implement the bound for the type. In a `type`
  statement, write the type alone, and by its path where it has the name of the abstract type, as
  `type Scalar = units::Scalar;`.
- **More:** [an abstract type without its
  bound](../cgp/errors/checks/check-trait-failure.md#abstract-type-without-its-bound), and [the
  unmet bounds](implementation/causes/bounds.md) for how the tool decides.

### `CGP-E010`: duplicate wiring

- **Message:** `` [CGP-E010] conflicting wiring: `<Context>` wires <key> twice ``. The key reads as
  what it is: `` component `<Marker>` ``, `` type `String` ``, or `` `@a.b` ``. Inside a namespace,
  the subject is its lookup trait, as in
  `` `DefaultImpls1<ShowImplComponent>` wires type `String` twice ``. Two bare-key `for` loops over
  one table wire `` every key forwarded through `<Table>` ``.
- **Means:** two entries map the same key, in a `delegate_components!` table, a `cgp_namespace!`
  body, or two `#[default_impl(… in …)]` registrations.
- **Fix:** remove one of the two entries, which rustc's carets mark.
- **More:** [conflicting wiring](../cgp/errors/wiring/conflicting-wiring.md), and
  [the wiring conflicts](implementation/reshapes/wiring-conflicts.md) for how the tool decides.

### `CGP-E011`: overlapping wiring

- **Message:**
  `` [CGP-E011] conflicting wiring: `<Context>` wires <key>, which <source> already covers ``. The
  source is the entry that covers the other one, whichever comes first.
- **Means:** two different keys overlap: a generic entry over a specific one, a path that is the
  start of another, or a path that a namespace join already forwards. A child namespace that defines
  a key of its parent again gives this code too.
- **Fix:** remove the entry that is covered, or narrow the one that covers it.
- **More:** [conflicting wiring](../cgp/errors/wiring/conflicting-wiring.md) and
  [namespace override conflict](../cgp/errors/wiring/namespace-override-conflict.md), and
  [the wiring conflicts](implementation/reshapes/wiring-conflicts.md) for how the tool decides.

### `CGP-E012`: multiple namespaces

- **Message:**
  `` [CGP-E012] conflicting wiring: `<Context>` joins both `<A>` and `<B>`, but a target type in `delegate_components!` can join only one namespace ``.
- **Means:** two statements of one table each cover every key: two joins, or a join and a bare-key
  `for` loop.
- **Fix:** join one namespace, and let it inherit the other. Move the key of a bare `for` loop into
  a path.
- **More:**
  [overlapping namespace forwarding](../cgp/errors/wiring/namespace-forwarding-conflict.md), and
  [the wiring conflicts](implementation/reshapes/wiring-conflicts.md) for how the tool decides.

### `CGP-E013`: redirect collision

- **Message:**
  `` [CGP-E013] conflicting wiring: `<Context>` wires <component> directly, but it is redirected to `<path>` ``.
- **Means:** an entry names a component by its bare key, while an `open` statement, a `=>` entry, or
  a joined namespace already redirects that key to a path. In a namespace, it is the bare key of a
  component with `#[prefix]`.
- **Fix:** write the provider under the path that the message names, or remove one of the two
  entries. For a generic component, the path ends in a segment for each of its parameters, as in
  `@AreaCalculatorComponent.<Shape> Shape`. Another entry can hold the path already, such as one
  for a single type below it. Moving the provider there then gives a `CGP-E010` or a `CGP-E011`.
- **More:** [conflicting wiring](../cgp/errors/wiring/conflicting-wiring.md) and
  [namespace override conflict](../cgp/errors/wiring/namespace-override-conflict.md), and
  [the wiring conflicts](implementation/reshapes/wiring-conflicts.md) for how the tool decides.

### `CGP-E014`: duplicate redirect

- **Message:**
  `` [CGP-E014] conflicting wiring: `<Context>` redirects <component> twice, to `<path>` and to `<path>` ``,
  or `` … twice, both times to `<path>` ``.
- **Means:** two redirects serve one component: two `open` statements or `=>` entries, an `open` for
  a component that the joined namespace already redirects, or two `#[prefix]` attributes into one
  namespace.
- **Fix:** keep one of them.
- **More:** [conflicting wiring](../cgp/errors/wiring/conflicting-wiring.md) and
  [namespace override conflict](../cgp/errors/wiring/namespace-override-conflict.md), and
  [the wiring conflicts](implementation/reshapes/wiring-conflicts.md) for how the tool decides.

### `CGP-E015`: check that conflicts with another check

- **Message:** four forms, by what the check conflicts with:
  - **Its own repeat:** `` [CGP-E015] `<macro>` checks `<entry>` twice for `<Context>` ``, or
    `` checks `<entry>` 3 times ``.
  - **An entry for some of the same types:**
    `` [CGP-E015] the check of `<entry>` for `<Context>` overlaps another one ``.
  - **An impl of the check trait by hand:**
    `` [CGP-E015] the check of `<entry>` for `<Context>` conflicts with an impl that the program writes ``.
  - **A provider that `#[check_providers(...)]` names again:**
    `` [CGP-E015] `<macro>` checks the provider `<Provider>` more than once for `<Context>` ``.
- **Means:** the macro writes one impl for each check, and two of them are for the same types.
- **Fix:** keep one of the checks. Remove an impl that you wrote for the check trait, since the
  macro writes them all.
- **More:** [checks that conflict](../cgp/errors/checks/check-tables.md#checks-that-conflict), and
  [the check tables](implementation/reshapes/check-tables.md) for how the tool decides.

### `CGP-E016`: two check tables with one name

- **Message:** `` [CGP-E016] two `<macro>` tables in one module check `<Context>` ``, or
  `` … name their check trait `<Name>` `` when a `#[check_trait(...)]` attribute gives the name. For
  tables of different macros it opens with
  `` a `check_components!` table and a `delegate_and_check_components!` table ``.
- **Means:** each table defines a check trait, named after its context by default, and one module
  cannot hold two of one name.
- **Fix:** merge the two tables, or give one of them another name with `#[check_trait(...)]`.
- **More:** [two tables of one name](../cgp/errors/checks/check-tables.md#two-tables-of-one-name), and
  [the check tables](implementation/reshapes/check-tables.md) for how the tool decides.

### `CGP-E017`: `for` loop whose key skips its variable

- **Message:**
  `` [CGP-E017] the `for` loop in the wiring of `<Context>` binds `<T>`, but its key `<key>` does not use it ``,
  or `` … in the namespace `<Namespace>` … ``.
- **Means:** a loop wires one entry for each type that its table lists, so the key has to hold the
  variable that stands for the type.
- **Fix:** write the variable in the key, at the place of the type that the loop covers.
- **More:** [unconstrained generic](../cgp/errors/wiring/unconstrained-generic.md), and
  [the entry generics](implementation/reshapes/entry-generics.md) for how the tool decides.

### `CGP-E018`: `#[default_impl]` on a generic provider impl

- **Message:**
  `` [CGP-E018] `#[default_impl]` cannot register `<Provider>` for `<key>`, because the provider's impl is generic over `<T>` ``.
- **Means:** a registration is for one key, and nothing in it chooses the parameter of the impl. The
  context that an impl names itself, as in `impl<Context> … for Context`, is such a parameter too.
- **Fix:** write the impl for the key alone, in the form of `#[cgp_impl]` that leaves the context
  out. Where the provider struct takes the parameter, put the type of the key, one value, or one
  lifetime such as `'static` in its place.
- **More:** [unconstrained generic](../cgp/errors/wiring/unconstrained-generic.md), and
  [the entry generics](implementation/reshapes/entry-generics.md) for how the tool decides.

### `CGP-E019`: entry whose key skips its generic parameters

- **Message:**
  `` [CGP-E019] the entry for `<key>` in the wiring of `<Context>` binds `<T>`, but its key does not use it ``,
  or `` … in the namespace `<Namespace>` … ``. Several parameters read
  `` binds `T` and `U`, but its key does not use them ``.
- **Means:** an entry can declare generic parameters, as `<T> Key<T>: Provider<T>`, and so can a
  `type` statement, as `type <T> Scalar = Vec<T>;`. The lookup knows only what the key holds. A
  lifetime counts only where the value of the entry uses it.
- **Fix:** write a concrete type, value, or lifetime where the entry uses the parameter, and remove
  the parameter. Or use it in the key.
- **More:** [unconstrained generic](../cgp/errors/wiring/unconstrained-generic.md), and
  [the entry generics](implementation/reshapes/entry-generics.md) for how the tool decides.

### `CGP-E020`: wiring that leads back to itself

- **Message:**
  `` [CGP-E020] the wiring for the consumer trait `<Consumer>` on context `<Context>` never resolves, because the lookup leads back to itself ``.
- **Means:** the lookup needs a requirement that it is already working on. The plain case is a
  component that is wired to `UseContext`, while the context has no other implementation of its
  consumer trait. An error route that raises its own `String` through `DebugError`, and a recursive
  data type whose providers go through the context again, close the same kind of loop. So do two
  namespaces that inherit from each other, where the `help` does not apply.
- **Fix:** wire a provider that does not need the consumer trait that it provides. A `help` without
  a provider's name can have these reasons:
  - **The loop closes inside a higher-order provider.** Look at its inner provider, which can be a
    default `UseContext`.
  - **An entry names an aggregate provider,** whose own table has the provider that loops.
  - **The component, or one that it needs, is wired twice,** which a `[CGP-E010]` also says. At
    least one of the two entries loops, so keep one that does not.
- **More:** [wiring cycle](../cgp/errors/wiring/wiring-cycle.md),
  [namespace inheritance cycle](../cgp/errors/wiring/namespace-inheritance-cycle.md), and
  [lookups that never end](implementation/typed-resolution/endless-lookups.md) for how the tool
  decides.

### `CGP-E021`: wiring that grows without end

- **Message:**
  `` [CGP-E021] the wiring for the consumer trait `<Consumer>` on context `<Context>` never resolves, because the lookup grows at every step (`<Larger>`, …) ``.
  The example is the first larger requirement, as `` `CanShow<Vec<u32>>` ``, or the first larger
  type.
- **Means:** each step needs a consumer trait for a larger type, so nothing repeats, and the
  compiler stops at its recursion limit. A provider of `CanShow<T>` that requires `CanShow<Vec<T>>`
  is the plain case. The lookup that grows can be that of another component, which the checked one
  leads to.
- **Fix:** wire a provider whose requirements do not grow. A higher recursion limit does not help.
- **More:** [wiring cycle](../cgp/errors/wiring/wiring-cycle.md), and
  [lookups that never end](implementation/typed-resolution/endless-lookups.md) for how the tool
  decides.

### `CGP-E022`: orphan-rule namespace registration

- **Message:**
  `` [CGP-E022] cannot register the foreign <key> into the foreign namespace `<Namespace>` ``, where
  the key is `` component `<Marker>` ``, `` type `<Type>` ``, or `` path `@…` ``.
- **Means:** the crate adds an entry to a namespace of another crate, for a key that it does not own
  either. Rust's orphan rule rejects the impl behind the entry.
- **Fix:** own one of the two. Key the entry on a component of your own, by its bare key and not
  by a path, register it in the crate that defines the namespace, or define a namespace that
  inherits the foreign one, as `cgp_namespace! { new MyNamespace: <Namespace> { … } }`.
- **More:** [orphan-rule violation](../cgp/errors/wiring/orphan-rule.md), and
  [the conflicts](implementation/reshapes/wiring-conflicts.md#orphan-registrations) for how the tool
  decides.

### `CGP-E023`: an impl beside a `#[cgp_auto_dispatch]` blanket impl

- **Message:**
  `` [CGP-E023] `#[cgp_auto_dispatch]` implements `<Trait>` for every extensible type, so the impl for `<Type>` overlaps it ``.
- **Means:** the macro writes a blanket impl for every type with CGP's data derives. An impl by hand
  overlaps it for a type that has them, such as the dispatched enum, and for one that another crate
  may add them to: `Nil`, the payload of a fieldless variant, a foreign type such as `String`, or a
  built-in one such as `f64`.
- **Fix:** remove an impl for the enum, which has one through its payloads. Hold any other type in a
  payload struct of your own, and implement the trait for that struct. Or dispatch with
  `#[derive_dispatch]` on a component, whose context can wire a provider for any payload.
- **More:** [an impl beside a dispatch macro](../cgp/errors/wiring/dispatch-overlap.md), and
  [the dispatch overlaps](implementation/reshapes/dispatch-overlaps.md) for how the tool decides.

### `CGP-E030`: trait used but not declared

- **Message:** `` [CGP-E030] the trait `<Trait><Args>` is used but not declared as a dependency ``.
  The arguments are left out when the tool cannot read all of them.
- **Means:** the body of a `#[cgp_fn]`, `#[cgp_impl]`, or `#[cgp_module]` calls a consumer or
  blanket trait on its context, through `self`, `Self`, or a clone of the context, without declaring
  it. A function passed on as a value, as in `.map_err(Self::raise_error)`, counts as a call.
- **Fix:** declare the trait with `#[uses(<Trait>)]`, and with the arguments that the call uses.
  Without a `help`, one of three things holds. The trait has a lifetime or const parameter: write
  the argument by hand, as in `#[uses(CanGetPrefix<'a>)]` or `#[uses(TakeArray<3>)]`. Or its name
  is not in scope: import the trait first. Or the provider calls its own component: call the method
  through the provider, as `<RunAll as Runner<Self>>::start(self)`. When several traits declare the
  function and none is in scope, the message names the first of them, so check that it is the one
  that the body means.
- **More:** [undeclared dependency](../cgp/errors/lowering/undeclared-dependency.md), and
  [the undeclared traits](implementation/reshapes/undeclared-traits.md) for how the tool decides.

### `CGP-E031`: inner provider used but not imported

- **Message:** `` [CGP-E031] the inner provider `<Inner>` is used but not imported ``.
- **Means:** a higher-order provider calls its inner provider, as `<Inner>::method(self)`, or passes
  its function on, and no bound says which provider trait the parameter implements.
- **Fix:** import it with `#[use_provider(<Inner>: <ProviderTrait>)]`. The arguments of a generic
  component follow the trait, as in `#[use_provider(Inner: AreaCalculator<Shape>)]`, and the
  attribute adds the context itself. This form also holds where the report has no `help`: for a
  component with a lifetime, as `NameGetter<'a>`, and for a generic component in a `#[cgp_fn]`.
- **When the parameter is no provider:** a parameter that is the type of a value gets this code too
  where its provider names it, or in a `#[cgp_fn]`. It needs an ordinary bound in the `where` clause
  instead.
- **More:** [undeclared dependency](../cgp/errors/lowering/undeclared-dependency.md),
  [higher-order providers](../cgp/concepts/higher-order-providers.md), and
  [the undeclared traits](implementation/reshapes/undeclared-traits.md) for how the tool decides.

### `CGP-E032`: consumer trait used in a provider impl

- **Message:**
  `` [CGP-E032] `<Consumer>` is a consumer trait, but a `#[cgp_impl]` provider must implement its provider trait `<Provider>` ``.
- **Means:** the header of a `#[cgp_impl]` names the trait that callers use, where the trait that
  providers implement belongs.
- **Fix:** name the provider trait in the header, with the same arguments:
  `impl AreaCalculator<Rectangle>` for `impl CanCalculateArea<Rectangle>`.
- **More:** [wrong component half](../cgp/errors/lowering/wrong-component-half.md),
  [consumer and provider traits](../cgp/concepts/consumer-and-provider-traits.md), and
  [the trait misuse](implementation/reshapes/trait-misuse.md) for how the tool decides.

### `CGP-E033`: `#[cgp_impl]` on a non-CGP trait

- **Message:**
  `` [CGP-E033] `#[cgp_impl]` can only implement a CGP component's provider trait, but `<Trait>` is not a CGP component ``.
- **Means:** the trait in the header is neither half of a component, so it has no provider trait to
  implement.
- **Fix:** define the trait with `#[cgp_component(<ProviderTrait>)]`, and name that provider trait
  in the header. For an ordinary trait, drop `#[cgp_impl]` and write a plain `impl`.
- **More:** [wrong component half](../cgp/errors/lowering/wrong-component-half.md),
  [`#[cgp_impl]`](../cgp/reference/macros/cgp_impl.md), and
  [the trait misuse](implementation/reshapes/trait-misuse.md) for how the tool decides.

### `CGP-E034`: consumer trait in an inner-provider bound

- **Message:**
  `` [CGP-E034] `<Consumer>` is a consumer trait and cannot bound an inner provider; a higher-order provider imports its provider trait `<Provider>` ``.
- **Means:** `#[use_provider(Inner: CanCalculateArea)]` or a bound of the same form names the trait
  that a context implements. An inner provider implements the provider trait.
- **Fix:** name the provider trait in the bound, as in `#[use_provider(Inner: AreaCalculator)]`.
- **More:** [wrong component half](../cgp/errors/lowering/wrong-component-half.md),
  [higher-order providers](../cgp/concepts/higher-order-providers.md), and
  [the trait misuse](implementation/reshapes/trait-misuse.md) for how the tool decides.

### `CGP-E035`: abstract type used but not imported

- **Message:** `` [CGP-E035] the abstract type `<Type>` is used but not imported ``.
- **Means:** a CGP definition names an abstract type of its context, as `Self::Error` or a bare
  `Error`, without [`#[use_type]`](../cgp/reference/attributes/use_type.md). The attribute adds the
  bound that gives the type, and rewrites the bare name.
- **Fix:** import it with `#[use_type(<Trait>.<Type>)]`, and write the type bare.
- **More:** [undeclared dependency](../cgp/errors/lowering/undeclared-dependency.md), and
  [the undeclared requirements](implementation/reshapes/undeclared-requirements.md) for how the tool
  decides.

### `CGP-E036`: requirement not declared

- **Message:**
  `` [CGP-E036] the provider trait `<ProviderTrait>` requires `<Trait>` of the context, but the provider `<Provider>` does not declare it ``,
  with `them` for several requirements.
- **Means:** a component requires a trait of every context, through `#[extend(…)]`,
  `#[use_type(…)]`, a supertrait, or a `where` clause. A provider has to declare it too, even when
  its body never uses the trait.
- **Fix:** declare a trait with `#[uses(…)]`, and import an abstract type with `#[use_type(…)]`.
  Without a `help`, one requirement cannot be written as the message prints it:
  - **Over an anonymous lifetime,** as `'_`: give the lifetime a name in the impl first.
  - **A callable context,** printed as `Fn<(&u8,)>`: write the bound in a `where` clause, in the
    form `Fn(&u8) -> u8`.
  - **Two traits of one name:** write each by its path.
- **More:** [undeclared dependency](../cgp/errors/lowering/undeclared-dependency.md), and
  [the undeclared requirements](implementation/reshapes/undeclared-requirements.md) for how the tool
  decides.

### `CGP-E037`: provider trait in `#[uses]`

- **Message:**
  `` [CGP-E037] `<Provider>` is a provider trait and cannot be a `#[uses]` dependency; a dependency names its consumer trait `<Consumer>` ``.
- **Means:** [`#[uses]`](../cgp/reference/attributes/uses.md) puts a bound on the context, and a
  context implements the consumer trait.
- **Fix:** name the consumer trait in the attribute, with the arguments that a generic component
  takes, as in `#[uses(CanCalculateArea<Rectangle>)]`.
- **More:** [wrong component half](../cgp/errors/lowering/wrong-component-half.md), and
  [the trait misuse](implementation/reshapes/trait-misuse.md) for how the tool decides.

### `CGP-E038`: `#[cgp_impl]` provider not declared

- **Message:** `` [CGP-E038] the provider `<Provider>` is not declared ``.
- **Means:** `#[cgp_impl(GreetHello)]` implements the trait for a struct that has to exist already.
- **Fix:** write `#[cgp_impl(new GreetHello)]`, which declares the struct, or declare it yourself.
- **More:** [unresolved wiring name](../cgp/errors/wiring/unresolved-wiring-name.md), and
  [the wiring names](implementation/reshapes/wiring-names.md) for how the tool decides.

### `CGP-E039`: provider impl without the macro

- **Message:**
  `` [CGP-E039] the impl of `<Trait>` for `<Provider>` is written without `#[cgp_provider]` ``.
- **Means:** a plain `impl` implements a provider trait. The trait has `IsProviderFor` as a
  supertrait, and only CGP's macros write the provider's impl of it.
- **Fix:** add `#[cgp_provider]` to the impl, or write the provider with `#[cgp_impl]`.
- **More:**
  [provider impl without the macro](../cgp/errors/lowering/provider-impl-without-macro.md), and
  [trait misuse](implementation/reshapes/trait-misuse.md#provider-impls-without-the-macro) for how
  the tool decides.

### `CGP-E040`: consumer trait as a wiring key

- **Message:**
  `` [CGP-E040] the wiring key `<Consumer>` is a consumer trait, but a key names a component ``.
- **Means:** an entry has `CanGreet` as its key, where the component's marker, `GreeterComponent`,
  belongs.
- **Fix:** name the component, which is the provider trait's name with `Component` after it, unless
  the component sets another.
- **More:** [unresolved wiring name](../cgp/errors/wiring/unresolved-wiring-name.md), and
  [the wiring names](implementation/reshapes/wiring-names.md) for how the tool decides.

### `CGP-E041`: component not in scope

- **Message:** `` [CGP-E041] the component `<Component>` is not in scope ``. At a provider header
  that names its trait by a path, it reads `` … is not in module `<module>` ``. For a component
  that its crate does not export, it reads `` … is private in `<crate>` ``. In a `type` statement,
  it reads `` [CGP-E041] the abstract type `<Type>` is not in scope ``.
- **Means:** the component exists, but not under that name at that place. A wiring key names it,
  or the header of a provider does without showing it: `#[cgp_impl]` and `#[cgp_provider]` derive
  `GreeterComponent` from `impl Greeter`, and `crate::facade::GreeterComponent` from
  `impl crate::facade::Greeter`. A `type` statement names the component by [a short
  name](../cgp/reference/macros/cgp_type.md#the-key-and-its-short-name).
- **Fix:** import the component beside its trait, or the short name from the module that the
  message names. An editor offers the import as a fix. For a header with a path, name the trait
  through the module that defines its component, or export the component from the module in the
  path. A private component has to be exported by its own crate.
- **More:** [unresolved wiring name](../cgp/errors/wiring/unresolved-wiring-name.md), and
  [the wiring names](implementation/reshapes/wiring-names.md) for how the tool decides.

### `CGP-E042`: wiring key names no component

- **Message:** `` [CGP-E042] the wiring key `<Key>` names no component ``. In a `type` statement,
  it reads `` [CGP-E042] the name `<Name>` in a `type` statement names no abstract type ``.
- **Means:** the key was guessed from the consumer trait, as `HasScalarTypeComponent` for
  `ScalarTypeProviderComponent`, or it misspells a component or an abstract type.
- **Fix:** write the name that the `help` gives, and import it where it is not in scope. Remove
  the entry when the table already has one for that component. A component is named after its
  provider trait.
- **More:** [unresolved wiring name](../cgp/errors/wiring/unresolved-wiring-name.md), and
  [the wiring names](implementation/reshapes/wiring-names.md) for how the tool decides.

### `CGP-E043`: provider not declared

- **Message:** `` [CGP-E043] the provider `<Provider>` wired for `<Key>` is not declared ``.
- **Means:** the value of an entry names a provider that does not exist, often through a
  misspelling.
- **Fix:** declare the provider, or name one that exists. A `help` names a provider of the component
  with a similar name.
- **More:** [unresolved wiring name](../cgp/errors/wiring/unresolved-wiring-name.md), and
  [the wiring names](implementation/reshapes/wiring-names.md) for how the tool decides.

### `CGP-E044`: type in a wiring path not declared

- **Message:** `` [CGP-E044] the type `<Name>` in a wiring path is not declared ``.
- **Means:** a segment of an `@`-path that is not a lowercase identifier names a type, and this type
  does not exist.
- **Fix:** declare or import the type. If the segment was meant as a symbol, write it in lowercase.
- **More:** [unresolved wiring name](../cgp/errors/wiring/unresolved-wiring-name.md), and
  [the wiring names](implementation/reshapes/wiring-names.md) for how the tool decides.

### `CGP-E050`: extensible-data operation not implemented

- **Message:** `` [CGP-E050] <cause> ``, as in `` [CGP-E050] missing variant `Bar` on `Big` ``, in
  the forms of [`CGP-E001`](#cgp-e001-consumer-trait-not-implemented). For mixed causes it reads
  `` the trait `<Trait>` is not implemented for `<Type>` ``.
- **Means:** a cast, a builder, or an extractor is called on a value whose fields or variants are
  not in the state that the operation needs, or on a type without its data derive.
- **Fix:** look up the code of the cause, which is one of `CGP-E118` to `CGP-E126`, `CGP-E133`,
  `CGP-E110`, and `CGP-E117`.
- **More:** [extensible data](../cgp/errors/data/extensible-data.md), and
  [the data causes](implementation/causes/data.md) for how the tool decides.

### `CGP-E051`: builder step cannot run

- **Message:** `` [CGP-E051] <cause> ``, as in
  `` [CGP-E051] missing wiring for `AuditorComponent` on `App` ``, in the forms of
  [`CGP-E001`](#cgp-e001-consumer-trait-not-implemented). For mixed causes it reads
  `` the builder step `<Step>` cannot run on <value> ``, with the value in words, as
  `` the builder of `App` with no field set ``.
- **Means:** a step, an initializer, or a composite from `#[builder]` or `#[cgp_builder]` is called
  on a builder that it cannot run on. Its function reads a field that is not set yet, sets one that
  is set already, or needs wiring that the context lacks.
- **Fix:** look up the code of the cause. Call the step that sets a field before the one that reads
  it, drop one of two steps that set a field, or wire the component on the context.
- **More:** [extensible data](../cgp/errors/data/extensible-data.md), and
  [the data causes](implementation/causes/data.md) for how the tool decides.

### `CGP-E060`: check without parameters

- **Message:**
  `` [CGP-E060] the check of `<entry>` on `<Context>` names no parameters, so it checks the component at the unit parameters `()` ``.
- **Means:** the component takes parameters, its own or those of its key, and the entry gives
  none. The check then asks for the component at `()`, which the provider need not serve. None
  serves it for a component with two parameters or a lifetime.
- **Fix:** name the parameters that the context uses: `` `<entry>: <P>` `` in `check_components!`,
  and `#[check_params(<P>)]` in `delegate_and_check_components!`. A lifetime is written as
  `Life<'a>`. Without a `help`, the tool knows no particular parameters, so take those at which
  the program uses the component.
- **More:**
  [a check that names no parameters](../cgp/errors/checks/check-tables.md#an-entry-without-parameters),
  and [the check tables](implementation/reshapes/check-tables.md) for how the tool decides.

### `CGP-E062`: check of a type that is no component

- **Message:** `` [CGP-E062] the check of `<type>` on `<Context>` names no component ``.
- **Means:** an entry of a check table names a provider, or a type that a dispatch table is keyed
  by, where a component belongs.
- **Fix:** name the component that `#[cgp_component]` defines, such as `GreeterComponent`.
- **More:**
  [a check that names no component](../cgp/errors/checks/check-tables.md#an-entry-that-is-no-component),
  and [the check tables](implementation/reshapes/check-tables.md) for how the tool decides.

### `CGP-E063`: `type` statement on another key

- **Message:** three forms, by what the statement names:
  - **A type:**
    `` [CGP-E063] `<Type>` is not the key of an abstract type, but a `type` statement binds one ``.
  - **The key of a component that is no abstract type:**
    `` [CGP-E063] `<Component>` is the component of `<Consumer>`, which is not an abstract type ``.
  - **A trait:**
    `` [CGP-E063] `<Trait>` is a trait, but a `type` statement binds the key of an abstract type ``.
- **Means:** a [`type`
  statement](../cgp/reference/macros/delegate_components.md#binding-an-abstract-type-with-type)
  binds an abstract type, and the name on its left side stands for something else. Another type of
  that name is often in scope, as `std::fmt::Error` for `type Error = AppError;`.
- **Fix:** import the short name that the `help` gives, or write its path in the statement, as
  `type error_type_provider::Error = AppError;`. For a component that is no abstract type, write
  an entry with `:`. Without a `help`, no abstract type has that name in a module with the name
  that `#[cgp_type]` chooses, so look up the trait of the type.
- **More:** [a `type` statement for another
  key](../cgp/errors/wiring/unresolved-wiring-name.md#a-type-statement-for-another-key), and [the
  wiring names](implementation/reshapes/wiring-names.md#a-wrong-key-in-a-type-statement) for how
  the tool decides.

### `CGP-E070`: derived component names no component

- **Message:**
  `` [CGP-E070] the header derives the component `<Derived>` from the trait name `<Written>`, but the component of `<ProviderTrait>` is `<Component>` ``.
- **Means:** `#[cgp_impl]` and `#[cgp_provider]` derive the component from the trait's name in the
  header, and the component has another name. The trait is imported under another name, or the
  component renames its key or gives it parameters, as `AreaCalculatorComponent<Shape>`. Another
  struct can have the derived name, which the macro then takes for the key.
- **Fix:** name the component in the attribute: `#[cgp_impl(new UnitArea: AreaComponent)]`, or
  `#[cgp_provider(AreaComponent)]`. A key with parameters takes the arguments of the header, as in
  `#[cgp_impl(new SquareArea: AreaCalculatorComponent<Square>)]`. Without a `help`, the header can
  name the key by no path that the tool knows. Import the key through a public re-export, or add
  the crate that exports it as a dependency.
- **More:** [unresolved wiring name](../cgp/errors/wiring/unresolved-wiring-name.md), and
  [the wiring names](implementation/reshapes/wiring-names.md) for how the tool decides.

### `CGP-E071`: getter returns a non-`Copy` field by value

- **Message:** `` [CGP-E071] the getter `<name>` returns `<T>` by value, and `<T>` is not `Copy` ``.
  Several getters of one macro call read
  `` the getters `<a>` and `<b>` return fields by value whose types are not `Copy` ``. Both say "may
  not be `Copy`" where a bound could make the type `Copy`.
- **rustc's error:** an `E0277` on `<T>: Copy` at the attribute, with a note on `copy_value`.
- **Means:** a `#[cgp_auto_getter]` or `#[cgp_getter]` method returns a field by value. The macro
  copies the field, so its type has to be `Copy`.
- **Fix:** return a reference, as `&T`, `&str` for a `String`, or `Option<&str>` for an
  `Option<String>`. For a type that depends on a parameter or on the trait, declaring the bound
  `Copy` on the trait works too.
- **More:** [the getters](implementation/reshapes/getters.md) for how the tool decides.

### `CGP-E072`: composite step called out of order

- **Message:**
  `` [CGP-E072] the builder step `<step>` runs on `<Input>`, the output of `<producer>` in the chain that `#[use_builder]` declares ``.
  For a step that has run, it reads
  `` [CGP-E072] the builder step `<step>` is called again, after the chain that `#[use_builder]` declares has run it ``.
- **Means:** the body of a `#[cgp_builder]` calls a step out of the order of its `#[use_builder]`
  chain, or a second time.
- **Fix:** call the producer that the message names first, or remove the second call.
- **More:** [undeclared dependency](../cgp/errors/lowering/undeclared-dependency.md), and
  [the builder mistakes](implementation/reshapes/builder-mistakes.md) for how the tool decides.

### `CGP-E073`: module type not open

- **Message:** `` [CGP-E073] the module type `<Type>` of `<Trait>` is not open here ``, or
  `` the module types `<A>` and `<B>` of `<Trait>` are not open here ``.
- **Means:** a definition uses a type of a `#[cgp_module]` as the struct or enum that it is, while a
  plain import keeps the type opaque. Only an open import shows what is behind it.
- **Fix:** open it in the definition's import, as `#[use_type(<Trait>.{open <Type>})]`. Where the
  `help` has a `…`, write the argument that the program means.
- **More:** [module type use](../cgp/errors/lowering/module-type-uses.md), and
  [the module types](implementation/reshapes/module-types.md) for how the tool decides.

### `CGP-E074`: module type without its context

- **Message:** `` [CGP-E074] the context of the module type `<Type>` cannot be inferred ``.
- **Means:** a body names a type of a `#[cgp_module]` without its context, as `Slot::Outside`.
  Several contexts can share the type, so the compiler cannot tell which one is meant. In a CGP
  definition, the macros write the context for you, but not inside the call of another macro, such
  as `matches!`.
- **Fix:** write the context after the name of the type, as `Slot::<App>::Outside`, or
  `Slot::<Self>::Outside` in a definition.
- **More:** [module type use](../cgp/errors/lowering/module-type-uses.md), and
  [the module types](implementation/reshapes/module-types.md) for how the tool decides.

### `CGP-E080`: `?` on a foreign error

- **Message:** `` [CGP-E080] `?` cannot convert a `<Source>` into the context's abstract `Error` ``.
- **rustc's error:** an `E0277` "`?` couldn't convert the error to
  `<__Context__ as HasErrorType>::Error`".
- **Means:** a function that returns the context's abstract `Error` applies `?` to a `Result` with
  another error, such as a `ParseIntError`. The abstract type has no conversion from it.
- **Fix:** raise the error with `.raise_error::<Source>()?`, a magic method of
  [`#[handle_error]`](../cgp/reference/attributes/handle_error.md). For an error that borrows, write
  `.raise_error()?`, and declare the source for every lifetime, as in
  `#[uses(for<'a> CanRaiseErrorWithContext<Misread<'a>>)]`. A function without a receiver declares
  `CanRaiseError` instead.
- **More:** [the body mistakes](implementation/reshapes/body-mistakes.md) for how the tool decides.

### `CGP-E081`: untyped raise without a declared source

- **Message:**
  `` [CGP-E081] `.raise_error()` raises a source error type that `<function>` does not declare ``,
  or the same for `.raise_and_wrap_error()`.
- **Means:** a magic method without a type takes its source from the attribute's list or from
  another dependency, and neither names it.
- **Fix:** list the source, as `#[handle_error(ParseIntError)]`, or name it at the call, as
  `.raise_error::<ParseIntError>()`. For an error that borrows, declare it for every lifetime, as
  for [`CGP-E080`](#cgp-e080--on-a-foreign-error).
- **More:** [undeclared dependency](../cgp/errors/lowering/undeclared-dependency.md), and
  [the body mistakes](implementation/reshapes/body-mistakes.md) for how the tool decides.

### `CGP-E082`: `.wrap_error()` on a foreign error

- **Message:**
  `` [CGP-E082] `.wrap_error()` wraps the context's abstract `Error`, but this `Result` holds a `<Source>` ``.
- **rustc's error:** an `E0308` "expected associated type, found `<Source>`" at the call.
- **Means:** `.wrap_error()` adds a detail to an error that is already the context's abstract one.
- **Fix:** raise and wrap in one call, with `.raise_and_wrap_error::<Source>(…)`. For an error that
  borrows, leave the type out and declare the source, as for
  [`CGP-E080`](#cgp-e080--on-a-foreign-error).
- **More:** [the body mistakes](implementation/reshapes/body-mistakes.md) for how the tool decides.

### `CGP-E083`: log field that is not a `LogValue`

- **Message:**
  `` [CGP-E083] the log field `<field>` has the type `<T>`, which is not a `LogValue` ``. For an
  abstract or generic type it reads
  `` … has the abstract type `<T>`, which `<function>` does not bound by `LogValue` ``. Several
  fields of one type are named together.
- **rustc's error:** an `E0277` "the trait bound `<T>: LogValue` is not satisfied" at the macro's
  call.
- **Means:** a field of a `#[handle_log]` macro, such as `user = user` in `log_info!`, has a type
  that the loggers cannot record as it is.
- **Fix:** record the field through a formatting trait: `?user` or `user = ?value` through `Debug`,
  and `%user` or `user = %value` through `Display`. A type with neither trait needs one first, or an
  impl of `LogValue`. For an abstract or generic type, bound the type by `LogValue`, or by `Debug`
  with the `?` form.
- **More:** [the body mistakes](implementation/reshapes/body-mistakes.md) for how the tool decides.

## Dependency-tree entry codes

Each entry of a `root cause:` note's tree has a code, and the `root cause:` line repeats the code of
the cause that it names:

```text
= note: root cause: [CGP-E110] missing field `name` on `App`
        this is required through the dependency chain:
          [CGP-E101] consumer trait impl `CanGreet` for context `App`
          └─ [CGP-E102] provider trait impl `Greeter` with context `App` for provider `GreetHello`
            └─ [CGP-E104] trait impl `HasName` for `App`
              └─ [CGP-E110] missing field `name` on `App`
```

Read the tree from the top to see why something is needed, and from the bottom to see what is
missing. [The output](implementation/typed-resolution/output.md) and
[the root causes](implementation/causes/README.md) say how the tool builds it.

### The steps of a chain

A step needs no fix of its own. It says what the entry above it asked for:

| Code | Step | Reads as |
| --- | --- | --- |
| `CGP-E101` | a consumer trait | `` consumer trait impl `<Trait>` for context `<Context>` `` |
| `CGP-E102` | a provider trait | `` provider trait impl `<Trait>` with context `<Context>` for provider `<Provider>` ``, or `` provider trait `<Trait>` required of provider `<Provider>` with context `<Context>` `` above a type that is no provider |
| `CGP-E103` | a lookup that a path redirects | `` redirect lookup to `@…` in `<Table>` ``, where the table is the context or an aggregate provider |
| `CGP-E104` | any other trait | `` trait impl `<Trait>` for `<Type>` `` |
| `CGP-E105` | the dispatch of an enum | `` the dispatch of `<method>` to the variant `<Variant>` `` |

A type without wiring of its own is not called a context. A builder or an extractor is named in
words, as in `` the builder of `App` with no field set ``, because its type is generated.

### `CGP-E110`: missing field

- **Message:** `` missing field `<f>` on `<T>` ``, or
  `` the field `<f>` is not available on `<T>`, a type of another crate ``.
- **Means:** a provider or a getter reads the field, and the struct does not have it. For extensible
  data, an operation names a field that the struct lacks. A struct of another crate can also have
  the field and not give it through `HasField`.
- **Fix:** add the field, or correct its name on one side. For a struct of another crate, read a
  field that it derives, or hold the value in a struct of your own. A provider wired to
  `UseField<Symbol!("…")>` can also be wired to another field. Without a `help` that adds it, the
  struct may lack `#[derive(HasField)]` as well.
- **More:** [check-trait failure](../cgp/errors/checks/check-trait-failure.md), and
  [the fields](implementation/causes/fields.md).

### `CGP-E111`: unimplemented accessor

- **Message:** `` `HasField` not derived for field `<f>` of `<T>` ``, or
  `` … for fields `<f>` and `<g>` of `<T>` ``.
- **Means:** the field exists, but providers read it through `HasField`, which the struct does not
  derive.
- **Fix:** add `#[derive(HasField)]` to the struct that the message names.
- **More:**
  [a struct without the derive](../cgp/errors/checks/check-trait-failure.md#missing-derive),
  and [the fields](implementation/causes/fields.md).

### `CGP-E112`: field type mismatch

This is the cause behind [`CGP-E004`](#cgp-e004-field-has-the-wrong-type), in the same words. That
entry has the fix.

### `CGP-E113`: missing delegate entry

- **Message:** `` missing wiring for `<key>` on `<Context>` ``. The key is a component, or the
  whole path that the lookup reads.
  - **An abstract type:**
    `` the abstract type `<assoc>` of `<Trait>` is not bound on `<Context>` ``, or
    `` the abstract types `<A>` and `<B>` are not bound on `<Context>` `` in a headline.
  - **Beside another missing component:** the headline has the key of the type, as
    `` missing wiring for `ErrorTypeProviderComponent` and `ErrorRaiserComponent` on `<Context>` ``,
    and the root cause names the type.
- **Means:** the context wires no provider for the component, or its entries stand where the lookup
  does not reach them.
- **Fix:** wire the key to a provider, or add the statement that the `help` names. An `open`
  statement or a namespace in the `help` means that the context already has entries for the
  component, which no lookup reaches. Do not add an entry for the key as well, since it would
  conflict with the statement (`E0119`).
- **A path that lacks a segment:** an entry misses the lookup when its path leaves out a parameter
  of the component. Compare its path with the key in the message. Write the segment as a type, or as
  a generic one where no other entry overlaps it, as in `@ComputerComponent.<Code> Code.Shape`.
- **A path that ends in `Nil`** belongs to a variant without fields. `Nil` is in
  `cgp::core::field::types`.
- **For an abstract type:** choose the type with `type Scalar = f64;`, after an import of its
  short name, or with the path of a namespace, as `type @app.types.Unit = u8;`. The statement
  stands before the entries of the table. Where two types have one short name, import each under a
  name of its own.
- **For an array in the path,** as `@LabelTypeProviderComponent.[u8; 2]`: give the array an alias,
  `type Pair = [u8; 2];`, and write the alias in its place. The macros read brackets there as a
  list of keys, so the message has no `help`.
- **Providers for `cgp`'s own calls:** these components are easy to miss, since a macro makes the
  call:
  - **`ErrorRaiserWithContextComponent` and `ErrorWrapperWithContextComponent`:**
    `RaiseErrorWithoutContext` and `WrapErrorWithoutContext` serve them through the context's own
    raisers and wrappers. Each raiser and wrapper of `cgp::extra::error` and of an error backend
    does too.
  - **`LoggerWithContextComponent`:** `LogWithoutContext` serves it through the context's own
    logger.
  - **`LogFilterComponent`:** `EnableLog` keeps the calls of a level, and `IgnoreLog` removes them.
- **More:** [check-trait failure](../cgp/errors/checks/check-trait-failure.md),
  [unregistered namespace path](../cgp/errors/checks/unregistered-namespace-path.md), and
  [the missing wiring](implementation/causes/wiring.md).

### `CGP-E114`: missing dispatch entry

- **Message:** `` missing entry for `<key>` in provider `<T>` ``. For an abstract type it reads
  `` the abstract type `<assoc>` of `<Trait>` is not bound in provider `<T>` ``.
- **Means:** a table other than the context's lacks the entry: an [aggregate
  provider](../cgp/concepts/aggregate-providers.md), a table that a `->` entry forwards to, or one
  that `UseDelegate` dispatches through. A `for` loop over registered types gives that table no
  entry for a type that nothing registers. In a pipeline, the key is often the output of the stage
  before, which no later stage handles.
- **Fix:** add the entry to that table, which for an abstract type is a `type` statement. Or give
  the stage a type that the table covers.
- **More:** [check-trait failure](../cgp/errors/checks/check-trait-failure.md), and
  [the missing wiring](implementation/causes/wiring.md).

### `CGP-E115`: not a provider

- **Message:** `` `<X>` is not a provider of `<ProviderTrait>` ``.
- **Means:** an entry names a type that does not implement the component's provider trait: a
  provider of another component, a request type where a handler belongs, or a provider that serves
  the component only through an adapter or an attribute.
- **Fix:** wire a provider of that trait. These cases have a direct one, which the `help` names when
  the program confirms it:
  - **A provider of another component:** wire it under its own key.
  - **A provider that needs an adapter,** such as `WithProvider<…>`: wire the adapter around it.
  - **A type under the key of an abstract type,** as `ScalarTypeProviderComponent: f64`: write
    `type Scalar = f64;` in place of the entry and before all others, or wire `UseType<f64>`.
  - **`UseField` for a getter with several methods:** wire `UseFields`.
  - **`UseDelegate` for a component without `#[derive_delegate]`:** dispatch with `open`.
  - **`UseDispatch` or `UseDyn`:** add `#[derive_dispatch]` or `#[derive_dyn]` to the component.
- **More:** [check-trait failure](../cgp/errors/checks/check-trait-failure.md), and
  [the provider problems](implementation/causes/providers.md).

### `CGP-E116`: associated type mismatch

This is the cause behind [`CGP-E005`](#cgp-e005-abstract-type-has-the-wrong-type), in the same
words. Below the dispatch of an enum, the owner in the message is the provider or the payload that
gives the variant's type. A combinator such as `ComposeHandlers` is named as a whole, and its last
stage gives the type. Where the message names `UseDispatch`, the payload is an enum itself, and the
provider of that enum's first variant gives the type. Dispatch takes the type from the first
variant, so make every other variant give that one.

### `CGP-E117`: ordinary trait bound

- **Message:** `` the trait bound `<S: Trait>` is not satisfied ``, in the compiler's own words. An
  empty list reads `Product![]`. When rustc's headline already says this, or names what the bound
  itself needs, the tool keeps the headline without a code.
- **Means:** a provider needs a trait that is no component, and the type does not implement it.
- **Fix:** implement or derive the trait for the type, or choose another type or provider. For a
  field that `UseDyn` reads, hold a `dyn Dyn{Provider}<Context>` in it. A dyn provider does not work
  on a builder that is not finished.
- **More:** [ordinary trait bound](../cgp/errors/checks/ordinary-trait-bound.md), and
  [the unmet bounds](implementation/causes/bounds.md).

### `CGP-E118`: field already set

- **Message:** `` field `<f>` of `<T>` is already set ``.
- **Means:** a builder operation sets a field that the builder holds already, through a second
  `build_field`, merge, or builder step.
- **Fix:** remove one of the two.
- **More:** [extensible data](../cgp/errors/data/extensible-data.md), and
  [the data causes](implementation/causes/data.md).

### `CGP-E119`: fields not set

- **Message:** `` field `<f>` of `<T>` is not set ``, or
  `` fields `<f>` and `<g>` of `<T>` are not set ``.
- **Means:** an operation needs the fields, such as a finalize, a `take_field`, or a builder step
  that reads them.
- **Fix:** set the fields first, with a builder step or with `build_field`.
- **More:** [extensible data](../cgp/errors/data/extensible-data.md), and
  [the data causes](implementation/causes/data.md).

### `CGP-E120`: missing variant

- **Message:** `` missing variant `<V>` on `<T>` ``.
- **Means:** a cast goes to an enum that lacks the variant, or a value is built by a tag that the
  enum does not have.
- **Fix:** add the variant, or correct its name. The two enums of a cast need the same variant
  names.
- **More:** [extensible data](../cgp/errors/data/extensible-data.md), and
  [the data causes](implementation/causes/data.md).

### `CGP-E121`: variants not extracted

- **Message:** `` variant `<V>` of `<T>` is not extracted ``, or
  `` variants … of `<T>` are not extracted ``.
- **Means:** an extractor is finalized, or a matcher ends, while variants are left that nothing
  handles.
- **Fix:** handle each variant that the message names.
- **More:** [extensible data](../cgp/errors/data/extensible-data.md), and
  [the data causes](implementation/causes/data.md).

### `CGP-E122`: variant type mismatch

- **Message:** `` variant `<V>` on `<T>` has type `<actual>`, but `<expected>` is required ``.
- **Means:** two enums of a cast have a variant of one name with different payloads.
- **Fix:** give both variants the same payload type.
- **More:** [extensible data](../cgp/errors/data/extensible-data.md), and
  [the data causes](implementation/causes/data.md).

### `CGP-E123`: data trait not implemented

- **Message:** `` `<T>` does not implement `<Trait>` ``, with several traits in one sentence.
- **Means:** an operation needs a trait that only CGP's data derives implement.
- **Fix:** add the derives to the type, or `#[derive(CgpData)]`, which covers them. A type of
  another crate cannot get them.
- **More:** [extensible data](../cgp/errors/data/extensible-data.md), and
  [the data causes](implementation/causes/data.md).

### `CGP-E124`: variant already extracted

- **Message:** `` variant `<V>` of `<T>` is already extracted ``.
- **Means:** a second extraction asks for a variant that an earlier one has ruled out.
- **Fix:** remove the second extraction.
- **More:** [extensible data](../cgp/errors/data/extensible-data.md), and
  [the data causes](implementation/causes/data.md).

### `CGP-E125`: field not optional

- **Message:** `` field `<f>` of `<T>` is not optional ``.
- **Means:** an operation of the optional builder is called on a builder that holds its fields as
  set or unset.
- **Fix:** call `to_optional` on the builder first, with `cgp::extra::field::impls::ToOptional` in
  scope.
- **More:** [extensible data](../cgp/errors/data/extensible-data.md), and
  [the data causes](implementation/causes/data.md).

### `CGP-E126`: builder or extractor in the wrong place

- **Message:** `` an extractor of `<T>` does not implement `<Trait>` ``, or
  `` a builder of `<T>` … ``.
- **Means:** an operation for the whole struct or enum is called on a builder or an extractor of it,
  as `downcast` on what an earlier downcast left.
- **Fix:** call the operation for the partial value, as `downcast_fields` for `downcast`, or finish
  the value first.
- **More:** [extensible data](../cgp/errors/data/extensible-data.md), and
  [the data causes](implementation/causes/data.md).

### `CGP-E127`: provider for other arguments

- **Message:** `` `<P>` implements `<Trait>` only for `<A>`, not `<B>` ``, or
  `` `<P>` implements `<Trait>` only with `<Param> = <A>`, not `<Param> = <B>` ``. Several impls
  join with "or", and a generic part of an impl prints as `_`.
- **Means:** the type is a provider of the component, but for another context or another parameter.
  Examples are a provider for `Person` that is wired on `Robot`, and a pipeline stage that takes a
  `u64` after one that returns a `String`.
- **Fix:** wire a provider for these arguments, or make the provider generic over the one that
  differs.
- **More:** [check-trait failure](../cgp/errors/checks/check-trait-failure.md), and
  [the provider problems](implementation/causes/providers.md).

### `CGP-E128`: wiring without `IsProviderFor`

- **Message:** `` the wiring of `<Component>` on `<Context>` has no `IsProviderFor` impl ``.
- **Means:** the program implements `DelegateComponent` by hand. `delegate_components!` writes a
  second impl beside each entry, which every call of the component needs. A check passes without it.
- **Fix:** write the entry with `delegate_components!`.
- **More:** [unsatisfied dependency](../cgp/errors/hidden/unsatisfied-dependency.md), and
  [the provider problems](implementation/causes/providers.md).

### `CGP-E129`: unbounded type parameter

- **Message:** `` the type parameter `<T>` of `<f>` is not bounded by `<Trait>` ``.
- **Means:** a generic function calls a method of a consumer trait on a value of its type parameter.
- **Fix:** add the bound `<T>: <Trait>` to the function. Without a `help`, import the trait first,
  or write the bound into the argument's `impl Trait`.
- **More:** [unsatisfied dependency](../cgp/errors/hidden/unsatisfied-dependency.md), and
  [the unmet bounds](implementation/causes/bounds.md).

### `CGP-E130`: dispatched payload without its trait

- **Message:** `` the payload `<P>` of the variant `<V>` does not implement `<Trait>` ``, or
  `` the fieldless variant `<V>` has no payload that implements `<Trait>` ``. Several payloads read
  `` the payloads `<P>` and `<Q>` do not implement `<Trait>` ``.
- **Means:** `#[cgp_auto_dispatch]` implements the trait for an enum by calling the payload of each
  variant, so every payload has to implement it. The payload of a fieldless variant is `Nil`.
- **Fix:** implement the trait for a payload of your own. For a foreign payload or a fieldless
  variant, hold the value in a payload struct of your own, and implement the trait for that struct,
  since an impl for the foreign type or for `Nil` conflicts with the macro's. Or dispatch the enum
  with `#[derive_dispatch]`.
- **More:** [a variant that dispatch cannot serve](../cgp/errors/checks/enum-dispatch.md#under-cgp_auto_dispatch), and
  [the dispatched payloads](implementation/causes/dispatch.md).

### `CGP-E131`: copied field not `Copy`

- **Message:** `` the field `<f>` of `<T>` is read by value, and `<F>` is not `Copy` ``.
- **Means:** an `#[implicit]` argument with an owned type copies its field.
- **Fix:** borrow the field, as `name: &str` for a `String`, or clone it with
  `#[implicit(CloneField)]`, from `cgp::core::field::impls`. An argument that reads from another one
  keeps the source, as `#[implicit(CloneField in request)]`.
- **More:**
  [a field read by value](../cgp/errors/checks/check-trait-failure.md#field-read-by-value),
  and [the fields](implementation/causes/fields.md).

### `CGP-E132`: source error without an error kind

- **Message:** `` `<E>` has no error kind: it does not implement `core::error::Error` ``.
- **Means:** a provider or a function asks for the error kind of a type. Every `core::error::Error`
  type has one, and this type does not. An error raiser such as `RaiseAnyhowError` asks for the kind
  of its source, and the message names the whole source. Anywhere else, the message names the type
  that has to change, such as the error in a `Box`.
- **Fix:** implement `core::error::Error` for a type of your own. For another type that an error
  raiser takes, give it an entry of its own that formats it through `Debug` or `Display`. That needs
  `open ErrorRaiserComponent;` in place of a single entry for the whole component.
- **More:** [check-trait failure](../cgp/errors/checks/check-trait-failure.md), and
  [the source errors](implementation/causes/errors.md).

### `CGP-E133`: fields held as optional

- **Message:** `` field `<f>` of `<T>` is held as optional, but has to be unset ``, or
  `` … but has to be set ``, or
  `` fields `<f>` and `<g>` of `<T>` are held as optional, but have to be set ``.
- **Means:** an optional builder is given to an operation of the plain one. A builder step, a
  `build_field`, and a merge need the field unset. A `take_field`, a step that reads it, and
  `finalize_build` need it set.
- **Fix:** stay with the optional builder's own operations, or call the operation before
  `to_optional`.
- **More:** [extensible data](../cgp/errors/data/extensible-data.md), and
  [the data causes](implementation/causes/data.md).

### `CGP-E134`: bound of an abstract type

This is the cause behind [`CGP-E006`](#cgp-e006-abstract-type-bound-to-a-type-without-its-bound),
in the same words. That entry has the fix. In a call, and beside other causes, the headline has
the code of the trait that fails, as `[CGP-E003]`.

## Uncoded rewrites

The tool also changes messages without giving them a code. Each change has a document of its own:

- **Root causes on a kept message:** the `root cause:` note and its `help`s can stand under rustc's
  own headline ([the transformed diagnostic](implementation/typed-resolution/output.md)).
- **A lookup that also grows:** the note ``the lookup also grows at every step (`<Larger>`, …)``
  stands beside other causes
  ([lookups that never end](implementation/typed-resolution/endless-lookups.md)).
- **Traits for markers:** a note that names `IsProviderFor` or a component's marker names the
  consumer or provider trait
  ([the text rewrite](implementation/reshapes/text-rewrite.md#component-markers)).
- **A missing field in a note:** an unmet `` `HasField<Symbol!("name")>` `` reads
  `` missing field `name` on `Context` ``
  ([the post-processing](implementation/post-processing.md)).
- **Shorter paths:** module paths go, unless they tell two types apart
  ([path strips](implementation/path-strips.md)).
- **Surface syntax:** `Symbol!`, `Product!`, `Sum!`, `Struct!`, `Enum!`, and `Path!` replace their
  expansions ([resugaring](implementation/resugaring.md)).
- **Dropped suggestions:** rustc's advice to call a method as an associated function goes, and so do
  other edits that would not compile
  ([dropped suggestions](implementation/emitter/dropped-suggestions.md)).
- **A misspelled import:** the `help` for a type that `#[use_type]` misspells corrects the import
  ([undeclared requirements](implementation/reshapes/undeclared-requirements.md#misspelled-imports)).

## Maintaining this catalog

An entry is for whoever sees the code. It says what the message means and what to do, and leaves how
the tool decides to the document that it links. These rules keep the catalog and the code in step,
under the [synchronization rule](../AGENTS.md#keeping-each-section-in-step-with-its-source):

- **Quote each form of the message,** since a search for its words has to lead here.
- **Say the fix, and do not quote the `help`,** which the reader has on the screen. Say what to do
  where the report has none.
- **Number a new headline code** with the next free number of its family's block. A family whose
  block is full takes the next free block. A closed block takes none.
- **Number a new step** from `CGP-E106` to `CGP-E109`, and a new root cause with the next number
  after the last one.
- **Leave `CGP-E061` unused.** It is reserved.
- **Add the constant, the entry, and the code's line in the test**
  [`codes.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/model/cargo-cgp-wording-wiring/tests/wording_wiring/codes.rs)
  in the same change. The test checks that no two constants share a code.
