# Tower Defense

A co-op tower defense game built on the [Game Template](../game-templates/game-template.md). Players place towers
on three height levels around a winding path, upgrade them and use their abilities, while endless waves of stronger
enemies walk to the base. The match is lost when the base is destroyed.

!!! info "Status"

    Built 2026-12-28. Checked without a playtest: every script compiles, every aliased require resolves, and the
    placement rules and wave builder were probed in Edit mode. Nothing is played yet; see [Next steps](NEXT_STEPS.md).

## At a glance

| | |
| --- | --- |
| Place | "Tower Defense": placeId `128406905074726`, universe `10796722876` |
| Built on | The [Game Template](../game-templates/game-template.md) (module loader, Packets, Scribe, settings, menus) |
| Saves | Scribe on ProfileStore, DataStore `TowerDefenseData` (`ProfileStoreIndex` in `Shared.Data`) |
| Code | `ServerScriptService.Modules.Systems.TowerDefense`, `ReplicatedStorage.Modules.Client.TowerDefense`, `ReplicatedStorage.Modules.Shared.TowerDefense`, `ReplicatedStorage.Content.TowerDefense` |
| Map | `Workspace.TowerDefense.Map`: `Placement` (heights), `Path`, `Waypoints`, `Blockers` (base, spawns) |
| UI | Built in Studio: `StarterGui.TowerDefense`, slot template `Assets.UI.Templates.TowerSlot`; inputs `ReplicatedStorage.Inputs.TowerDefense` |
| Assets | Source files (icons, images, models, marketing) in the owner's `Tower Defense/` folder next to this repository |

## Start here

| You want to… | Read |
| --- | --- |
| Work on the game as an AI agent | [CLAUDE.md](CLAUDE.md) |
| Write new code | [AI coding guide](AI_CODING_GUIDE.md) |
| Find a module | [Code map](CODE_MAP.md) |
| Write a system page | [Documentation authoring](DOC_TEMPLATE.md) |
| See what changed | [Changelog](CHANGELOG.md) |

## The game loop

1. **Get ready.** 25 seconds and $350 to place the first towers. Higher ground gives more range; some towers need it.
2. **Defend.** Each wave walks the path. Every kill pays every player.
3. **Grow.** Clearing a wave pays a bonus and Farms pay out. Upgrade towers (4 levels), set their targeting, use their
   abilities.
4. **Survive.** Waves grow bigger and stronger, with new enemies and a boss every 10 waves, until the base falls.
   Saved Coins are paid for every wave cleared.

## System guides

| Guide | Covers |
| --- | --- |
| [Match, cash and the base](MATCH.md) | `GameService`, `Cash`, states, countdowns and skipping, rewards, game over, the HUD |
| [Towers and placement](TOWERS.md) | `TowerService`, `Placement`, the six towers, adding a tower, heights, controls, attacking, abilities |
| [Enemies and waves](ENEMIES.md) | `EnemyService`, the nine enemies, passives and abilities, wave building, movement |
