# Lantern Vale

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/thomas-hu2014/lantern-vale/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/thomas-hu2014/lantern-vale/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

An original open-world errand game built for the make.fun bounty
“Make the best open world game”
(`best-open-world-game-20261224-0000`).

## Play

Open `game/index.html` in a desktop browser. It is a single static file,
works offline, and makes no network requests.

For the make.fun dossier build, run with Node.js 22.18 or later:

```sh
mkdir -p out
MAKEFUN_OUTPUT_DIR=out node main.ts
```

This copies `game/` and `screenshots/` to `out/` and writes
`out/dossier.json` using the vendored make.fun game library.

## The world

- A 3400×2400 vale you can cross on foot or by cart: harbour and lighthouse,
  Lantern Town, a river with a plank bridge, forest shrine, old windmill,
  desert observatory and a snowcap cairn.
- Quest: talk to Elder Mira, recover five light-shards from the landmarks,
  and relight the lighthouse.
- Dotted route on the minimap, `M` for the big map, named NPCs with hints,
  coins to gather, stamina and sprinting, a day–evening cycle with fireflies,
  and a rotating lighthouse beam once you win.
- Controls: WASD/arrows to move, Shift to sprint, E to talk/take/ride,
  M for map, P to pause.

## Screenshots

1. Lantern Town and Elder Mira’s quest
2. The vale map and dotted route
3. Crossing the vale by cart
4. Harbour Lighthouse in the evening
