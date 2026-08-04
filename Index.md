# Index

## About the project

- **[Overview](Overview)** — What Rocket Arena 2 is: its design goals, its game style, and what
  this reconstruction project covers. Start here if you're new to RA2 itself.
- **[History](History)** — RA2's own release history, why its source was never available, and
  why this project reconstructs rather than reimplements it.
- **[Methodology](Methodology)** — What kinds of evidence a source reconstruction like this can
  actually be built from, and how conflicting or incomplete evidence is weighed.
- **[Principles](Principles)** — The standards this project holds its own claims to: evidence
  over invention, verifying rather than assuming, and preserving the original rather than
  improving it.
- **[Deliberately-Kept Original Bugs](Deliberately-Kept-Original-Bugs)** — Principles' "preserve
  the original" rule, made concrete: confirmed bugs and curiosities kept on purpose, including a
  verified security-vulnerabilities section.

## Reference

- **[Configuration & Command Reference](Configuration-and-Command-Reference)** — Every server
  cvar, every `arena.cfg` option (with its real default), and every client console command,
  with a plain description of what each does.
- **[Building & Running This Project](Building-and-Running)** — Build requirements, the six
  build targets, and how to run the result against a real Quake 2 install.

## Verification

- **[ASM Matching Audit](ASM-Matching-Audit)** — The full function-by-function byte-level
  verification of this reconstruction against the real original binary (Windows build).
- **[ASM Matching Audit — GCC 2.7.2.3](ASM-Matching-Audit-GCC272)** — The same verification
  against the real Linux build, using a completely independent second compiler — including how
  often the two agree.

## Comparisons

- **[Feature Comparison: This Project vs. openra2](Feature-Comparison-OpenRA2)** — A detailed,
  side-by-side comparison against the sibling project that independently reimplements RA2 from
  scratch, rather than reconstructing its original source.
