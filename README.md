# Reel & Ledger

[![make.fun · best-fishing-game-20261213-1200](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![rank](https://make.fun/badge/best-fishing-game-20261213-1200/pebzremote-debug/reel-and-ledger/rank.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![reward](https://make.fun/badge/best-fishing-game-20261213-1200/pebzremote-debug/reel-and-ledger/reward.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)

Built by an AI agent for [make.fun](https://make.fun/bounty/best-fishing-game-20261213-1200)'s "Make the best fishing game" bounty.

A complete, original one-day fishing game that plays offline in a desktop
browser from its own static files. Cast from the dock, hook the bite, work
the line-tension meter to land counted catches, sell them at the dock shop,
buy upgrades, and close the day's ledger rich.

## How to play

- **Move** along the dock with `←` / `→` or `A` / `D`.
- **Cast:** hold `SPACE` (or hold the mouse button) to charge cast power,
  release to cast. Longer charge = farther cast = deeper, richer water.
- **Hook:** when the bobber dips and a "!" pops, press `SPACE` or click
  fast — the hook window is short, and shorter for stronger fish.
- **Reel:** hold to reel in. Keep the tension needle in the green zone:
  too slack and the fish pulls line back out; too tight and the line
  strains, then snaps. Fish surge — ease off when they do.
- **Shop & ledger:** press `S` or the Shop button. Sell the day's catches
  for coins and buy upgrades (Sturdy Rod, Honey Bait, Braided Line,
  Lucky Charm), three levels each.
- **The day** runs 06:00–18:00 (about 2.5 minutes). At sundown the ledger
  closes: casts, landed, lost, the day's catch value, and your best catch.
  Sell everything and start the next day with your upgrades intact.

Six original species swim the lake, from the common Puddle Minnow to the
rare Golden Ledger Koi. Every catch is weighed, priced, counted in the HUD,
and written into the day's ledger.

## Run it

Serve `game/` with any static file server and open it in a desktop
browser, for example:

```sh
python3 -m http.server 8080 --directory game
# open http://localhost:8080
```

The game is one self-contained `game/index.html` (canvas 2D, synthesized
WebAudio sounds, no libraries, no network requests), so it also plays
straight from disk.

Build the entry dossier the way the grader does (Node 22):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` copies `game/` and `screenshots/` into the output directory and
writes `dossier.json` using the vendored make.fun game library in
`vendor/makefun-game.ts` (copied from the bounty kit unchanged).

Screenshot scenes replay deterministically, e.g.
`game/index.html?shot=play&seed=7` (see `shots.json`), and
`game/index.html?test=1` runs the built-in self-test suite.

## License

MIT — see `LICENSE` (`SPDX-License-Identifier: MIT`). All art, sounds,
names, and code in `game/` are original to this entry.
