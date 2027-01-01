# Organizing wiring with namespaces and prefixes

A wiring table that has grown too long to read can be shortened in steps: give the components paths,
forward whole paths to bundles, and move shared entries into a namespace. Take only the steps that
the application needs:

| Situation | Step |
| --- | --- |
| A table has so many components that a reader needs groups | [path prefixes](#path-prefixes) |
| Contexts share their abstract types | [a prefix for the types](#sharing-abstract-types-under-a-prefix) |
| Contexts combine whole groups of providers, such as one core with production or test extras | [bundles behind a path](#forwarding-a-path-to-a-bundle) |
| Two or more contexts share most of their wiring | [a namespace](#a-namespace-for-shared-wiring) |
| A provider should carry its own wiring, in an application of one crate | [`#[default_impl]`](#registering-a-provider-with-default_impl) |
| One concern, such as the API of a service, is shared apart from the rest | [a table with a loop](#a-separate-table-with-a-loop) |
| Several providers serve one component, each for some of its types | [one table of paths](#many-providers-for-one-component) |

The steps are shown on one application. How a lookup goes through a namespace is in
[the concept](../concepts/namespaces.md).

## The starting table

A small money-transfer service has an authentication layer, a finance layer, error mapping, and an
API. Its context `MockApp` keeps the data in memory. Written entry by entry, the wiring mixes all of
them:

```rust
delegate_components! {
    MockApp {
        open {
            HttpErrorRaiserComponent,
            ApiHandlerComponent,
        };

        type Error = AppError;
        type [UserId, Password, HashedPassword] = String;
        type Quantity = u64;
        type Currency = DemoCurrency;

        @HttpErrorRaiserComponent.<Code> Code.String:
            DisplayHttpError,

        [
            PasswordCheckerComponent,
            UserHashedPasswordQuerierComponent,
            UserBalanceQuerierComponent,
        ]:
            UseMockedApp,
        MoneyTransferrerComponent:
            NoTransferToSelf<UseMockedApp>,

        @ApiHandlerComponent.QueryBalanceApi:
            HandleFromRequest<
                AxumQueryBalanceRequest,
                ResponseToJson<UseBasicAuth<HandleQueryBalance<QueryBalanceRequest>>>,
            >,
        @ApiHandlerComponent.TransferApi:
            HandleFromRequest<
                AxumTransferRequest,
                UseBasicAuth<HandleTransfer<TransferRequest>>,
            >,
    }
}
```

The names on the left of the `type` statements, such as `UserId`, are the [short names of the
keys](../reference/macros/cgp_type.md#the-key-and-its-short-name), imported from their modules.

Every entry is needed. But a reader cannot see which entries belong together, and a second context
would copy the block.

## Path prefixes

Give each component a path with [`#[prefix]`](../reference/attributes/prefix.md) on its trait, so
that related components stand together. Register into
[`DefaultNamespace`](../reference/traits/default_namespace.md), which every context can join:

```rust
#[cgp_type]
#[prefix(@app.auth.types in DefaultNamespace)]
pub trait HasUserIdType {
    type UserId: Display;
}

#[cgp_component(PasswordChecker)]
#[prefix(@app.auth in DefaultNamespace)]
#[use_type(HasPasswordType.Password, HasHashedPasswordType.HashedPassword)]
pub trait CanCheckPassword {
    fn check_password(password: &Password, hashed_password: &HashedPassword) -> bool;
}
```

With the finance components under `@app.finance` and `@app.finance.types`, and the others under
`@app.error` and `@app.api`, the wiring reads like a directory tree. A prefix works in any crate,
since the component's crate writes it.

**Choose a prefix by what may be wired apart, and not by today's providers.** Code in other crates
writes the path, so it is expensive to change later. The abstract types have a path of their own
here, although the mock could wire them beside the logic. A production context will take its
password logic from a database, and keep `String` for the types. It can then point
`@app.auth` and `@app.auth.types` at different providers.

### Forwarding a path to a bundle

One entry can hand a whole path to an [aggregate provider](../concepts/aggregate-providers.md),
which is how a prefix makes a table shorter. The
[social media app](../../examples/social-media-app.md) has its components under `@app.core.user`,
`@app.core.post`, and `@app.extra.content_filter`:

```rust
delegate_components! {
    new PostgresCoreComponents {
        namespace DefaultNamespace;

        @app.core.user: PostgresUserComponents,
        @app.core.post: PostgresPostComponents,
    }
}

delegate_components! {
    ProductionApp {
        namespace DefaultNamespace;

        @app.core: PostgresCoreComponents,
        @app.extra: ProductionExtraComponents,
    }
}
```

Two contexts that differ only in their extras then differ in one line.

A bundle whose keys are paths needs the `namespace` line, as `PostgresCoreComponents` has it. One
whose keys are component names, such as `PostgresUserComponents`, does not.
[Aggregate providers behind namespace paths](../concepts/aggregate-providers.md#aggregate-providers-behind-namespace-paths)
has the reason, and the error without the line.

### Sharing abstract types under a prefix

To share abstract types between contexts, register them under a common prefix, bind them in one
bundle, and forward the prefix to the bundle:

```rust
#[cgp_type]
#[prefix(@app.types in DefaultNamespace)]
pub trait HasUserIdType {
    type UserId;
}

#[cgp_type]
#[prefix(@app.types in DefaultNamespace)]
pub trait HasQuantityType {
    type Quantity;
}

delegate_components! {
    new AppTypes {
        type user_id_type_provider::UserId = String;
        type quantity_type_provider::Quantity = u64;
    }
}

delegate_components! {
    App {
        namespace DefaultNamespace;

        @app.types: AppTypes,
    }
}
```

Each context has one entry for all the types. A new type under the prefix needs only a statement in
`AppTypes`, and the contexts stay as they are. The entry also covers longer prefixes, such as
`@app.types.finance`. The bundle does not need a `namespace` line, since its keys are component
names.

**A context cannot replace a single type of the bundle.** Its own statement, as
`type @app.types.Quantity = u32;`, conflicts with the entry for the prefix (`E0119`). Give a longer
prefix, as `@app.types.finance`, to types that contexts choose separately. Each context then
forwards the longer prefixes that it shares, and binds the other types itself.

These types need more than the entry for the prefix:

- **The error type** stands under CGP's own prefix, `@cgp.core.error`, so the entry for `@app.types`
  leaves it out. Bind it in the bundle as `type error_type_provider::Error = AppError;`, and forward
  its key alone, as `@cgp.core.error.ErrorTypeProviderComponent: AppTypes`. An entry for the whole
  of `@cgp.core.error` would also forward the raisers and wrappers.
- **Types under several prefixes,** as `@app.auth.types` and `@app.finance.types` in the service
  above, take one entry with a group: `@app.{auth.types, finance.types}: AppTypes`.
- **A type with a parameter** that the bundle binds for each argument needs an `open` statement in
  the bundle. The context does not change.

Check the types on a context that forwards the prefix, with `check_components!`. The bundle compiles
by itself when a type misses its bound, and when it leaves a type out.

## A namespace for shared wiring

Move the entries that several contexts share into a namespace with
[`cgp_namespace!`](../reference/macros/cgp_namespace.md). Let it inherit `DefaultNamespace`, which
has the prefixes:

```rust
cgp_namespace! {
    new MockNamespace: DefaultNamespace {
        type @cgp.core.error.Error = AppError;
        type @app.auth.types.{UserId, Password, HashedPassword} = String;
        type @app.finance.types.Quantity = u64;
        type @app.finance.types.Currency = DemoCurrency;

        @app.error.HttpErrorRaiserComponent.<Code> Code.String:
            DisplayHttpError,
    }
}
```

The keys and values are those of `delegate_components!`, groups and generic segments included. A
context takes all entries with one line, `namespace MockNamespace;`.

**Bind only what every joining context agrees on,** because
[a binding is final](../concepts/namespaces.md#bindings-are-final). `MockNamespace` leaves out
`@app.finance.MoneyTransferrerComponent`, so that each context decides whether to guard transfers.

**Keep the prefixes and the providers in different namespaces.** The prefixes describe the structure
of the application, and belong in a base such as `DefaultNamespace`. The providers describe one
configuration, and belong in a namespace that inherits the base. With both in one namespace, a
production configuration could not take the prefixes without the mock's providers.

### Registering a provider with `#[default_impl]`

A provider can add itself to the namespace with
[`#[default_impl]`](../reference/attributes/default_impl.md), so that its wiring stands beside its
code:

```rust
#[cgp_impl(UseMockedApp)]
#[default_impl(@app.auth.UserHashedPasswordQuerierComponent in MockNamespace)]
#[use_type(HasUserIdType.UserId, HasHashedPasswordType.HashedPassword, HasErrorType.Error)]
impl UserHashedPasswordQuerier
where
    UserId: Ord,
    HashedPassword: Clone,
{
    async fn query_user_hashed_password(
        &self,
        user_id: &UserId,
        #[implicit] user_passwords: &BTreeMap<UserId, HashedPassword>,
    ) -> Result<Option<HashedPassword>, Error> {
        let hashed_password = user_passwords.get(user_id).cloned();

        Ok(hashed_password)
    }
}
```

The other providers of the mock register in the same way. The entries in the body of `MockNamespace`
cannot. The `type` statements use `UseType`, which comes from CGP, so the application does not have
a provider block for them. `DisplayHttpError` is generic over the detail, which the key `String`
does not name, and a registration [has to name every
parameter](../reference/attributes/default_impl.md#known-limitations).

### Limitations of `#[default_impl]`

`#[default_impl]` suits an application of one crate, whose author adds wiring step by step. It ties
the wiring to a crate in two ways:

- **At a path, the provider has to be in the namespace's crate.** Another crate gets `E0210`, the
  [orphan-rule violation](../errors/wiring/orphan-rule.md). Dividing the application into more
  crates therefore pulls the providers and the namespace back together.
- **The choice is final** for every namespace that inherits this one.

When the application outgrows one crate, move these entries into the body of a namespace. A
namespace can bind the providers of any crate that it depends on.

## A separate table with a loop

Put a concern that varies apart from the backend into a table of its own. The API handlers describe
what the service offers, whichever backend it has:

```rust
cgp_namespace! {
    new DefaultApiHandlers {
        QueryBalanceApi:
            HandleFromRequest<
                AxumQueryBalanceRequest,
                ResponseToJson<UseBasicAuth<HandleQueryBalance<QueryBalanceRequest>>>,
            >,
        TransferApi:
            HandleFromRequest<
                AxumTransferRequest,
                UseBasicAuth<HandleTransfer<TransferRequest>>,
            >,
    }
}
```

A context joins only one namespace, and reads other tables with a `for` loop. The complete wiring of
`MockApp` is then:

```rust
delegate_components! {
    MockApp {
        namespace MockNamespace;

        for <Key, Value> in DefaultApiHandlers {
            @app.api.ApiHandlerComponent.Key: Value,
        }

        @app.finance.MoneyTransferrerComponent:
            NoTransferToSelf<UseMockedApp>,
    }
}
```

Each statement is now a decision: the backend, the API, and a guard that rejects a transfer to the
same account.

**Write the loop's key inside a path.** A bare `Key: Value` conflicts with the `namespace` line,
since [both cover every key](../errors/wiring/namespace-forwarding-conflict.md).

## Many providers for one component

When several providers serve one component, each for some of its types, address every entry by its
full path. The entries for all providers then stand in one table, where the legacy
[`UseDelegate`](../reference/providers/use_delegate.md) form nests a table for each. A handler
component that dispatches on a code shows it:

```rust
cgp_namespace! {
    new AppNamespace: DefaultNamespace {
        @cgp.extra.handler.HandlerComponent.[
            BytesToString,
            <T> ConvertTo<T>,
            <Handlers> Pipe<Handlers>,
        ]:
            BaseHandlerProvider,

        @cgp.extra.handler.HandlerComponent.[
            <Path, Args> ReadFile<Path, Args>,
            StreamToBytes,
        ]:
            FileHandlerProvider,
    }
}
```

The providers may come from different crates, but the entries stand in the crate of the namespace. A
crate that adds codes of its own defines a namespace that inherits `AppNamespace`, and binds the
paths of its codes there. The new entries do not conflict, since `AppNamespace` does not bind these
paths.

When one provider serves many components, nest the groups instead. One entry then covers all of
them:

```rust
@app.{
    core.{
        HttpMethodTypeProviderComponent,
        UrlTypeProviderComponent,
        MethodArgExtractorComponent.[GetMethod, PostMethod],
    },
    reqwest.RequestBuilderUpdaterComponent.[
        <Args> WithHeaders<Args>,
        <Key, Value> Header<Key, Value>,
    ],
}:
    ReqwestProvider,
```

Written out, this is six entries.
