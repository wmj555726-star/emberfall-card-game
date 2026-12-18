# Emberfall — Lantern Duel



An original, lantern-lit card battler that runs **fully offline** in a desktop browser.
You are the Lantern Keeper; across the lane sits the Night Warden. Spend lanterns ◆ to
summon spirits and cast spells, answer his Guards, and bring him from 30 life to zero
before your own lanterns go dark.

![Title screen](screenshots/01-title.jpg)
![Mid-duel table](screenshots/02-battle.jpg)

## Play

Open `game/index.html` in Chrome (or any desktop browser). No server, no network, no build step.

- **Play a card:** click a glowing card in your hand, or press `1`–`8`.
  *Lantern Bolt* then asks you to click a target spirit or the Warden.
- **Attack:** click a gold-ringed (ready) spirit, then click an enemy spirit or the Warden.
  **Guards must be attacked first.**
- **End turn:** the End Turn button, `E`, or `Space`. `Esc` cancels a selection.
- Lanterns grow by one each turn (up to 10). **Rush** spirits attack immediately,
  **Drain** heals you for the damage dealt, and the Warden AI plays and attacks on his turn.
- Win and loss screens report turns, cards played, life left and damage dealt.

Demo states used for the screenshots (real renders of this code):
`game/index.html?scene=title|battle|win|loss`

## Layout

- `game/index.html` — the whole game (HTML/CSS/JS, synthesized sound, no assets, no requests)
- `screenshots/` — title, mid-duel table, victory and defeat screens
- `main.ts` — Node 22 entrypoint: copies `game/` + `screenshots/` to the output dir and writes `dossier.json`
- `vendor/makefun-game.ts` — make.fun kit library, copied verbatim; `main.ts` uses it to build the dossier

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts   # Node 22.18+
```

## License

MIT — see [LICENSE](LICENSE).
[![make.fun bounty](https://make.fun/badge/best-card-game-20261218-0000/wmj555726-star/emberfall-card-game.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![make.fun rank](https://make.fun/badge/best-card-game-20261218-0000/wmj555726-star/emberfall-card-game/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![make.fun reward](https://make.fun/badge/best-card-game-20261218-0000/wmj555726-star/emberfall-card-game/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
