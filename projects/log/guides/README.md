# Guides for the logging backends

This guide is prescriptive: it says which backend to wire and how to wire it per level. It applies to
all three crates, whose design is shared and set out in [../architecture.md](../architecture.md).

- [choosing-a-backend.md](choosing-a-backend.md): `tracing`, `log`, or `slog`, the wiring forms,
  removing a level at compile time, `RECHECK`, and building a downstream project against a local
  change to `cgp`.

**Public material derived from this:** None yet.
