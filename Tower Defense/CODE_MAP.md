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
| `ReplicatedStorage.Modules.Shared.TowerDefense.Perks` | What a player's [skill tree](SKILLS.md) gives them (server and client) |
| `ServerScriptService.Modules.Systems.Lobby.SkillService` | Loads and sells skill tree levels |
| `ServerScriptService.Modules.Systems.Admin` | Admin tools: AdminService, SaveEdits, MatchAdmin, AdminLog ([Admin tools](ADMIN.md)) |
| `ReplicatedStorage.Modules.Client.Core.Admin` | Cmdr on the client and the admin panel; its UI is `ServerStorage.AdminUI` |
| `…Systems.TowerDefense.ShopService` | Unlocks towers, pays Infinite Shards, pass boosts ([Shop](SHOP.md)) |
| `ReplicatedStorage.Modules.Client.Lobby.Store` / `StoreShop` / `StoreInventory` / `StoreCards` / `StorePrice` / `StoreConfirm` | The shop and the inventory, [buying](SHOP.md#buying) |
| `…Systems.TowerDefense.DailyService` | Gives [daily rewards](DAILY.md), saves worn skins, uses up boosts |
| `ReplicatedStorage.Modules.Client.Lobby.DailyRewards` | The daily rewards screen, its reveal and pop-up |
| `ReplicatedStorage.Content.TowerDefense.Daily` / `Skins` | The 28 rewards; the tower skins |
| `ReplicatedStorage.Modules.Shared.DailyData` | Saved day, boosts and skins (Scribe fragment) |
| `…Systems.TowerDefense.ProfileService` | Counts what players do in a match for their [profile](PROFILE.md), checks what they wear |
| `ReplicatedStorage.Modules.Client.Lobby.Profile` / `Portrait` | The profile screen; the moving picture, border and effect |
| `ReplicatedStorage.Modules.Client.Lobby.Leaderboards` | Fills the two boards in the lobby |
| `ReplicatedStorage.Content.TowerDefense.Profile` / `ProfileArt` | What there is to collect and how; where its art is |
| `ReplicatedStorage.Modules.Shared.ProfileData` / `TowerDefense.ProfileText` | Saved profile (Scribe fragment); its lists as text |
| `ReplicatedStorage.Modules.Client.Lobby.LiveArt` | The moving layers of the Anime Infinites' cards |
| `ReplicatedStorage.Modules.Client.Lobby.LiveFrame` | The rays, comets, embers and halo around Infinite cards and the featured banner |
| `ReplicatedStorage.Modules.Client.Lobby.InfiniteUnlock` | The [cutscene](SHOP.md#unlock-cutscene) of unlocking an Infinite tower |
| `ReplicatedStorage.Modules.Client.Lobby.PassUnlock` | The [cutscenes](SHOP.md#pass-cutscenes) of getting VIP, 2X Coins and 2X XP |
| `ReplicatedStorage.Modules.Client.Lobby.PackClaim` | The [animation](SHOP.md#pack-animation) of bought Coins and Shards, and CLAIM |
| `ReplicatedStorage.Modules.Client.Lobby.Cutscene` | The stage both use: sound, SKIP and CONTINUE, confetti, fireworks, titles |
| `ReplicatedStorage.Modules.Client.Core.Backdrop` | Moving backgrounds ([Interface](UI.md#moving-backgrounds)) |
| `ReplicatedFirst.TravelTunnel` | The flight on the travel screen ([Interface](UI.md#the-travel-screen)) |
| `ReplicatedStorage.Modules.Client.TowerDefense.MatchIntro` | The [match enter screen](UI.md#the-match-enter-screen) |
| `ReplicatedStorage.Modules.Client.Core.VipNames` | Gold chat name for VIP |
| `ReplicatedStorage.Content.TowerDefense.Shop` / `ShopArt` | What is sold and tower prices; the pictures |
| `ReplicatedStorage.Modules.Shared.ShopData` | Saved shards, owned towers and loadouts (Scribe fragment) |
| `ReplicatedStorage.Modules.Shared.TowerDefenseData` | Saved best wave and wins (Scribe fragment) |
| `ReplicatedStorage.Modules.Shared.Packets.TowerDefense`, `UnreliablePackets.TowerDefense` | The packets |
| `ReplicatedStorage.Modules.Client.TowerDefense.Hud` / `Build` / `TowerPanel` / `Picker` / `Layout` / `RiftCards` / `KeyHints` / `Visuals` | HUD, hotbar and placing, the selected tower, which tower a click meant, phone sizes, rift cards, key badges, effects (`Visuals` has `MeshFx` and `FightFx`) |
| `ReplicatedStorage.Modules.Client.Core.Music` | The background [music](MATCH.md#music); its songs are in `Assets.Sounds.Music` |
| `ReplicatedStorage.Content.TowerDefense.Config` / `Towers` / `Units` / `Enemies` / `Waves` / `Rifts` | Tuning and definitions; every tower stat |
| `ReplicatedStorage.Assets.Towers` | The owner's tower models, one folder per tower, one model per level |
| `ReplicatedStorage.Assets.Units` | The owner's unit models: `Hummer`, and the unused `Car` drivers |
| `ReplicatedStorage.Assets.Enemies` | One slime model per enemy `Id` |
| `ReplicatedStorage.Assets.UI.Templates` | Cloned UI: `TowerSlot`, `EnemyBar` and the template's own |
| `ReplicatedStorage.Assets.Vfx` / `Sounds` | Effects and their meshes; sounds |
| `ReplicatedStorage.Inputs.TowerDefense` | Input actions |
| `ReplicatedFirst.UILoader` | The whole interface ([Interface](UI.md)) |
| `ServerStorage.OldTowerDefenseUI`, `AstralRiftFirstUI` | Older versions of the UI; safe to delete |
| `ServerStorage.Retired.TowerMenu` | The old TOWERS panel, replaced by the inventory; safe to delete |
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
