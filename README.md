# Cupang Curling Club — Nathan on Ice

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/insan165/curling-entry/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/insan165/curling-entry/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

Nathan the sunglasses betta plays top-down curling against a rival AI:
a full sheet with hog lines and the house, red vs teal stones, curl you
set with A/D, a charge-up power meter, and real sweeping — hold while
your stone slides and the brush trail makes it run farther and straighter.
Four ends, four stones each, hammer (last stone) shown in the HUD,
closest stone to the button scores.

## Play

Open `game/index.html` in desktop Chrome — static files only, no network —
or run `node serve.ts` and open http://localhost:8080.

- Mouse: aim
- Hold mouse/space, release: charge power and throw
- A / D: set curl (in-turn / out-turn)
- Hold mouse/space while sliding: sweep
- `?shot=play|aim|start|end`: judging screenshot states

## Hand-in

`main.ts` (Node 22, standard library only) copies `game/` and
`screenshots/` to `/output` — or `$MAKEFUN_OUTPUT_DIR` outside the
grader — and writes `/output/dossier.json` with the vendored
`vendor/makefun-game.ts` library, unchanged from the kit.
