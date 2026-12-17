# Propel

Snapshot-native execution runtime and live development loop for Minecraft servers.

Propel boots a Minecraft server once, captures its full memory and disk state, and restores isolated instances in **60–90 ms** — built for plugin development, parallel CI testing, minigame instancing, and serverless hosting.

| Repository | |
|---|---|
| [propel](https://github.com/propelmc/propel) | Snapshot-native execution runtime for Minecraft servers (Rust CLI & daemon) |
| [propel-dev](https://github.com/propelmc/propel-dev) | Live development loop for Minecraft plugins on Propel — hot-patch method bodies or swap into a fresh server without kicking players |
