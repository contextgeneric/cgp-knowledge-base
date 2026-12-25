# Bumping the pinned nightly

The bump itself is a one-line edit to the `channel` in
[`rust-toolchain.toml`](https://github.com/contextgeneric/cargo-cgp/blob/main/rust-toolchain.toml),
the single source of truth. Everything else derives from that file, but a new compiler forces
follow-ups in the same change.

## What derives from the pin

The build scripts of `cargo-cgp-front-end` and of the driver bake the channel into
`PINNED_TOOLCHAIN`, the driver records the compiler that actually built it, and the Nix flake reads
the same file. A test fails when the constant drifts from the file.

One detail is easy to break. Each build script reads the pin from a copy in its own crate, never
through a workspace-relative path, because `cargo install` builds from a package tarball with no
workspace above it. The copy is `pinned-toolchain.toml`, a symlink to the workspace file that cargo
packages as a regular file. It is not named `rust-toolchain.toml`, because docs.rs deletes a crate's
`rust-toolchain.toml` before building it. Rustup reads only a file of that name or
`rust-toolchain`, so the copy selects no toolchain either.

## What a bump must do by hand

- **Fix the crates that link the compiler against `rustc_private` changes:** the driver, and those
  under `crates/rustc/` and `crates/emitter/`. That API shifts between nightlies, which is why the
  pin is an exact date ([The driver](../driver/program.md#accessing-the-rust-compiler-api)).
- **Re-bless the UI snapshots and review the diffs,** since a new rustc can reword a diagnostic or
  move a span ([Running and blessing](../testing/fixtures.md#running-and-blessing)).
- **Compare each phrasing that the tool matches with the new compiler's,**
  [as below](#finding-the-matches-of-rustcs-phrasings).
- **Run the suite under threads,** with `--threads default --iterations 3` and `--threads 8`, since
  a new rustc can change how its front end splits work between threads, and with it the order
  diagnostics arrive in ([parallel runs](../testing/harness.md#parallel-runs)).
- **Refresh the flake,** as below.

A released tool reaches users through `setup` and `update`, which install whatever nightly the
release pins.

## Finding the matches of rustc's phrasings

The tool recognizes some errors by rustc's wording, so a reworded message can turn off a rewrite
without a compile error. The unit test of a match does not show it, because the test holds the old
wording too. A changed snapshot does, where a fixture reaches the match.

Each function whose only work is to recognize rustc's wording, or to read a name out of it, takes
the `text` and has a name that ends in `_text`. This search, from the root of the `cargo-cgp`
checkout, lists them:

```sh
git grep -nE 'fn \w+_text\(text: &str' -- 'crates/*.rs' ':!*/tests/*'
```

A few crates match a wording inside a larger function or under another name, so read these as well:

- **`cargo-cgp-missing-field`:** the clause on an unmet `HasField` bound, and the lines that list
  similar impls.
- **`cargo-cgp-rewrite`:** the "required for" note, and the headline on a trait bound that is not
  satisfied.
- **`cargo-cgp-candidate-list`:** the heading of the list of a trait's implementors, and the indent
  of its lines.
- **`cargo-cgp-explain-footer`:** the codes in the two footer lines.
- **`cargo-cgp-emitter`:** the panic of the standard library on a closed stdout, in
  `is_closed_stdout_panic`. The driver's test on a closed pipe does not reach this panic, since
  rustc's own print fails first.

**A match of a name alone does not depend on rustc's wording.** Several places look in a message for
a name that CGP or one of its macros writes, such as `conflict_trait_of` for the trait of a
conflict. They hold as long as rustc prints the name, and some of them the bound around it, as in
`Provider: IsProviderFor<…>`. The search lists one of them, `mentions_wiring_text`. It also lists
`is_rejected_variant_text`, whose text comes from `#[derive(CgpData)]` and changes with `cgp`.

## Updating the Nix packages for a new nightly

`rust-overlay` knows only the nightlies its locked revision carries, so a newer date fails to find
its manifest. Run `nix flake update rust-overlay` after the edit, commit `flake.lock` in the same
change, and confirm with `nix build` and `nix flake check`.

## Tests

- [`front_end/preflight.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-front-end/tests/front_end/preflight.rs):
  the constant matches the file.
- The [UI snapshot suite](../testing/fixtures.md): fails on any diagnostic a new compiler words differently.

## Source

- [`rust-toolchain.toml`](https://github.com/contextgeneric/cargo-cgp/blob/main/rust-toolchain.toml):
  the pin.
- [`crates/cargo-cgp-front-end/build.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-front-end/build.rs)
  and
  [`crates/cargo-cgp-driver/build.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/build.rs):
  read it.
