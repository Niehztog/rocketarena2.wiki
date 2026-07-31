# Building & Running This Project

## What you need

- A C compiler for the native Linux build (`gcc`)
- MinGW cross-compilers for the Windows builds (`i686-w64-mingw32-gcc`,
  `x86_64-w64-mingw32-gcc`)
- `make`

Nothing here needs the original 1999-era Windows toolchain — that only matters for the separate,
much deeper verification work described in [Methodology](Methodology) and
[ASM Matching Audit](ASM-Matching-Audit). Building and running the mod itself just needs an
ordinary modern compiler.

## Build targets

| Command | Produces |
|---|---|
| `make build_debug` | Native Linux, debug — `debug/gamex86.so` |
| `make build_release` | Native Linux, release — `release/gamex86.so` |
| `make build_win32_debug` | MinGW 32-bit, debug — `debug-win32/gamex86.dll` |
| `make build_win32_release` | MinGW 32-bit, release — `release-win32/gamex86.dll` |
| `make build_win64_debug` | MinGW 64-bit, debug — `debug-win64/gamex64.dll` |
| `make build_win64_release` | MinGW 64-bit, release — `release-win64/gamex64.dll` |

`make all` builds every native and Windows configuration together; `make windows` builds just
the four Windows configurations; `make clean` removes all build output.

Both DLL builds export exactly one symbol, `GetGameAPI` — the same single entry point the real
original game DLL exported, and the standard convention every Quake 2 mod DLL follows.

## Worth knowing

The native Linux build targets the host machine's own word size (64-bit, on most systems today)
rather than the period-correct 32-bit the real original binaries were built as, since a 32-bit
toolchain isn't always available. A build-time override (`M32=-m32`) exists for anyone who has
one installed.

## Running it

Drop the built `game*.so`/`.dll` into a Quake 2 installation's `arena/` mod directory, alongside
the original game files — the `.pak` archives, maps, `arena.cfg`, and `server.cfg`. See
[Overview](Overview) for where to find the original client/server files, and
[Configuration & Command Reference](Configuration-and-Command-Reference) for what those config
files control.

This hasn't been tested end-to-end against a live, running server session — verification stops
at "builds cleanly, exports the right entry point, and matches the real binary function-for-
function" (see [ASM Matching Audit](ASM-Matching-Audit)). Actually playing a full game session
on it is the one thing left unverified.
