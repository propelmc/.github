# Propel

**Instant, snapshot-native Minecraft servers** for live plugin development, CI testing, bug repros, and coding agents.

Propel boots a Minecraft server once, snapshots its full memory and disk state, and restores isolated instances in **~60–90 ms**. One unified `propel` CLI manages Propel's modules and the shared runtime underneath.

| Repository | |
|---|---|
| **[propel](https://github.com/propelmc/propel)** | Unified `propel` (`ppl`) CLI, installers, and GitHub Action (`uses: propelmc/propel@v0.1.0`) — start here |
| **[propel-dev](https://github.com/propelmc/propel-dev)** | Interactive live plugin development loop (`propel dev`) — hot-patch method bodies or swap into a fresh server without kicking players |
| **[propel-box](https://github.com/propelmc/propel-box)** | Disposable, scriptable Minecraft servers (`propel run` / `propel box`) for CI, bug repros, and coding agents |
| **[engine](https://github.com/propelmc/engine)** | Snapshot-native Firecracker microVM / gVisor execution runtime and `/v1` HTTP API (`propel-engine`, managed automatically by `propel`) |
