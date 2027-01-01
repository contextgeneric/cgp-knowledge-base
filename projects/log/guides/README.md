# Guides for the logging backends

This guide is prescriptive: it says which backend to wire, how to wire it by path or by key, and how
to remove a level. It applies to all three crates, whose design is shared and set out in
[../architecture.md](../architecture.md).

- [choosing-a-backend.md](choosing-a-backend.md): `tracing`, `log`, or `slog`, the wiring forms,
  removing a level, `RECHECK`, testing the log under `tracing`, and building a downstream project
  against a local change to `cgp`.

**Public material derived from this:** the page on the logging backends of the [`cgp-crates` project
section](../../../website/projects/cgp-crates.md).
