To aid in testing and development, we want a REPL environment that is easy to setup and allows us to run quick, interactive tests with `tigerbeetle-hs`. Something as simple as a `screen` session configured with:
```
+----------------+-------------------+
| Tigerbeetle    | GHCI REPL         |
| Server         | w tigerbeetle-hs  |
| Logs           | pre-loaded        |
|                |                   |
|                |                   |
|                |                   |
|                |                   |
|                |                   |
|                |                   |
+----------------+-------------------+
```
It should attach to a running Tigerbeetle instance in the nix environment, if it was started manually, or else start it.