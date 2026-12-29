# Design decisions

Why things are the way they are, newest first.

## 2026-12-29: what the genre research led to

- **Rift cards**: a choice between waves makes each match different. They are a shared vote, so co-op stays fair.
- **Match speed runs at the slowest pick**: nobody is rushed, and no vote is needed.
- **Skipping pays**: calling a wave early is a risk, so it earns cash.
- **Combos**: different towers should be worth more together than many of one kind.
- **Easier first waves**: a new player's first two or three towers should hold.
- **Everything stays original**: universes and jokes nod to games and pop culture, but no names, characters or art are
  taken from them.

Main sources: [GameAnalytics](https://www.gameanalytics.com/blog/metrics-behind-successful-tower-defense-games),
[Defender's Quest](https://www.gamedeveloper.com/design/optimizing-tower-defense-for-focus-and-thinking---defender-s-quest),
[Kingdom Rush](https://www.gamedeveloper.com/design/kingdom-rush---the-wonderful-campaign-level-design),
[TDS Curses](https://tds.fandom.com/wiki/Curses), [Bloons freeplay](https://bloons.fandom.com/wiki/Freeplay_Mode).

## 2026-12-28: own DataStore

Saved data uses `TowerDefenseData`, not the template's default, so this game never shares player data with another
Mango Shark game.
