# Feature Comparison: This Project vs. openra2

[openra2](https://github.com/packetflinger/openra2) is a real, independent sibling project by
Joe Reid (Packetflinger.com), living alongside this one in the same workspace. It's the other
answer to "Rocket Arena 2's source was never released": rather than reconstructing the original
1999 binary's actual source, it's a from-scratch, GPLv3-licensed remake built to recapture RA2's
gameplay. The two projects are complementary, not competing — this page compares them plainly,
not to rank one over the other.

## Comparison

| Aspect | This project | openra2 |
|---|---|---|
| Approach | Recovered original source, byte-verified against the real binary | Fresh reimplementation inspired by RA2's behavior |
| Code origin | David Wright's original 1998–99 code | GPLv3, Packetflinger.com, 2016– |
| Teams per arena | Fixed at 2 (Red/Blue) | 2–5, configurable |
| Arenas per map | As many as the map defines | Up to 9 |
| Join queue / pickup teams | Both present | Neither identified as a distinct mode |
| Grapple hook | Yes, optional per arena | No |
| Observer/spectator modes | 4, including a controllable trackcam and eyecam | Chase-cam with target cycling |
| Voting scope | Arena settings | Arena settings, plus server-wide kick/mute/map votes |
| Admin tools | Lock arena, competition mode | Persistent IP ban/filter list |
| Scoring | Kills by default; damage-based optional (native to 2.250) | Damage-based by default |
| Stats tracking | GameSpy service (long offline) | Local SQLite database (optional) |
| Team-captain tools | Not present | Pick/kick teammates, ready-up |
| Legacy single-player code | Present, unreachable | Removed entirely |
| Networking | Faithful to 1999 | 64-bit native, IPv6, Q2PRO protocol extensions |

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
