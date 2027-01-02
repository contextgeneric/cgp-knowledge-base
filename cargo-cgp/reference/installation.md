# Installation

`cargo-cgp` is two binaries plus an exact pinned nightly compiler, and installing it means getting
all three in place and matched. The `cargo-cgp` front-end is the cargo subcommand you invoke; the
`cargo-cgp-driver` it calls links the compiler's internals and so must be built against the nightly
pinned in the project's `rust-toolchain.toml`. This document covers the ways to install that pair
and how to keep it up to date. It is the usage-level summary for an agent; the design behind it (why
the toolchain is pinned and how the binaries stay in lockstep) is in
[Distribution](../implementation/distribution/provisioning.md).

If your goal is only to *run* the current tool (the usual case for an agent testing or demonstrating
it), you do not install a release at all: use a local checkout, as [Installing from
source](#installing-from-source) describes. The install paths below are for provisioning the tool as
a durable command; prefer the local build over a published release whenever a checkout is available,
since it reflects the current code.

## Which path to use

There are two supported ways to install, and which one fits depends on how the machine manages Rust.
Use the **cargo path** if rustup is present: you install the small front-end with cargo, then let it
provision the pinned nightly and the driver for you. Use the **Nix path** if Nix is present: a flake
builds both binaries against the pinned nightly and needs no rustup at all. A third option, building
**from source**, is for developing the tool itself or running a checkout directly.

cargo-cgp requires the pinned nightly, which `cargo cgp setup` installs (or the Nix flake builds
against), and forces it only for the check, so your own project is never asked to adopt it and keeps
whatever toolchain it already uses for its ordinary builds.

## Platforms and CGP versions

The whole tool is tested on **Linux** only. The front-end has code of its own for macOS and Windows
(the dynamic-library variable, and `update`'s Windows fallback), and its tests run on both. The
driver has not been run on either, so treat both as untested rather than unsupported.

The driver recognizes CGP's constructs by the names of the crates that define them and of the items
inside them, so it is built for the `cgp` v0.9 line, the only one that its test suite runs on. Code
on an older `cgp` compiles under the tool as it would under `cargo check`, but the rewriting of its
errors is not tested. In a trial of one mistake, a context without a field that its provider reads,
the tool named the missing field on `cgp` v0.8.0, and only the unmet `HasField` bound on v0.7.0.

## Installing with Nix

The flake at the repository root builds both binaries against the pinned nightly and wraps them so
they run without rustup, which makes it the simplest way to install the current tool. It provisions
the compiler as a build-time fact, so a machine that has only Nix (no rustup, no nightly) can run
the tool, and the project you check needs no toolchain of its own. The details of how the flake does
this are in [The Nix package](../implementation/distribution/nix-package.md).

To install the tool onto your `PATH` so `cargo cgp check` works like any other cargo subcommand:

```sh
nix profile install github:contextgeneric/cargo-cgp/v0.2.0
```

This puts both `cargo-cgp` and `cargo-cgp-driver` in your Nix profile, side by side as the front-end
requires. The `/v0.2.0` tag pins the documented release, which is the form to prefer for a
reproducible install. To run the tool once without installing it (for example in CI or to try it on
a project), run the flake's default app from the project directory instead:

```sh
cd /path/to/your/project     # a cargo package or workspace that uses `cgp`
nix run github:contextgeneric/cargo-cgp/v0.2.0 -- check
```

The `/v0.2.0` suffix pins the flake to that Git tag; drop it
(`github:contextgeneric/cargo-cgp`) to track the default branch instead.

To pin the tool in another project's own flake, add it as an input and take its `packages.default`:

```nix
inputs.cargo-cgp.url = "github:contextgeneric/cargo-cgp/v0.2.0";
# then, in a devShell or CI derivation:
#   packages = [ cargo-cgp.packages.${system}.default ];
```

## Installing with cargo

The cargo path installs the small front-end first and then provisions everything heavyweight in a
second step, so the first command is one you can type from memory with no nightly date in it.

```sh
cargo install --locked cargo-cgp   # installs the front-end; builds on Rust 1.96 or newer
cargo cgp setup                    # provisions the pinned nightly + builds the matching driver
```

`cargo install --locked cargo-cgp` builds a plain binary with no compiler linkage, so it installs under
the toolchain you already have, which must be Rust 1.96 or newer, and `--locked` keeps the dependency
versions the release was tested with. `cargo cgp setup` then needs rustup: it installs the pinned nightly
with its `rustc-dev` and `llvm-tools` components, builds `cargo-cgp-driver` against it at the front-end's
own version, and places the driver next to the front-end in `~/.cargo/bin`. The pinned toolchain is baked
into the front-end, so you never type a nightly date.

`setup` and `update` take no options. Each answers `--help` (or `-h`) with a help text of its own
rather than running, and refuses any other argument with an error naming it, since both install
things and a mistyped flag should not start an install.

You run `cargo cgp setup` once after installing, and again only when told to. A second run keeps a
driver that fits and replaces one that does not. You are told when it is needed: `cargo cgp check`
runs a fast, read-only preflight before each check and, if it finds the driver missing, the
toolchain absent, or the two out of step, stops with an error naming `cargo cgp setup` as the fix
rather than doing any slow or stateful work itself.

## Installing from source

A checkout runs on another project through its flake, or through the binaries that cargo builds.
With Nix, run the flake's default app from the other project's directory:

```sh
cd /path/to/your/project                       # a cargo package or workspace that uses `cgp`
nix run /path/to/the/local/cargo-cgp -- check
```

This builds both binaries under the pinned nightly, or takes them from the cache, and forwards
everything after `--` to the check. It works from any directory, and leaves the project's own
toolchain untouched, since the flake's wrapper sets what the next form sets by hand.

Without Nix, build both binaries in the checkout, whose `rust-toolchain.toml` selects the nightly:

```sh
git clone https://github.com/contextgeneric/cargo-cgp
cd cargo-cgp
cargo build
```

Then run the front-end from the other project's directory, pointing it at the built driver and
skipping the management preflight. Unmanaged mode also skips the toolchain forcing, so set
`RUSTUP_TOOLCHAIN` to the pinned nightly yourself, which is the `channel` in the checkout's
`rust-toolchain.toml`. Without it the project's own toolchain runs, and the driver fails to load
`librustc_driver`:

```sh
cd /path/to/your/project
RUSTUP_TOOLCHAIN=<pinned-nightly> CARGO_CGP_NO_MANAGE=1 \
  CARGO_CGP_DRIVER=/path/to/cargo-cgp/target/debug/cargo-cgp-driver \
  /path/to/cargo-cgp/target/debug/cargo-cgp check
```

[Usage](usage.md#environment-overrides) describes each of these variables.

## Uninstalling

Remove the binaries with the package manager that placed them, since there is no `cargo cgp uninstall`.

On the **Nix path**, remove the tool from your profile:

```sh
nix profile remove cargo-cgp
```

On the **cargo path**, uninstall both binaries together, since `setup` installed the driver
alongside the front-end:

```sh
cargo uninstall cargo-cgp cargo-cgp-driver
```

Neither path removes the pinned nightly toolchain that `setup` provisioned, because another tool may
still depend on that dated nightly. Remove it by hand only when nothing else needs it; its name is
the `pinned-toolchain:` line of `cargo-cgp-driver --version`:

```sh
rustup toolchain uninstall <pinned-nightly>
```

## Updating

How you update matches how you installed. On the cargo path, `cargo cgp update` upgrades the tool:

```sh
cargo cgp update
```

It reads the crates.io index for the front-end, picks the highest published version your release
channel allows, and does nothing if you already have the newest. Otherwise it reinstalls the
front-end at exactly that version, in the place of the running one, and runs the new `setup` to
bring the driver and toolchain up to match. The install builds under the toolchain of the directory
you start it in, so start it outside a project that pins a Rust older than 1.96. On Windows the
running binary is locked and cannot replace itself, so `update` prints the two commands
(`cargo install cargo-cgp --version <version> --locked --root <root>` then `cargo cgp setup`) to run
by hand from a shell where the tool is not running.

`update` serves only an install by cargo. For a front-end in a directory not named `bin`, such as a
source build's `target/debug`, and for one from Nix, it stops with an error and installs nothing. On
the Nix path, you change the version in the flake reference instead. For an installed profile,
remove the package and install it again under the new tag. For the tool as an input of another
flake, change the tag in the input's URL. `nix profile upgrade` and `nix flake update` fetch the
same reference again, so they bring a newer release only when the reference lacks a tag. A release
of the flake includes its nightly, so the new tag updates both.

## Further reading

- [Distribution](../implementation/distribution/provisioning.md): the design behind installation: why the
  toolchain is pinned, how `setup`/`update`/the preflight work, how the crates stay in lockstep,
  and the Nix packaging.
- [Usage](usage.md): how to run the tool once it is installed.
