# Overview

## What Rocket Arena 2 is

Rocket Arena 2 (RA2) is a deathmatch mod for Quake 2, first released as a public beta in 1998
and reaching its final public version, 2.50, in April 1999, by David "crt" Wright with Mungo.
It turns Quake 2 into a spectator-friendly, round-based dueling game: instead of a free-for-all
with item pickups scattered across the map, players queue for a turn in a self-contained
"arena," get an identical, fully-specified loadout the moment the round starts, and fight until
one side is eliminated.

The author's own stated design goals, from the shipped `readme.txt`, are worth quoting because
they explain almost every gameplay decision in the mod:

1. Make people into better Quake/Quake 2 players — RA2 is meant as intense, focused training.
2. Keep deathmatch as fair and equal to all participants as possible — a test of reflexes and
   strategy, not a scramble for items.
3. Keep the emphasis on the game itself, for players and observers alike — watching good
   players is how you improve.
4. Keep the interface and gameplay as simple as possible.
5. Preserve the integrity of real Quake/Quake 2 gameplay as closely as possible (same weapon
   balance, same player speed), so skills transfer back to normal play. The one acknowledged
   deviation is VWEP (visible weapons on other players) and fast weapon switching.
6. Be fun.

That design shows up directly in the mechanics: a map is divided into one or more independent
**arenas**; joining one puts you in a queue behind whoever's currently fighting ("get in
line"); when your turn comes, both sides receive an identical, arena-configured loadout
(weapons, armor, health, ammo) and fight in a short round; the winner stays and the loser goes
to the back of the line, or — in **pickup arenas** — two ad-hoc teams form directly and fight
Clan-Arena style, best-of-many rounds. Spectators get four distinct observer modes (normal,
free-fly, a controllable track camera, and a literal eye-camera view through a live player's
eyes), an in-arena voting system for proposing settings changes, and an admin system for server
operators. See the [Configuration & Command Reference](Configuration-and-Command-Reference) page
for the full mechanical detail.

## Getting the original files

RA2's official site and master-server infrastructure are long gone, but the actual 1999
client/server files — the same v2.50/2.250 release this project reconstructs — are still
findable:

- **Direct download**: [rocketarena.de](https://www.rocketarena.de/index.php/dateien/rocket-arena-2)
  hosts the original client (`ra2250cl.exe`, ~42 MB) and server (`ra2250sv.zip`) archives.
- **GitHub-hosted preservation**:
  [QuakeMods/rocket-arena-2-data](https://github.com/QuakeMods/rocket-arena-2-data) packages the
  game data itself, and [packetflinger/ra2](https://github.com/packetflinger/ra2) archives an
  earlier v2.21 copy.

These are third-party archives, not maintained by anyone connected to this project — verify
what you download before running a 25-year-old installer or server binary.

## What this repository is

RA2's source was never released — the shipped `readme.txt` says so explicitly, and no release
ever followed. This repository is a **source reconstruction**: it rebuilds RA2 on top of the
real, official vanilla Quake 2 3.20 "game" SDK (the actual id Software source, not a
from-scratch guess at it), aiming to reproduce the original's real function names, file layout,
and struct layouts wherever the evidence supports it — and to flag plainly where it doesn't.

It is **not** a byte-exact decompilation. Comments and most local variable names are simply
gone from a compiled binary and had to be reinvented; nothing about them is claimed as
"recovered." What *is* claimed as recovered — real names, real file boundaries, real struct
layouts — is claimed because a specific piece of evidence (debug info, an unstripped symbol
table, a disassembly match) supports it, not because it seemed plausible. See
[Methodology](Methodology) for how that evidence is gathered and weighed, and
[Principles](Principles) for the philosophy behind treating "plausible" and "confirmed" as
different things.

## Shape of the tree

The real 1999 tree was 34 source files in one flat directory (no subfolders) — confirmed from
one of the original binaries' own embedded debug info, which also gives the original per-file
byte sizes. This repository mirrors that layout exactly. Within it, the source splits into four
distinct categories:

- **Stock vanilla, unchanged** — files identical to the official Quake 2 3.20 SDK, carried over
  because RA2 never touched them.
- **Stock vanilla, patched** — vanilla files with RA2's own hooks added (client handling, item
  handling, damage/scoring, save/load, etc.).
- **Genuinely new RA2 code** — the arena/team/round system, the map-rotation and menu engines,
  and RA2's own simple remote-logging system, none of which exist in vanilla Quake 2 at all.
- **Third-party SDK, dropped in verbatim** — a small GameSpy statistics library RA2 linked
  against for online stat tracking, added partway through RA2's life and never RA2's own code
  to begin with.

It builds into a `GetGameAPI`-exporting game DLL/`.so` across six configurations (native Linux
and Windows/MinGW, 32- and 64-bit, debug and release), and as of the last audit the overwhelming
majority of its functions match the real original binary byte-for-byte — see
[ASM Matching Audit](ASM-Matching-Audit) for the full per-function results.
