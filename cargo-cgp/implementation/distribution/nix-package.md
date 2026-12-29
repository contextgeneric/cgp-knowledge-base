# The Nix package

A [`flake.nix`](https://github.com/contextgeneric/cargo-cgp/blob/main/flake.nix) packages
`cargo-cgp` for a machine without rustup, which [the rustup-based flow](provisioning.md) cannot
serve, and for a user who prefers Nix. Nix builds both binaries under the pinned nightly, and the
front-end runs in [unmanaged mode](provisioning.md#escape-hatches-for-local-development).
Provisioning becomes a build-time fact, and a user upgrades by updating the flake input.

## Design points

- **The toolchain cannot drift.** `rust-overlay` reads the same `rust-toolchain.toml` as the build
  scripts, so the driver embeds the compiler whose sysroot it is later handed.
- **The version cannot drift either.** The flake reads the package's version from the workspace's
  `Cargo.toml`.
- **Two wrappers replace what rustup would arrange:** the front-end's selects unmanaged mode and the
  toolchain, and the driver's finds `librustc_driver`, so it also loads when run directly.
- **The source input is narrowed** to what the build reads, so editing a fixture or a document keeps
  the built binaries cached. A file the build starts reading must be added to that list.
- **A Git dependency needs a hash.** `Cargo.lock` names the revisions of `cgp` and of `cgp-crates`,
  which holds the front-end's error backend, but no hash of their sources. So the flake gives one
  for each source under `outputHashes`, which covers every crate of that source. When a revision
  changes, `nix build` fails and prints the new hash.
- **No test builds the flake,** because the package build runs no tests, and the UI suite needs a
  sibling `cgp` checkout that a sandboxed build lacks. So run `nix build`, which builds and wraps
  both binaries, and `nix flake check`, which evaluates the outputs, after a change of the flake,
  the manifests, or the lockfile. A nightly bump needs [one more
  step](pinned-nightly-bump.md#updating-the-nix-packages-for-a-new-nightly).

## A library collision the front-end wrapper prevents

The front-end wrapper also prefixes the toolchain's `lib` on the dynamic-library path, and removing
it breaks only some projects. `cargo cgp check` enters through rustup's `cargo` shim, which puts the
project's active toolchain first on the loader path. A rustc shared library such as
`libLLVM.so.<n>-rust-<version>` is named for its Rust version, not by hash, so this is harmless
until the two versions match. Then the Nix `rustc` loads rustup's copy, which wants a system library
that the Nix loader cannot find, and exits 127 before printing a sysroot. So the failure appears
only in a project tracking the same Rust version as the pin. A rustup-managed install is immune,
since its probe runs through `rustup run`.
