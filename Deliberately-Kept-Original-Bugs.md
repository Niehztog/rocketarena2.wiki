# Deliberately-Kept Original Bugs

[Principles](Principles) states the rule: a confirmed original bug is kept, not "fixed," because
the goal is fidelity to what actually shipped. This page is that rule made concrete — every item
below is confirmed, real behavior of the original 1999 binary, preserved here on purpose rather
than quietly corrected. None of it is a defect in the reconstruction; each one is a defect (or
just a curiosity) in Rocket Arena 2 itself. Each entry cites the function and file it lives in,
as a pointer for anyone who wants to look it up — not a code listing.

## Things a long play session might actually surface

- **Queuing up in a busy arena can get you stuck.** When a round ends, the code that walks the
  list of waiting teams to announce results also removes the winning team from that same list —
  which stops the walk immediately. In an arena with three or more teams queued, everyone past
  the first gets skipped and has to wait for the *next* round to be properly processed.
  *(`arena.c:1819`, `arena_think`)*
- **The center-screen message buffer never tidies itself up.** Once its text wraps a line, the
  mod never resets its internal bookmark, so the buffer just keeps growing rather than
  compacting back down — which is the real reason it's sized as generously as it is.
  *(`ra2menus.c:1034`, `menu_centerprint`)*
- **Leaving an arena mid-round can leave a stale name behind.** The roster text shown on the HUD
  is only written out right at the very end of assembling it, so a run that bails out partway
  through leaves the *previous* round's roster line displayed instead.
  *(`arena.c:1389`, `fill_arena`)*
- **The status bar refreshes more often than it needs to.** A flag meant to gate an update is set
  *before* the check that reads it, so the check always passes — harmless, just an unnecessary
  refresh every time. *(`menu.c:95`, `SendStatusBar`)*

## Confirmed present, but you'd need a rare setup to trigger it

- **A third team in one arena would overrun the HUD.** The code that gathers team info for
  display caps out at three teams while its own arrays only hold two. It's real, but since every
  Rocket Arena 2 match is strictly two teams (Red vs. Blue), it never actually fires.
  *(`arena.c:1549`, `UpdateStatusBars`)*
- **A completely full team roster overflows by one slot.** The routine that finds an empty team
  slot has no check for "there wasn't one" — if every slot is already taken, it writes one past
  the end of the list. *(`arena.c:310`, `add_to_team`)*
- **An invalid arena-admin menu selection leaves a value unset.** The admin menu's dispatch logic
  has no fallback case, so a mode number that was never a real menu option leaves a variable
  uninitialized — this matches the original binary's own undefined behavior exactly, not a gap
  introduced here. *(`ra2menus.c:784`, `Cmd_arenaadmin_f`)*

## There, but genuinely invisible

- A chat command's error message re-fetches an argument it already had in hand — same message,
  one redundant lookup. *(`g_cmds.c:760`, `Cmd_Say_f`)*
- A leftover check re-reads the player's skin setting right before some unrelated field-of-view
  handling, then never uses the result. *(`p_client.c:1363`, `ClientUserinfoChanged`)*
- One end-of-round code path reads the same flag twice in a row for no reason, confirmed dead in
  the real binary and kept exactly as-is. *(`arena.c:1819`, `arena_think`)*
- A bounding-box sample-point calculation has two of its eight points landing outside the box
  instead of on its surface, inherited verbatim from Quake 2's own Capture-the-Flag source rather
  than introduced by Rocket Arena 2. It's harmless because nothing in Rocket Arena 2 ever calls
  the function that would actually use it. *(`arena.c:1474`, `loc_buildboxpoints`)*

## Behind the scenes: the GameSpy stats retry cache

The subsystem that caches unsent stats to disk for later retry has a few of its own original
rough edges: it leaks a buffer on every batch it uploads, and a single corrupted record aborts
the *entire* retry batch rather than just skipping that one record *(`gstats.c:524`,
`CheckDiskFile`)*. Separately, the small fixed buffer it uses to open that cache file writes
three of its four bytes but skips the middle one entirely *(`gstats.c:524` and `gstats.c:598`,
`CheckDiskFile`/`DiskWrite`)* — and a stats-dumping routine written for debugging always writes 4
bytes per value regardless of type, which quietly feeds floating-point numbers the wrong width
*(`gbucket.c:242`, `DumpMap`)*.

## A naming curiosity

The mod's own "CRC-32" hash function isn't CRC-32 at all — it's a simple multiplicative rolling
hash. The original author just called it that. *(`gstats.c:643`, `g_crc32`)*

## Configuration that quietly does nothing

`arena.cfg` has 19 `allowvoting*` flags meant to let a server operator lock specific settings out
of the voting menu. They're confirmed write-only in the real binary — setting them has no
observable effect. *(`maploop.c:319`, `set_config`, which writes every arena setting including
these 19 flags)*. See
[Configuration & Command Reference](Configuration-and-Command-Reference) for the full option
list.
