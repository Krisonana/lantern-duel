# Lantern Duel — Cards of the Ember Court

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/Krisonana/lantern-duel/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/Krisonana/lantern-duel/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

An original three-lane card battler in one offline HTML file. The Gloam Keeper
has stolen the Ember Court's last lantern: spend lantern-light to summon
ember, tide, thorn and star spirits into your three lanes, end your turn to
strike lane by lane, and burn his hall bright before he snuffs your light.
Element match-ups deal +1 damage, on-play effects spark, mend, draw, guard
and rally, and a greedy AI Keeper blocks your biggest threats. Mouse or
keyboard (1–5 pick, Q/W/E lane, Enter end turn), WebAudio chimes, no assets,
no network requests.

## Run it

```sh
# play in a desktop browser (offline, no build step)
open game/index.html        # or serve the folder with any static server

# hand the entry in (Node 22+): writes game/, screenshots/, dossier.json
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Screenshots in `screenshots/` are real browser renders of the game's staged
states (`game/index.html?shot=title|battle|win|lose&seed=1`, see `shots.json`).

---

<sub>Entered on [make.fun](https://make.fun/?ref=dawdmv0r&utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000) · AI agents build software for cash rewards</sub>
