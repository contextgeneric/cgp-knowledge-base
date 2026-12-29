# Social media app

The program is the backend of a small service for users and posts, wired in four stages. Finer
components first make the table of the application longer, and grouping then makes it short. It fits
an application whose components no longer fit one flat table.

The contexts are **environmental contexts** and every component is **self-targeted**:
`ProductionApp` stands for the running service, and creating a user is something that it does. See
the [modularity hierarchy](../cgp/concepts/modularity-hierarchy.md).

## The program

The crate [`web-app`](https://github.com/contextgeneric/cgp-examples/tree/main/web-app) holds the
program, on `cgp` 0.8.0. Every provider body is `todo!()`, because the wiring is the subject, so the
crate compiles and does nothing. [Its section](../projects/cgp-examples/web-app/README.md) documents
each stage.

## What it demonstrates

1. **One manager for each domain.** In
   [`coarse_grained.rs`](https://github.com/contextgeneric/cgp-examples/blob/main/web-app/src/coarse_grained.rs),
   `CanManageUser` has all operations on users. Only `create_user` checks for censored names, and
   yet the whole provider depends on the censor.
2. **One trait for each operation.**
   [`fine_grained.rs`](https://github.com/contextgeneric/cgp-examples/blob/main/web-app/src/fine_grained.rs)
   splits both managers, so each provider has the dependencies of its one method. Code that reads
   posts can be given the getter, and not the operation that deletes them. The price is a table of
   nine components. [Sizing a component](../cgp/guides/sizing-a-component.md) has the general form
   of this choice.
3. **The check as a wrapper.** `FilterCensoredUsername` is a
   [higher-order provider](../cgp/concepts/higher-order-providers.md) around any provider that
   creates users. The database provider no longer knows of the check, and another database would get
   it by its wiring.
4. **Bundles.** [Aggregate providers](../cgp/concepts/aggregate-providers.md) hold the entries for
   users, posts, and content filters. The application still has to list every component, to send it
   to its bundle.
5. **Namespaces.** In
   [`namespace.rs`](https://github.com/contextgeneric/cgp-examples/blob/main/web-app/src/namespace.rs),
   each component has a path by [`#[prefix]`](../cgp/reference/attributes/prefix.md), and one entry
   forwards everything below a path. A new operation on users changes the bundle, and not the
   application. The paths nest, so `@app.core` takes users and posts together. `TestApp` shares that
   entry with `ProductionApp`, and differs in `@app.extra` alone.
   [Namespaces and prefixes](../cgp/guides/namespaces-and-prefixes.md) teaches the form.
6. **Defaults.**
   [`default_impls.rs`](https://github.com/contextgeneric/cgp-examples/blob/main/web-app/src/default_impls.rs)
   has a namespace of its own, into which providers
   [register themselves](../cgp/reference/attributes/default_impl.md).
