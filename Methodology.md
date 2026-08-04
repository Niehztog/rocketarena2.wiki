# Methodology

RA2's original source was never released, but the mod was compiled for five different
platforms over its life (Linux, Windows, IRIX, Solaris, and DEC Alpha), and no two of those
builds were stripped, optimized, or compiled the same way. Between them, they still carry a
surprising amount of the original source's shape. This page describes the *kinds* of evidence
used and why several independent sources matter — not the mechanics of reading them, which stay
out of the wiki by design.

## Kinds of evidence

- **Debug information.** One of the older builds retains compiler-emitted debug data giving
  exact function names, addresses, and boundaries for its era of the codebase, plus real
  original file sizes — though it predates some later additions and carries no information
  below the function level.
- **Unstripped symbol tables.** A couple of the builds were never stripped of their internal
  symbols at all, which is by far the richest source available: real names for functions and
  file-scope variables, real per-file groupings, and (via linker-recorded relocations) the
  ability to trace which global a given piece of code actually touches.
- **String tables.** Every binary embeds its literal text — messages, asset paths, protocol
  strings, configuration key names — which settles many questions no other evidence source can.
- **Compiler and linker self-identification.** Compiled binaries often embed exact
  toolchain-version markers. Matching those markers let this project identify and acquire the
  *specific* original compiler and linker versions used in 1999, rather than a merely similar
  substitute.
- **Cross-version diffing.** Comparing RA2 against dated, official id Software SDK releases
  pins down exactly which upstream Quake 2 version RA2 was built against, and highlights
  everything RA2 itself changed.
- **The author's own partial prior release.** An earlier, cut-down version of one file was
  once distributed separately for bot-authoring support. Being genuine original source, it's
  useful for exactly the things binaries can't carry — but it's also over a year older than the
  version being reconstructed, so it's treated as a hypothesis to check against the binaries,
  not as confirmation by itself.

No single source is complete or fully trustworthy on its own — the unstripped builds are
missing later features, the debug-info build is oldest of all, and even genuine prior source
can describe an earlier, different version of the same function. The discipline this project
follows is to treat every claim as provisional until it's checked directly against a binary,
and — where possible — checked again against a *second*, independent binary. More than once, a
plausible-looking, internally consistent hypothesis turned out to be simply wrong the moment it
was checked against actual compiled code, which is exactly why that discipline is non-negotiable
rather than a nice-to-have.

## Verifying the result: the matching oracles

Beyond recovering *what the source says*, this project also verifies *that it compiles to the
same thing*. That's done by building this reconstructed source with the same, exact original
compiler and linker used in 1999, at the same target address, and comparing the result against
the real shipped binary function by function. Where the two disagree, that's a concrete,
measurable signal that something in the reconstruction is still wrong — not a matter of
opinion.

This is now done **twice, independently**: once against the Windows build with the real 1999
Visual C++ 6.0 compiler, and once against the Linux build with the real Red Hat Linux 5.2 / GCC
2.7.2.3 compiler — two unrelated compilers, on two different platforms, compiling the same
source. A source shape that byte-matches both is far more likely to be what the original author
actually wrote than one that only satisfies a single compiler's particular habits, which is
exactly the "checked again against a second, independent binary" discipline above, now realized
in practice. Of the 720 functions checked against both oracles right now, 703 already match
both simultaneously; the remainder is exactly where the two disagree, which is itself useful
signal — two unrelated compilers agreeing that something's still wrong is much stronger evidence
than either alone.

The full results live on [ASM Matching Audit](ASM-Matching-Audit) (Windows) and
[ASM Matching Audit — GCC 2.7.2.3](ASM-Matching-Audit-GCC272) (Linux).
