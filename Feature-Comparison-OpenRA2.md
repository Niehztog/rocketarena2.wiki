# Feature Comparison: This Project vs. openra2

[openra2](https://github.com/packetflinger/openra2) is a real, independent sibling project by
Joe Reid (Packetflinger.com), living alongside this one in the same workspace. It's the other
answer to "Rocket Arena 2's source was never released": rather than reconstructing the original
1999 binary's actual source, it's a from-scratch, GPLv3-licensed remake built to recapture RA2's
gameplay. The two projects are complementary, not competing — this page compares them plainly,
not to rank one over the other.

## At a glance

| | This project (rocketarena2) | openra2 |
|---|---|---|
| Approach | Reconstruction of the real 1999 source, via disassembly/evidence | Fresh reimplementation, inspired by RA2's behavior |
| License / authorship | David Wright's original 1998–99 code (recovered) | GPLv3, Joe Reid / Packetflinger.com, 2016–17 onward |
| Base | Real vanilla Quake 2 3.20 SDK, as originally shipped | Vanilla Quake 2 3.20 SDK + Q2PRO's reference game-side extensions |
| Verification method | Byte-level diff against the real original binary | N/A — no original binary to diff against by design |
| Platforms (original build era) | Reconstructs builds that once existed for Linux, Windows, IRIX, Solaris, DEC Alpha | Linux and Windows only, 32- and 64-bit |
| Build system | `make` (native) + MinGW cross-compile | `make` (native/MinGW) or Visual Studio 2019, git-derived version stamping |
| Source size (root `.c`/`.h`) | ~46 files / ~33,600 lines | ~36 files / ~30,600 lines |

## Feature-by-feature

| Feature | This project (rocketarena2) | openra2 |
|---|---|---|
| Arenas per map | As many as the map defines | Up to 9 |
| Teams per arena | Fixed at 2 (Red/Blue) — confirmed hardcoded in the original | 2–5, configurable |
| Players per team | Configurable | Configurable, up to 10 |
| Round/match system | Best-of-N rounds, countdown-gated | Dedicated round/clock state machine (countdowns, timeouts, intermissions) |
| Join queue ("get in line") | Yes — original RA2 mechanic | Not identified as a distinct mechanic |
| Pickup (Clan-Arena-style) teams | Yes | Not identified as a distinct mode |
| Offhand grapple hook | Yes, optional per arena | Not present |
| Observer modes | Normal, FreeFlying, TrackCam (controllable chase view), EyeCam (first-person as the tracked player) | Chase-cam implementation (`g_chase.c`) with similar target-cycling controls |
| In-arena voting | Yes (settings changes, proposal + vote) | Yes — broader scope (server-wide kick/mute/map votes as well as arena settings), built on Q2PRO's vote framework |
| Admin system | Password (`admincode`) gated; server admin + per-arena admin (lock, competition mode) | Password-gated; adds persistent IP ban/filter list, kick/mute/ban with durations |
| Scoring | Kills by default; optional damage-based scoring (added in the original's final version) | Damage-based scoring by default (author's stated design choice) |
| Stats tracking | Online, via a GameSpy stats service (long offline; fails gracefully) | Local, via an optional SQLite database (accuracy, weapon frags, pickups, highscores) |
| Map rotation | Configured list, own rotation logic | No dedicated rotation subsystem identified — map changes go through voting/admin |
| Menu system | Split generic engine (`menu.c`) + RA2-specific menus (`ra2menus.c`) | Single consolidated menu module |
| Team-captain tools (pick/kick own teammate, ready-up) | Not present in the original | Present (`pickplayer`, `kickplayer`, `readyteam`, `teamskin`) |
| Monster AI / saved games / turrets | Present but unreachable — inherited from the full Quake 2 SDK this reconstructs, dead code in the original too | Removed entirely — a purpose-built multiplayer-only mod |
| IPv6 / variable-FPS / modern protocol extensions | Not applicable — faithful to 1999 | Present, via Q2PRO's extensions |

## Worth noting

A couple of points where the two projects' framing is worth comparing directly, stated
factually rather than as a verdict on either:

- **Chase-cam.** openra2's own documentation cites the original RA2 having "lacked many
  desirable features (such as chase cams)" as part of its motivation. This project's
  reconstruction — cross-checked against the original's own shipped `readme.txt`, which
  describes "an excellent trackcam that YOU control" in RA2 2.50 — indicates the original did
  have a controllable tracking camera as a standard observer mode. The two projects' chase-cam
  features appear to have converged independently on a similar idea.
- **Damage-based scoring.** openra2's author frames damage-based scoring as a deliberate
  departure from RA2's norm. The original's own version history shows damage-based scoring
  ("Damage Scoring — 1 pt per 100 damage") was already added as a configurable option in RA2's
  own final 2.250 release — the same version this project reconstructs — alongside the
  traditional kill-based default.
- **Stats subsystem.** Both projects solve "track player stats" differently because their eras
  differ: the original's GameSpy-backed service is long offline, so openra2's own local,
  offline SQLite approach is arguably the more practical design for a server running today —
  this project's reconstruction keeps the GameSpy client code because that's what the original
  1999 binary actually did, not as a recommendation to use it.

## Why the difference matters

Neither approach is strictly "better" — they answer different questions. openra2 answers "how
do I run a well-maintained, modernized Rocket-Arena-style mod today," with 64-bit builds, IPv6,
an actively-developed feature set, and no dependency on reverse-engineering. This project
answers "what did Rocket Arena 2 actually do, in 1999, and can it be proven" — useful for
historical accuracy, preservation, and understanding the original design decisions (bugs
included) rather than a modern reinterpretation of them.
