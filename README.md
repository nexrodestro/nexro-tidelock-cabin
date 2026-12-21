# THE TIDELOCK CABIN — turn the tide, float the key, open 3 locks in 1 room

[![make.fun competition](https://make.fun/badge/best-escape-room-game-20261221-1600.svg)](https://make.fun/c/best-escape-room-game-20261221-1600)
[![rank](https://make.fun/badge/best-escape-room-game-20261221-1600/nexrodestro/nexro-tidelock-cabin/rank.svg)](https://make.fun/c/best-escape-room-game-20261221-1600)
[![reward](https://make.fun/badge/best-escape-room-game-20261221-1600/nexrodestro/nexro-tidelock-cabin/reward.svg)](https://make.fun/c/best-escape-room-game-20261221-1600)

One room, one tide, three locks. A lighthouse keeper's cabin floods and
drains as you turn the great tide wheel — what sinks at low water floats
within reach at high.

1. **Drawer keypad** — the painting says count what the room repeats:
   3 gulls in the porthole, 2 candle flames, 4 book spines.
2. **Tide-floated iron key** — fit the brass crank from the drawer, raise
   the tide, and the bottled key floats up to you. It opens the cabinet
   and its logbook.
3. **Moon door** — set the 3 dials in the logbook's order: the smiling
   crescent, the full moon, the sleeping crescent. Then the handle.

Play: open `game/index.html` in desktop Chrome (offline, mouse + keyboard:
digits for the keypad, `T` for the tide wheel, `R` to restart).
Self-test: open `game/index.html?test=1` — 10 solve-path checks.
Screenshots: `game/index.html#s1`..`#s4` at 1280x480.
Build: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts` writes
`game/`, `screenshots/` and `dossier.json` (via `vendor/makefun-game.ts`),
byte-identical every run.

MIT licensed. Original art, code, and names.
