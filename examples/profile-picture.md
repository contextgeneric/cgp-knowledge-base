# Profile picture lookup

The program fetches the profile picture of a user: a query in a database, a download from object
storage, and the decoding of an image. The database engine and the storage service vary between
applications, and the code that combines the steps does not. It fits any business operation over
several steps of infrastructure.

The contexts are **environmental contexts** and the components are **self-targeted**: `App`,
`EmbeddedApp`, and `GCloudApp` stand for applications, and fetching a picture is something that they
do. See the [modularity hierarchy](../cgp/concepts/modularity-hierarchy.md).

## The program

The repository
[`cgp-example-profile-picture`](https://github.com/contextgeneric/cgp-example-profile-picture) holds
the program, with one module for each chapter of its README, which is a tutorial. It has no binary
and no test, since a run needs a database and a storage service. Checks in the modules show which
application can do what. The modules before `cgp_fn.rs` have the same operation in plain Rust.

## What it demonstrates

1. **Steps over fields.** `get_user` and `fetch_storage_object` in
   [`cgp_fn.rs`](https://github.com/contextgeneric/cgp-example-profile-picture/blob/main/src/cgp_fn.rs)
   are async [`#[cgp_fn]`](../cgp/reference/macros/cgp_fn.md) functions that read their connections
   as [`#[implicit]`](../cgp/reference/attributes/implicit.md) arguments. `MinimalApp` has a
   database alone, so it gets the first and not the second.
2. **The operation on top.** `get_user_profile_picture` names both steps in
   [`#[uses]`](../cgp/reference/attributes/uses.md) and calls them as methods. An application that
   lacks a field of either step does not have it.
3. **Any database engine.**
   [`cgp_fn_generic.rs`](https://github.com/contextgeneric/cgp-example-profile-picture/blob/main/src/cgp_fn_generic.rs)
   takes `&Pool<Db>`, with `Db` as a parameter
   [of the impl alone](../cgp/reference/attributes/impl_generics.md). The type of the field decides
   it, so one function serves Postgres and SQLite, and no caller names the engine.
4. **A choice of storage.** A function has a single implementation. In
   [`cgp_impl.rs`](https://github.com/contextgeneric/cgp-example-profile-picture/blob/main/src/cgp_impl.rs),
   the download is a [component](../cgp/reference/macros/cgp_component.md) with a provider for S3
   and one for Google Cloud. Each reads a client of its own type from the same field name. `App` and
   `GCloudApp` differ in one entry, and the operation on top now names the component in its
   `#[uses]`.

A program that uses `App` alone instantiates only the provider for S3, since providers are generic
impls. A third service is one provider and one entry.
