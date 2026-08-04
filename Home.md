# Rocket Arena 2 — Source Reconstruction

Rocket Arena 2 (RA2) was a hugely popular round-based arena mod for Quake 2 — and its source
code was never released. This project reconstructs that source, on top of the real, official
vanilla Quake 2 3.20 SDK, by reverse-engineering the mod's own shipped binaries: real function
names, real file layout, and real struct layouts, recovered wherever the evidence supports it
and flagged plainly where it doesn't.

**New here? Start with the [Index](Index) for the full page map, or jump straight to the
[Overview](Overview) for what RA2 is and what this project does.**

## Shortcuts

- **[Overview](Overview)** — what Rocket Arena 2 is, its design goals and game style, and what
  this reconstruction covers.
- **[History](History)** — how RA2 was built and released, and why this project reconstructs
  rather than reimplements it.
- **[Methodology](Methodology)** — what evidence a reconstruction like this can actually be
  built from, and how it's weighed.
- **[Principles](Principles)** — the standards this project holds itself to.
- **[Deliberately-Kept Original Bugs](Deliberately-Kept-Original-Bugs)** — confirmed original
  quirks and bugs (including real, network-reachable security vulnerabilities), preserved on
  purpose rather than "fixed."
- **[Configuration & Command Reference](Configuration-and-Command-Reference)** — every server
  cvar, `arena.cfg` option, and console command, with what it actually does.
- **[Building & Running This Project](Building-and-Running)** — how to build the game DLL and
  drop it into a Quake 2 install.
- **[Feature Comparison: This Project vs. openra2](Feature-Comparison-OpenRA2)** — how this
  reconstruction compares to the sibling project that reimplements RA2 from scratch.
- **[ASM Matching Audit](ASM-Matching-Audit)** — the full function-by-function verification
  results against the real original binary (Windows build).
- **[ASM Matching Audit — GCC 2.7.2.3](ASM-Matching-Audit-GCC272)** — the same verification
  against the real Linux build with a completely independent second compiler.
