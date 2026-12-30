# Tower Defense

A co-op tower defense game built on the [Game Template](../game-templates/game-template.md). Players place towers
on three height levels around a winding path, upgrade them and use their abilities, while 30 waves of stronger and
stronger enemies walk to the base. Its theme is a multiverse: every tower comes from its own universe. The match is
lost when the base is destroyed.

!!! info "Status"

    Playable. Short solo matches played in Studio 2026-12-29; still open: [Next steps](NEXT_STEPS.md).

## At a glance

| | |
| --- | --- |
| Place | "Tower Defense": placeId `128406905074726`, universe `10796722876` |
| Built on | The [Game Template](../game-templates/game-template.md) (module loader, Packets, Scribe, settings, menus) |
| Saves | Scribe on ProfileStore, DataStore `TowerDefenseData` (`ProfileStoreIndex` in `Shared.Data`) |
| Code | `ServerScriptService.Modules.Systems.TowerDefense`, `ReplicatedStorage.Modules.Client.TowerDefense`, `ReplicatedStorage.Modules.Shared.TowerDefense`, `ReplicatedStorage.Content.TowerDefense` |
| Map | `Workspace.TowerDefense.Map`: `Placement` (heights), `Path`, `Waypoints`, `Blockers` (base, spawns) |
| UI | Built in Studio: `ReplicatedFirst.UILoader`, slot template `Assets.UI.Templates.TowerSlot`; inputs `ReplicatedStorage.Inputs.TowerDefense` |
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

1. **Get ready.** 30 seconds and $350 to place the first towers. Higher ground gives more range; some towers need it.
2. **Defend.** Each wave walks the path. Every kill pays every player.
3. **Grow.** Clearing a wave pays a bonus and Farms pay out. Upgrade towers (4 or 5 levels), set their targeting, use their
   abilities.
4. **Bend the rules.** Every few waves a rift opens and players vote for a [card](RIFTS.md).
5. **Survive.** Waves grow bigger and stronger, with new enemies and a boss every 10 waves. Clearing wave 30
   wins; then you can keep going in endless mode.
   Saved Coins are paid for every wave cleared.

## System guides

| Guide | Covers |
| --- | --- |
| [Match, cash and the base](MATCH.md) | `GameService`, `Cash`, states, countdowns and skipping, rewards, game over, the HUD |
| [Towers and placement](TOWERS.md) | `TowerService`, `Placement`, the towers, adding a tower, heights, controls, attacking, abilities |
| [Enemies and waves](ENEMIES.md) | `EnemyService`, the enemies and bosses, passives and abilities, wave building, movement |
| [Rift cards](RIFTS.md) | `RiftService`, the cards, voting, multipliers |
| [Skill tree](SKILLS.md) | `SkillService`, `Perks`, permanent upgrades bought with Coins |
| [Admin tools](ADMIN.md) | `AdminService`, the admin panel (F4) and the commands (F2) |
| [Shop, inventory and Infinite towers](SHOP.md) | `ShopService`, unlocking towers, Infinite Shards, Robux items |
| [Daily rewards and skins](DAILY.md) | `DailyService`, the 28 rewards, boosts, tower skins |
| [Profile and leaderboards](PROFILE.md) | `ProfileService`, pictures, borders, effects, match history, the lobby boards |
| [Sounds and art](SOUNDS_AND_ART.md) | The music and sounds to play, and the SVG drawings |
| [Interface](UI.md) | The Astral Rift look, the parts of the UI, key badges |
