# AETHERIA — 艾瑟利亚开放世界

[![make.fun](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000) [![rank](https://make.fun/badge/best-open-world-game-20261224-0000/2906550829-tech/makefun-aetheria/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000) [![reward](https://make.fun/badge/best-open-world-game-20261224-0000/2906550829-tech/makefun-aetheria/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)

Entry for the make.fun bounty "Make the best open world game"
(`best-open-world-game-20261224-0000`).

A complete open-world adventure in one static page (`game/index.html`, no
build step, no network requests, plays offline in desktop Chrome):

- 4200x3000 explorable continent, 7 regions: 晨光村 (village), 王都城堡
  (castle), 幽暗森林 (forest), 麦浪农场 (farm), 星湖港 + 灯塔 (lake port
  and lighthouse), 雪山神殿 (snow temple), 金色沙漠 (desert)
- 10 NPCs with dialogue and quest markers; a 5-quest main storyline
  (gather moonlight herbs, deliver a letter, defeat slimes, collect star
  crystals, return home)
- Combat with sword arcs, knockback and damage numbers; slimes and snow
  wolves, coins, experience and leveling, a shop for potions
- Day/night cycle (5 minutes a day) with dusk colours, lit windows and
  fireflies at night; random rain
- Minimap with a golden quest arrow; keyboard (WASD / Shift / E / Space / Q)
  and touch controls (virtual joystick and buttons); WebAudio sound effects

## How it hands in

`main.ts` at the repository root (Node 22) copies `game/` and
`screenshots/` to `/output` and writes `/output/dossier.json` with
`buildDossier` from `vendor/makefun-game.ts` (the kit's copy, unchanged),
as the kit starter does. Outside the grader, `MAKEFUN_OUTPUT_DIR` stands in
for `/output`:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Play locally by serving `game/` with any static HTTP server, or open
`game/index.html` directly in a browser.
