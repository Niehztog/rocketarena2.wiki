# Principles & Aims

This page is about the reconstruction project's own principles — how it decides what to claim
and what to build. For Rocket Arena 2's *game design* principles (the mod's own goals as a
piece of software), see [Overview](Overview).

## The aim

The goal is a working game DLL that is **behaviorally indistinguishable** from the real 1999
original — not an homage, not a modernization, not an improved version. Where the evidence
supports it, this means the real function names, the real file layout, the real struct layouts,
and, ultimately, the real compiled bytes. Where the evidence doesn't reach that far, it means
saying so plainly rather than filling the gap with something merely plausible.

## Evidence over invention

Nothing is asserted as "recovered" without a specific piece of evidence behind it — debug info,
an unstripped symbol, a string, a disassembly match, a compiler-version stamp. A detail that
*sounds* right, fits the surrounding code neatly, or matches what a reasonable implementation
would probably do is not treated as confirmed until it's checked against an actual binary.
Multiple plausible-looking, self-consistent explanations have turned out to be simply wrong the
moment they were checked directly — which is exactly why "it fits" is never treated as
sufficient on its own, no matter how many times a hypothesis seems to line up.

## Preserve the original, quirks included

Where the original had a bug, an inconsistency, or an oddity confirmed by the evidence, that
behavior is kept rather than "fixed." The goal is fidelity to what actually shipped, not a
better version of it — a genuine bug is still a real, confirmed fact about the original, and
silently correcting it would make the reconstruction *less* accurate, not more.

## Don't touch what already matches

Once a file or function is confirmed to match the original, it's left alone. Reconstruction
effort goes toward closing genuine, evidence-backed gaps — not toward stylistic changes to code
that's already been shown to be correct.

## Verify, then verify again

A claim is checked against the binary directly, and where more than one independent binary
exists for the same code, it's checked against both before being treated as settled. Internal
self-consistency of the reconstructed source is not, by itself, evidence of anything — code can
be entirely self-consistent and still not match what actually shipped.

## Reconstruction, not reimplementation

This project exists specifically to recover the *original* source, as distinct from writing a
fresh implementation that merely behaves similarly. See
[Feature Comparison: This Project vs. openra2](Feature-Comparison-OpenRA2) for what that
distinction looks like in practice, against a real sibling project that took the other approach.
