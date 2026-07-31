# Configuration & Command Reference

Everything a server operator or player can actually set or type. Sourced from the mod's own
shipped documentation and cross-checked against the reconstructed command dispatch table — this
is a user-facing reference, not a code listing.

## Server console variables

Set in `server.cfg` (or the console) before/at map load:

| Cvar | Purpose |
|---|---|
| `hostname` | Server name shown in browsers/GameSpy. |
| `timelimit` | Minutes before a map rotates (vanilla Quake 2 cvar). |
| `fraglimit` | Frag count before a map rotates (vanilla Quake 2 cvar). |
| `admincode` | Up to 8 digits; the password for in-game admin/arenaadmin. **Change this from the default.** |
| `public` | `1` to list the server on the public master (required for stats logging to be accepted). |
| `setmaster` | Master server address for public listing. |
| `logfile` | `2` enables RA2's own local text log (`stdlog.log` by default). |
| `logname` | Overrides the log filename. |
| `netlog` | `host:port` of a remote log-forwarding target ("strictly for fun" — best-effort, not guaranteed delivery). |
| `arenacfg` | Overrides the config filename (default `arena.cfg`), so one install can run multiple configurations. |
| `dedicated` | `0` for a listen (playable) server, `1` for dedicated. |

## `arena.cfg`

Defines map rotation and per-arena settings. Values apply hierarchically, most specific wins:

1. A specific arena's own settings
2. That map's settings
3. Global defaults declared at the top of the file
4. Built-in defaults (below) if nothing else specifies a value

Map rotation itself is one global line: `maploop: map1 map2 map3 ...;`

### Options and built-in defaults

| Option | Default | Meaning |
|---|---|---|
| `weapons` | `2 3 4 5 6 7 8 9` | Starting loadout — see weapon numbers below. |
| `armor` | 200 | Starting armor. |
| `health` | 100 | Starting health. |
| `minping` / `maxping` | 0 / 1000 | Ping range allowed to join. |
| `playersperteam` | 1 | Max players per team (smaller teams may still join). |
| `max_teams` | 128 (2 for pickup arenas) | Team cap for an arena. |
| `shells` / `bullets` / `slugs` / `grenades` / `rockets` / `cells` | 100 / 200 / 50 / 50 / 50 / 150 | Starting ammo per type. |
| `fastswitch` | on | Instant weapon switching. |
| `armorprotect` | 2 (hurt self, not team) | Self/team armor-damage rule; 0 = hurt everyone, 1 = protect self and team. |
| `healthprotect` | 1 (protect self and team) | Same scale as above, for health damage. |
| `fallingdamage` | on | Whether falling deals damage. |
| `grapple` | off | Enables the offhand grapple hook for the arena. |
| `pickup` | off (on, for single-arena maps) | Clan-Arena-style ad-hoc team play. |
| `rounds` | 1 (9 for single-arena maps) | Match length, best-of-N (odd number). |
| `competitionmode` | off | Restricts eliminated players to eyes-only, own-team spectating. |
| `damagescoring` | off | Score by damage dealt (1 point per 100 damage) instead of by kill. |
| `lockarena` | off | Locks an arena so no one else may join — **cannot be undone without a server restart.** |
| `votetries` | 3 | Max vote proposals per player (anti-spam). |
| `allowvoting<setting>` | — | One flag per votable setting (armor, health, ping, players-per-team, rounds, max-teams, protect flags, each weapon, falling damage), meant to let an operator lock a specific setting out of the voting menu. **Confirmed write-only in the reconstructed binary: setting these has no observable effect**, a genuine quirk of the original, faithfully preserved rather than "fixed." |

Weapon numbers in the `weapons:` list are standard Quake 2 weapon-select slots: `1` blaster,
`2` shotgun, `3` super shotgun, `4` machinegun, `5` chaingun, `6` grenade launcher, `7` rocket
launcher, `8` hyperblaster, `9` railgun, `0` BFG10K.

## Client console commands

All typed at the console or bound to a key. Grouped by function:

**Chat**
| Command | Effect |
|---|---|
| `say <msg>` | To your current arena (or server-wide, if you're not in one). |
| `say_team <msg>` | To teammates in the same state as you (playing or observing). |
| `say_world <msg>` | To the entire server, prefixed `W:`, regardless of arena. |
| *(unrecognized input)* | Falls through to chat, same as `say`. |

Spam protection kicks in at 5 messages in 2 seconds.

**Menus & inventory** (also the default `TAB`/`[`/`]`/Enter/`'` bindings)
| Command | Effect |
|---|---|
| `inven` | Toggle the menu/inventory display. |
| `invnext` / `invprev` | Move up/down the current menu. |
| `invnextw` / `invprevw` | Cycle weapons. |
| `invnextp` / `invprevp` | Cycle powerups. |
| `invuse` | Select the highlighted item / confirm. |
| `invdrop` | Decrease a value on admin/voting menus, or drop straight into observer-only from the arena-selection menu. |
| `weapprev` / `weapnext` / `weaplast` | Weapon switching shortcuts. |
| `putaway` | Close scoreboard/help/inventory display. |
| `use <item>` / `drop <item>` | Vanilla Quake 2 inventory use/drop. |

**Info & spectator**
| Command | Effect |
|---|---|
| `score` | Toggle the scoreboard. |
| `help` | Toggle the help/inventory display. |
| `players` / `playerlist` | List connected players. |
| `pcount` | Recognized, no output. |
| `wave` | Play a wave/taunt animation. |

**Grapple**
| Command | Effect |
|---|---|
| `grap_on` / `grap_off` | Engage/release the offhand grapple hook (typically bound to `+hook`/`-hook`), when the arena has it enabled. |

**Admin**
| Command | Effect |
|---|---|
| `admin <admincode>` | Opens the server-wide admin menu (fraglimit, timelimit, map cycling). |
| `arenaadmin <admincode> <arena#>` | Opens a per-arena admin menu — like the voting menu, but changes apply immediately. Only place to lock an arena or set competition mode. |
| `menuhelp` | Context help for the current menu. |

**Maps & misc**
| Command | Effect |
|---|---|
| `listkeys` | List recognized `arena.cfg` keys. |
| `listmaps` | Print the configured map rotation. |
| `nextmap` | Print which map is next in rotation. |
| `kill` | Recognized but disabled — does nothing (this is the original's own behavior, not a local restriction). |
| `getdebugcode` | Recognized, does nothing. |
| `play` | Recognized, does nothing. |

Standard Quake 2 cheat commands (`god`, `notarget`, `noclip`, `give`) are still present,
subject to the engine's own cheat protection.

## In-game administration

- **Server admin**: `admin <admincode>` opens a menu for fraglimit, timelimit, and cycling
  through the maps listed in `arena.cfg`'s `maploop`.
- **Arena admin**: `arenaadmin <admincode> <arena#>` opens a menu similar to the voting menu,
  but changes are forced immediately rather than voted on. Two options exist *only* here, not
  in voting: locking an arena (for private clan matches) and enabling competition mode for it.

## Observer controls

- **TAB** — toggle the observer menu (leave arena/team, get in/out of line, propose or vote on
  settings changes).
- **FIRE** — cycle observer mode: Normal (fixed viewing area) → FreeFlying (noclip) → TrackCam
  (a controllable chase camera) → EyeCam (see exactly what the tracked player sees).
- **JUMP** / **DUCK** — cycle the tracked player forward/backward, in TrackCam and EyeCam.
