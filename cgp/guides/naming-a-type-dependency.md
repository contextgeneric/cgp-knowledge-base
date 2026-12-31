# Naming a type dependency

When an implementation needs a type it does not fix, such as a database handle, a transaction, a
scalar, or an error, that type has to live somewhere, and this guide is about choosing between the
two places CGP offers instead of the one vanilla Rust offers.

The decision matters because the obvious answer is the expensive one. A generic parameter on the
trait works, and it makes every caller and every intermediate operation that never touches the type
declare it anyway and repeat its bounds. The two CGP forms both avoid that, and they differ in what
they let you *do* with the type afterwards, so picking between them is worth doing deliberately
rather than by reaching for whichever construct is already in the file.

All snippets below wire an **environmental context** (`App` stands for the application and carries
the database handle), and every component is **self-targeted**. Nothing crosses into another shape,
so the difference between the tiers is only where the type lives. The shapes themselves are the
subject of [choosing a component's shape](choosing-a-component-shape.md).

## Start by inferring the type from a field

**When the type appears only in [`#[implicit]`](../reference/attributes/implicit.md) arguments,
declare it with [`#[impl_generics]`](../reference/attributes/impl_generics.md) and let the field's
type supply it.** The parameter lands on the generated impl alone, so the trait is unparameterized
and no caller mentions it:

```rust
#[cgp_fn]
#[impl_generics(Db: Database)]
pub fn row_count(&self, #[implicit] database: &Pool<Db>) -> u64 { /* ... */ }
```

`RowCount` has no type parameter, and a context becomes eligible purely by carrying a `database`
field: an `App` holding a `Pool<Postgres>` resolves `Db = Postgres`, an embedded context holding a
`Pool<Sqlite>` resolves `Db = Sqlite`, and neither is wired for it. This is the form to reach for
first, and not only because it is shorter. It is the one a reader understands on sight (*this works
with any `database` field of a compatible type*), with no trait to declare, no wiring line, and no
associated-type syntax, which makes it the honest entry point to abstracting a type at all.
[Profile picture lookup](../../examples/profile-picture.md) works the same form against real `sqlx`
bounds.

A function that needs only some fields of the inferred type reads them with the argument as their
[source](../reference/attributes/implicit.md#sources). `#[implicit] config: &Config` followed by
`#[implicit(in config)] host: &str` works with any `config` that has a `host`, and needs no trait
for the configuration to implement.

The cost is that the type is **concealed rather than named**. It exists only where a value of it
flows through an implicit argument, so nothing else can refer to it: not a second provider, not
another component, and not the signature of this one.

## The two conditions that force a climb

**Climb to an abstract type when either of two things is true, and stay on `#[impl_generics]` when
neither is.** Both conditions are about needing to *name* the type somewhere the inferred form
cannot reach.

The first is that **the type appears in the trait's public signature**. An impl-only parameter is
not in scope in the generated trait, so a method that returns one does not compile: `fetch_row`
returning `Db::Row` fails with ``E0433: cannot find type `Db` in this scope``, pointed at the return
type. The same holds for an explicit (non-implicit) parameter. This is the condition that arrives
the moment an operation hands a value of the type back to its caller: opening a transaction,
producing a connection, returning a decoded row.

The second is that **two types have to agree**. A transaction type only means anything relative to a
database, so the operation that opens one and the operation that commits it must be talking about
the same transaction. An inferred parameter cannot express that, because each impl infers its own.

## Avoid a trait generic

**Declaring the type as a generic parameter on the trait is the form to avoid, and it is what
vanilla Rust leaves you with.** A generic on a [`#[cgp_fn]`](../reference/macros/cgp_fn.md) goes
onto the trait *and* the impl, so the type is nameable in the signature, and every operation built
on top of it inherits the parameter and its bounds:

```rust
#[cgp_fn]
pub fn begin_transaction<Db>(&self, #[implicit] database: &Pool<Db>) -> Tx<Db>
where
    Db: Database,
{ /* ... */ }

#[cgp_fn]
#[uses(BeginTransaction<Db>)]
pub fn run_unit_of_work<Db>(&self) -> u64
where
    Db: Database,
{ /* ... */ }
```

`run_unit_of_work` never mentions a database, yet it declares `Db`, repeats `Db: Database`, and
passes the parameter on to anything that calls it. That propagation is the whole cost, and it
compounds: a second such type doubles it, and a bound relating the two has to be restated at every
layer in between.

There is a subtler defect than the verbosity. `<Db>` on the trait says the *caller* chooses the
database type, when the application is what determines it. The signature misplaces the decision,
which is why no amount of tidying makes this form right.

## Climb to an abstract type

**Declare the type as an [abstract type](../concepts/abstract-types.md) with
[`#[cgp_type]`](../reference/macros/cgp_type.md), import it with
[`#[use_type]`](../reference/attributes/use_type.md), and let the context supply it by wiring.** The
type is then nameable everywhere *and* threaded nowhere, because it is determined by the context
rather than passed by a caller:

```rust
#[cgp_type]
pub trait HasDbType {
    type Db: Database;
}

#[cgp_type]
pub trait HasTransactionType {
    type Transaction;
}

#[cgp_component(TransactionStarter)]
#[use_type(HasTransactionType.Transaction, HasErrorType.Error)]
pub trait CanBeginTransaction {
    fn begin_transaction(&self) -> Result<Transaction, Error>;
}

#[cgp_component(TransactionCommitter)]
#[use_type(HasTransactionType.Transaction, HasErrorType.Error)]
pub trait CanCommitTransaction {
    fn commit_transaction(&self, transaction: Transaction) -> Result<(), Error>;
}
```

A bound intrinsic to the type moves onto its declaration once, as `type Db: Database`, instead of
being restated in every provider's `where` clause. It is checked against the concrete type wherever
the context is required to have the abstract type, including at a `check_components!` block for the
component. A bound *relating* two abstract types stays where it belongs, on the provider that
depends on the relationship, written over both bare aliases:

```rust
#[cgp_impl(new BeginPooledTransaction)]
#[use_type(HasDbType.Db, HasTransactionType.Transaction, HasErrorType.Error)]
impl TransactionStarter
where
    Transaction: CanBeginFrom<Db>,
{
    fn begin_transaction(&self, #[implicit] database: &Pool<Db>) -> Result<Transaction, Error> {
        Ok(Transaction::begin_from(database))
    }
}
```

The provider names both abstract types, reads the pool from a field whose type is expressed in terms
of one of them, and stays generic over every context. Two payoffs follow from the same wiring. Every
trait that mentions `Transaction` means the context's `Transaction`, so the starter and the
committer agree with nothing to coordinate. That is the type-level counterpart of the way a shared
[`HasErrorType`](../reference/components/has_error_type.md) makes every fallible provider agree on
one error. And the intermediate operation that composes them names neither type:

```rust
#[cgp_fn]
#[uses(CanBeginTransaction, CanCommitTransaction)]
#[use_type(HasErrorType.Error)]
pub fn run_unit_of_work(&self) -> Result<(), Error> {
    let transaction = self.begin_transaction()?;
    self.commit_transaction(transaction)?;
    Ok(())
}
```

Compare that with the `run_unit_of_work<Db>` above. The body is the same, the signature carries
nothing, and adding a third abstract type to the providers beneath it would leave this function
untouched, where adding a third generic parameter would change its signature and every caller's.

The context supplies both types and the handle, in one table:

```rust
#[derive(HasField)]
pub struct App {
    pub database: Pool<Postgres>,
}

delegate_components! {
    App {
        type error_type_provider::Error = String;
        type db_type_provider::Db = Postgres;
        type transaction_type_provider::Transaction = Tx<Postgres>;

        TransactionStarterComponent: BeginPooledTransaction,
        TransactionCommitterComponent: CommitPooledTransaction,
    }
}
```

Each `type` statement names the [short name of a
key](../reference/macros/cgp_type.md#the-key-and-its-short-name) through its module, because the
snippets of this guide share one module. A context in a module of its own imports the names, and
writes `type Db = Postgres;`.

The wiring is also where the inferred form's last piece of slack disappears. Because the provider's
implicit argument is typed `&Pool<Db>`, the field it requires is one holding a pool for the
context's *wired* `Db`, so a context that wires `Db` to one engine while carrying a pool for another
fails its [check](../reference/macros/check_components.md) with `E0271`, reported on the check entry
and naming both types. Under `#[impl_generics]` the two could never disagree, because there was only
ever one of them; here the agreement is stated and verified rather than assumed.

## Concrete types that hold abstract types

Once a type is abstract, a concrete type that holds it, such as a `Payment` with a `Db` handle and a
`Transaction`, has the same question to answer: a struct with a generic parameter per abstract type
makes every user name them, and a struct over the context makes its derives demand the context's own
`Clone` and `Debug`. [`#[cgp_module]`](../reference/macros/cgp_module.md) answers it: a struct
inside the module that names `Db` is emitted over the abstract types it mentions, with an alias over
the context, `Payment<App>`, and becomes an associated type of the module's trait. The derives then
bound the abstract types, so they work for any context whose database and transaction types support
them, and code outside imports the type through the trait with `#[use_type]`, opaque or
[open](importing-abstract-types.md#import-a-module-type-plain-or-open).

Keep a module's types and the functions that build and read them in a module of their own when other
code imports the types: a consumer that imports a module type bounds the module's trait, and with it
every dependency of the module's functions.

## Pitfalls

These details are easy to get wrong.

**The wiring key comes from the associated type, not the trait.** `#[cgp_type]` keys the generated
names off the associated type, so `type Db` yields `DbTypeProviderComponent` and
`type Transaction` yields `TransactionTypeProviderComponent`, not `HasDbTypeComponent`. The short
names are `db_type_provider::Db` and `transaction_type_provider::Transaction`.

**One word on both sides binds the key.** With the short name in scope,
`type Transaction = Transaction;` binds the abstract type to its own key, although a struct of
that name was meant. Name the struct by its path, as `type Transaction = model::Transaction;`.

**The key of the error type is not in the prelude.** Import `error_type_provider::Error` or
`ErrorTypeProviderComponent` from `cgp::core::error`, along with any [error
provider](../reference/providers/error_providers.md) the context wires.

**An alias standing alone as an expression is not the abstract type.** `#[use_type]` substitutes the
alias in every type position (signatures, `where` predicates, `let` annotations) and as the
qualifier of an expression path, so `Transaction::begin_from(pool)` resolves. What it deliberately
leaves alone is a bare, single-segment alias in expression position, because that names a *value*
and an abstract type can never be one. So a unit struct that shares its name with the alias is what
the body constructs while the signature still names the abstract type, and the provider fails with
`E0308` until it pins the type to that struct with
`#[use_type(HasTransactionType.{Transaction = Transaction})]`. The pin makes the signature mean the
struct too, which compiles and is almost never what you want, so name them apart.

**An alias in two other places keeps its bare name.** Both fail with an `E0433`, "cannot find type",
although the import stands above. The [table of
positions](../reference/attributes/use_type.md#what-is-rewritten) has every case:

- **In the body of a macro call,** as `vec![Scalar::default()]` or `format!("{}", A::default())`.
  Compute the value outside the call, as `let zero = Scalar::default();`.
- **As the qualifier of a type,** as `Pool::Conn` in a signature. Name the trait of the inner type,
  as `<Pool as IsPool>::Conn`.

## Related guides

- [Choosing a component's shape](choosing-a-component-shape.md): the decision that comes first (what
  goes in `Self`, and whether the component targets `Self` or a parameter).
- [Importing abstract types](importing-abstract-types.md): the `#[use_type]` forms to use once you
  have decided a type should be abstract, including the `in Context`, equality, and open forms.
- [Reading context fields](reading-context-fields.md): the value-level counterpart, where the same
  reasoning picks `#[implicit]` over a getter trait.
- [Declaring a provider's dependencies](declaring-dependencies.md): where a bound belongs once the
  type it constrains has a home.
- [Impl-side dependencies](../concepts/impl-side-dependencies.md): the mechanism behind all three
  levels: a requirement carried on the impl rather than the interface, so it never reaches a caller.
- [Guides summary](README.md#summary): the cheat-sheet across all the guides.
