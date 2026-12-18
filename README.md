# Lantern Duel — Cards of the Ember Court

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/Krisonana/lantern-duel/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/Krisonana/lantern-duel/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

An original three-lane card battler in one offline HTML file. The Gloam Keeper
has stolen the Ember Court's last lantern: spend lantern-light to summon
ember, tide, thorn and star spirits into your three lanes, end your turn to
strike lane by lane, and burn his hall bright before he snuffs your light.

**v3 — the Boss & Spells update.** Two modes: **Quick Duel** and
**👑 Boss: The Gloam Keeper** (♥36, summons a Shadow Wisp every third round,
and **enrages at half health** — his spirits gain +1 ⚔ behind a warning
banner and a burning-red boss portrait). Violet **spell cards** join both
decks and the AI casts them too: **Ember Nova** (2 damage to all foe
spirits), **Frost Bind** (freeze the strongest foe spirit for a turn),
**Radiant Mend** (+5 ♥), **Thorn Surge** (+1 ⚔/+1 ♥ to your spirits) and
**Starfall Insight** (draw 2) — select, then click again to cast. A full
**📖 Card Codex** shows all 18 spirits and 5 spells; victories earn an
**S/A/B grade** (by rounds and ♥ left) and your win/loss record, boss wins
and best grade persist in `localStorage`. Underneath: 18 spirits with
hand-drawn inline-SVG art and four rarities, **element resonance** (two
spirits of one element each gain +1 ⚔), the **Lantern Flare** hero skill
(◆2 for 2 damage, once per turn), **three difficulties**, play combos, a
live damage preview, hover-tilt cards with a light pillar on the selected
card, turn banners, drifting ember particles and a low-health red warning.
Mouse or keyboard (1–7 pick, Q/W/E lane, F flare, C codex, Enter end turn),
WebAudio chimes with a mute toggle, full aria labels and reduced-motion
support, no assets, no network requests.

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
