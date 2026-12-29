# Code map

Where every module lives: the [Game Template](../game-templates/game-template.md#what-is-in-it) as installed on
2026-12-28, plus the tower defense systems.

## Tower defense

| Where | Holds |
| --- | --- |
| `ServerScriptService.Modules.Systems.TowerDefense.GameService` | Match flow, waves, rewards, the base, game over; runs every frame ([Match](MATCH.md)) |
| `…Systems.TowerDefense.EnemyService` | Enemies: spawn, move, damage, passives, abilities ([Enemies](ENEMIES.md)) |
| `…Systems.TowerDefense.TowerService` | Towers: place, upgrade, sell, target, attack, abilities ([Towers](TOWERS.md)) |
| `…Systems.TowerDefense.UnitService` | Military Base units (Hummers): drive up the path, ram, shoot |
| `…Systems.TowerDefense.RiftService` | The rift card vote ([Rift cards](RIFTS.md)) |
| `…Systems.TowerDefense.Cash` | Match cash in the player's `Cash` attribute |
| `ReplicatedStorage.Modules.Shared.TowerDefense.Placement` | Where a tower may stand (server and client) |
| `ReplicatedStorage.Modules.Shared.TowerDefense.Models` | Clones the owner's tower models and stands them on a spot |
| `ReplicatedStorage.Modules.Shared.TowerDefense.MatchClock` | Match time, which runs at the match speed |
| `ReplicatedStorage.Modules.Shared.TowerDefense.Mods` | The multipliers rift cards change |
| `ReplicatedStorage.Modules.Shared.TowerDefenseData` | Saved best wave and wins (Scribe fragment) |
| `ReplicatedStorage.Modules.Shared.Packets.TowerDefense`, `UnreliablePackets.TowerDefense` | The packets |
| `ReplicatedStorage.Modules.Client.TowerDefense.Hud` / `Build` / `TowerPanel` / `RiftCards` / `KeyHints` / `Visuals` | HUD, hotbar and placing, the selected tower, rift cards, key badges, effects (`Visuals` has `MeshFx` and `FightFx`) |
| `ReplicatedStorage.Content.TowerDefense.Config` / `Towers` / `Units` / `Enemies` / `Waves` / `Rifts` | Tuning and definitions; every tower stat |
| `ReplicatedStorage.Assets.Towers` | The owner's tower models, one per level, and the Hummer units |
| `ReplicatedStorage.Assets.TowerDefense` | Enemy models and the health bar (its old `Towers` folder is unused) |
| `ReplicatedStorage.Inputs.TowerDefense` | Input actions |
| `StarterGui.TowerDefense` | The whole interface ([Interface](UI.md)) |
| `ServerStorage.OldTowerDefenseUI` | Backup of the UI before Astral Rift; safe to delete |
| `Workspace.TowerDefense` | `Map` (Placement, Path, Waypoints, Blockers), `Towers`, `Units`, `Enemies`, `Effects`; match state attributes |

## From the template

| Where | Holds |
| --- | --- |
| `ReplicatedStorage.ModuleLoader` | The loader (off limits) |
| `ReplicatedStorage.config` | The game-wide settings table |
| `ReplicatedStorage..config`, `ServerScriptService..config` | Require aliases |
| `ReplicatedStorage.Modules.Shared` | Data (store `TowerDefenseData`), Packets, UnreliablePackets, Extensions, PlayerSettings, ReadOnly |
| `ReplicatedStorage.Modules.Client` | The template's Effects, Audio, Settings and Core menus |
| `ReplicatedStorage.Modules.Handlers`, `Helpers`, `Classes`, `Templates` | Shared helpers from the template |
| `ReplicatedStorage.Content` | Theme, Icons, Effects |
| `ReplicatedStorage.Assets` | Sounds, Vfx, UI, Models |
| `ServerScriptService.Modules.Services` | PlayerJoin, SettingsService, CmdrSetup |
| `ServerScriptService.Modules.Systems` | Effects, Combat |
