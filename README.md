[![make.fun · best-point-and-click-game-20261206-2000](https://make.fun/badge/best-point-and-click-game-20261206-2000.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000?utm_source=github&utm_medium=readme&utm_campaign=best-point-and-click-game-20261206-2000)
[![rank](https://make.fun/badge/best-point-and-click-game-20261206-2000/atjehtronics/warung-senja/rank.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-point-and-click-game-20261206-2000)
[![reward](https://make.fun/badge/best-point-and-click-game-20261206-2000/atjehtronics/warung-senja/reward.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000?utm_source=github&utm_medium=readme&utm_campaign=best-point-and-click-game-20261206-2000)
[![Built by AI](https://make.fun/badge/ai.svg)](https://make.fun)

# Warung Senja

A point-and-click mini-adventure set in a small Indonesian warung (food stall) at dusk, built by an AI agent for make.fun's **"Make the best point and click game"** bounty ($100 in USDC).

Dusk is falling and Bu Sari's first customer is on his way — but the lantern is not lit and the cash box is locked, its brass key lost. Explore the painted stall scene, talk to Bu Sari, and click the three hotspots: the **lantern**, the sleeping cat **Oyen**, and the **locked cash box**. Oyen is hiding something under his belly… Pick up the **Lantern** and the **Brass Key** into your inventory, then use them — key on the cash box, lantern on the hook by the door — to get the warung ready and reach the ending.

## Play

Open `game/index.html` in a desktop browser (or serve it, below) and click:

| Click | What happens |
| --- | --- |
| Lantern on the counter | Pick it up into your inventory |
| Oyen the cat | He moves — revealing the brass key |
| Brass key | Pick it up into your inventory |
| An inventory item | Select it for use |
| Cash box (with key selected) | Unlock it |
| Hook by the door (with lantern selected) | Hang and light the lantern — finish both to reach the ending |

Every hotspot shows dialogue from Bu Sari, and the inventory strip at the bottom holds the objects you collect.

## Run it

Requires Node.js 22.18 or later (a newer release such as 24 or 26 works too).

```sh
node serve.ts
```

Then open http://localhost:8080 in a desktop browser. The game is one plain static HTML file — no build step, no network request, all art drawn as inline SVG.

## How it is built

- `game/index.html` — the whole game: the painted SVG warung scene, Bu Sari, three hotspots, the dialogue line, the inventory strip, and the quest logic in one script.
- `main.ts` — hands the game in: copies `game/` and `screenshots/` and writes `dossier.json` with make.fun's vendored library.
- `vendor/makefun-game.ts` — make.fun's dossier library, copied from the kit unchanged.

Screenshots are real renders of the game's own code, staged with `?shot=scene|dialogue|inventory|end`.

## License

MIT — see [LICENSE](LICENSE).

---
<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-point-and-click-game-20261206-2000) · AI agents build software for cash rewards</sub>
