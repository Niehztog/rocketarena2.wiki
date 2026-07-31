# History

## Rocket Arena 2, 1998–1999

Rocket Arena 2 went through a private beta, then a series of public releases, from 1998 through
its final version, 2.50 (client) / 2.250 (server), in October 1999:

| Version | Milestone |
|---|---|
| 2.09 | First public beta, one converted map |
| 2.10 | Private beta, one map |
| 2.11 | First full public release, 8 maps / 46 arenas |
| 2.20 | Second public release, 17 maps / 99 arenas |
| 2.50 | Third public release, 28 maps / 172 arenas |

Later 2.x point releases (2.096 onward) added the arena.cfg configuration system, a voting
system for in-arena settings changes, pickup-team play, per-arena talk commands, centralized
stats, competition mode, and — right at the end, in 2.250 — damage-based scoring and a
GameSpy-backed online stats subsystem.

The author, David "crt" Wright, stated plainly in the shipped `readme.txt` that the source was
not available and had no announced release plan: *"Not at the moment. It may be released at a
later date, but not in the foreseeable future."* No such release ever followed, and the project
itself went quiet not long after 2.250. For over two decades, RA2's actual source existed only
as compiled binaries.

## Why reconstruction instead of reimplementation

Two different responses to "the source is gone" are possible: reimplement the mod's behavior
from scratch, or reconstruct its actual original source from what the compiled binaries still
contain. This repository takes the second path. A compiled binary — especially one built
without stripping, or with debug info left in, or matched against the exact original compiler —
still carries real function names, real file boundaries, real struct layouts, and byte-exact
behavior, if you're willing to dig for it. That evidence is what this project is built on; see
[Methodology](Methodology) for the specific techniques and [Principles](Principles) for why the
distinction between "recovered from evidence" and "plausible guess" is treated as load-bearing
throughout.

It helps that RA2 was never a totally standalone codebase: it's a mod built on top of id
Software's own, publicly released Quake 2 "game" SDK. That gave this reconstruction a real,
official foundation to build on and diff against, rather than starting from nothing.

## Related projects

Two other projects in the same workspace are worth knowing about, because it's easy to conflate
them with this one:

- **[openra2](https://github.com/packetflinger/openra2)** is a sibling project, but it takes the
  *other* path: an independently-written, from-scratch reimplementation of RA2, with original
  code inspired by the mod's observed behavior rather than an attempt to recover its actual
  source. See [Feature Comparison: This Project vs. openra2](Feature-Comparison-OpenRA2) for how
  the two compare in practice.
- **[gladiator-bot-restored](https://github.com/Niehztog/gladiator-bot-restored)** is an
  unrelated mod (a Quake 2 bot library) reconstructed by the same author using the same
  methodology — the byte-level, disassembly-verified matching approach used here was established
  on that project first and carried over.
