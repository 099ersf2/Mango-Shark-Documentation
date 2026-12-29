# Changelog

Every change, newest first.

## 2026-12-28

- **Pyromancer is a continuous splash flame** ([Towers](TOWERS.md)). It deals `Damage / Cooldown` per second to
  everything in splash range of its target, instead of a shot every 0.5 s. Any tower can use the new `Continuous`
  field. Checked in a server simulation: it burned down three bunched Runners as they passed.
- **Fixed: picking a tower did nothing.** `Client.TowerDefense.Build` had two functions named `Start`: the one that
  starts placing a tower, and the loader's start-up hook. The hook won, so picking a tower built a second hotbar
  instead of placing. The placing function is now `Build.Begin`. Checked in a playtest: picking from the hotbar
  shows the preview, a placed tower costs cash, and clicking a tower fills its panel.
- **Fixed: `Client.Effects` failed to load.** `Content.Effects.Parts.Template` needed `Assets.Models`, which the
  owner removed. It's now optional, so Effects and UIFeel load again.
- **Towers use the owner's models** ([Towers](TOWERS.md)). The roster is now Pyromancer, Snowballer, Mortar, Farm,
  DJ Booth and Military Base, from `Assets.Towers`, and an upgrade swaps in that level's model. Every stat is in
  the tower's module in `Content.TowerDefense.Towers` (and `Content.TowerDefense.Units`), and none is read from
  attributes. New: `Shared.TowerDefense.Models`, `UnitService` (Hummers), Mortar shells that land after a flight,
  freeze hits, and a doc section on adding a tower. Starting cash is now $350 and wave bonuses are smaller, to fit
  the models' prices.
- **The template's `Main` HUD was removed by the owner.** `Client.Core.UI`, `Core.Notice`, `Core.Tooltip` and
  `Settings.SettingsMenu` now have `IgnoreLoader`, so the loader doesn't wait for `Main` forever. The game has no
  Settings menu, Notice or Tooltip until `Main` is back.
- Checked without a playtest: 0 compile failures, 95 aliased requires resolve, every level's model is found, and
  probes stood the models flush on ground and cliffs.

- **The game** ([Match](MATCH.md), [Towers](TOWERS.md), [Enemies](ENEMIES.md)): a map with a winding path and three
  height levels; seven towers with four levels, targeting modes and abilities; nine enemies with passives and
  abilities; endless waves that grow in size and strength with a boss every 10 waves; cash per kill and per wave;
  the base and game over; HUD, hotbar, placing preview and tower panel; inputs for keyboard, gamepad and touch.
  Checked without a playtest (compiles, aliases resolve, placement and waves probed in Edit mode).
- **Game Template installed** in the "Tower Defense" place: 12 items added, none kept. Saved data uses the DataStore
  `TowerDefenseData`. Checked without a playtest: every script compiles and all 58 aliased requires resolve.
- **Docs started**: this folder.
