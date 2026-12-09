# Game Template asset

The framework every Mango Shark game shares, packed as one folder you install into a new place. It has no game
rules: no rounds, maps, guns, store or progression, and no gun code at all since 2026-12-08. Those come from the
game itself or from [separate systems](../systems/index.md).

!!! warning "New version waiting for its file"

    The 2026-12-08 version (no gun code, Scribe 2.9.0, require aliases, read-only client data) is built and tested in
    Studio but `GameTemplate.rbxm` here is still the 2026-11-27 file until the new one is saved and uploaded. See
    [Changes](#changes).

[Download GameTemplate.rbxm](GameTemplate.rbxm){ .md-button .md-button--primary }

## Install it in a new place

1. Open the new place in Studio (a Baseplate is fine) and make a Folder named `MangoShark` in `ServerStorage`.
2. Right-click that folder, **Insert from File…**, and pick `GameTemplate.rbxm`.
3. Open the command bar (**View → Command Bar**) in Edit mode and run:

    ```lua
    require(game.ServerStorage.MangoShark.GameTemplate.Install)()
    ```

4. Open `ReplicatedStorage.Modules.Shared.Data` and change `ProfileStoreIndex` to the new game's own DataStore name.
5. Save the place, then press Play. Output shows Scribe starting on the server and client with no errors. Don't set
   the workspace attribute `ScribeNoSave` in a place that was never published: with no saved data to read, that
   mode kicks the player.
6. If the installer lists a `.config` as kept, the place already had its own: copy the template's aliases into it
   ([Require aliases](#require-aliases)), or every `require("@...")` fails.

The installer prints `added N items, kept M of yours`. Items the place already has are **never overwritten**: they
are listed as "kept yours" and the template's copy stays in `ServerStorage.MangoShark.GameTemplate` to compare by
hand. Ctrl+Z undoes the install.

## What is in it

Every item goes to the same path in the new place.

| Where | Items | Job |
| --- | --- | --- |
| `ReplicatedStorage.ModuleLoader` | ModuleLoader, ParallelModuleLoader, actors | Requires every ModuleScript in the containers, then runs each one's `Init`, then `Start` |
| `ReplicatedStorage.config` | Empty settings table | Game-wide settings (`Services.PlayerJoin` requires it). Not the same as `.config` |
| `ReplicatedStorage..config`, `ServerScriptService..config` | Alias tables | Roblox's require-by-string aliases: `require("@Shared/Packets")` ([Require aliases](#require-aliases)) |
| `ReplicatedStorage.Modules.Packages` | Scribe 2.9.0 (data on ProfileStore), UI | Third-party: don't edit |
| `ReplicatedStorage.Modules.Utilities` | Packet, Signal, FastCast2, Cmdr, Zone, CameraShaker, Shime, NumberSpinner, KeycodeImages, EasyRagdoll, FormatNumber | Third-party: don't edit |
| `ReplicatedStorage.Modules.Shared` | `Data`, `Packets`, `UnreliablePackets`, `Extensions`, `PlayerSettings`, `ReadOnly` | Player data, every network message, extension points, keybinds and options |
| `ReplicatedStorage.Modules.Handlers` / `Helpers` / `Classes` | `StateHandler`, `AnimationHandler`, `HitPopup`; `TableHelpers`, `UIHelpers`; `Admins`, `HealthUI` | Player states, animations, hit numbers, admin list |
| `ReplicatedStorage.Modules.Client` | `Effects`, `Audio` (sound groups, volumes), `Settings` (menu, keybinds, options), `Core` (`Menus`, `UI`, `UIFeel`, `Notice`, `Tooltip`, `Peek`), `Interact.CustomPrompts`, `Combat.DamageFeedback` | Client framework: effects playback, the settings screen, menus, notices, damage flash |
| `ReplicatedStorage.Content` | `Effects` (Registry and Parts), `Theme`, `Icons` | Data: effects, UI colors and fonts, icons |
| `ReplicatedStorage.Assets` | The sounds and particles the template's effects use; UI row templates (`KeybindRow`, `VolumeRow`, `SliderRow`, `ToggleRow`, `NavButton`, `PromptCard`, `PromptStack`); an empty `Models` folder (effect part `Template` reads it, systems add to it) | Assets |
| `ServerScriptService.Start` | Script | Starts the loader on the server |
| `ServerScriptService.Modules.Services` | `PlayerJoin`, `SettingsService`, `CmdrSetup` (F2 command bar, with `Announce`) | Join setup, saving settings, admin commands |
| `ServerScriptService.Modules.Systems` | `Effects.EffectService`, `Combat.Combat`, `Combat.DamageLog` | Server effects, `Combat.ApplyHit` (damage, friendly fire, kill credit) |
| `ServerScriptService.Modules.Helpers` / `Utilities` | `TokenBucket`, `SetCollisionGroup`; `MuchachoHitbox`, `BehaviorTreeCreator` | Rate limits, collision groups, hitboxes, behavior trees |
| `StarterPlayer` | `StarterPlayerScripts.Start`, `StarterCharacterScripts.Health` | Starts the loader on the client; turns off default health regeneration |
| `ReplicatedFirst.UILoader` | LocalScript with the `Main` ScreenGui: `Settings`, `MenuButtons`, `Notice`, `NoticeBackdrop`, `Tooltip`, `Health`, `Mobile`, `HitPopup`, `DamageFX` | Moves the UI into PlayerGui |

## How it differs from Gun Game

| Module | Change in the template |
| --- | --- |
| `Shared.Data` | Only `Coins`, `Kills`, `Deaths` and the fragments. No skins, crates, store products or migrations. Skips ScribeFragment modules inside `ServerStorage`, so an asset waiting to be installed never adds data. `Data.Client` is read-only ([below](#client-data-is-read-only)) |
| `Shared.PlayerSettings` | Only the `Interact` and `Settings` keys, no options. Merges child ModuleScripts, so the Gun System adds its gun and movement keys and options |
| `Client.Core.UI` | Names no gun or movement buttons and no gun HUD, and has none of Siege's drone and camera feed, training panel or match HUD layout (841 lines down to 533). Systems add theirs with `UI.AddTouchButton` and `UI.AddWidget` |
| `Effects.Parts.Banner` | No Siege selection screen or drone feed placement: top of the screen, or just under the center on a phone |
| `Shared.Packets` | Only the `Effects`, `Combat`, `Settings` and `Example` groups. Merges child ModuleScripts (see below) |
| `Shared.UnreliablePackets` | Empty. Merges child ModuleScripts |
| `Content.Effects.Registry` | 12 general effects (`Hit`, `Explosion`, `Announcement`, the UI sounds, `Music`). Merges child ModuleScripts |
| `Services.CmdrSetup` | Only the `Announce` command. Gun commands come with the Gun System |
| Left out | Siege, matchmaking, lobby, classes, drones, NPCs, store, battle pass, progress, analytics, music, skins, breakables, soft walls |

## Adding systems without editing the template

A drop-in system adds to the template instead of changing it:

| To add | Do this | Example |
| --- | --- | --- |
| Packets | A child ModuleScript of `Shared.Packets` that returns `{ GroupName = { Name = Packet(...) } }` | `Shared.Packets.Guns` adds `Packets.Gun`, `Packets.Melee`, `Packets.Movement` |
| Unreliable packets | A child ModuleScript of `Shared.UnreliablePackets` that returns `{ Name = Packet(...) }` | `Shared.UnreliablePackets.Guns` |
| Effects | A child ModuleScript of `Content.Effects.Registry` that returns `{ EffectName = { ... } }` | `Content.Effects.Registry.Guns` |
| Saved data | A ModuleScript tagged `ScribeFragment` that returns `{ Template = { ... } }` | `Content.Guns.Loadouts` adds `Loadout` |
| Keys and options | A child ModuleScript of `Shared.PlayerSettings` that returns `{ Actions = { ... }, Options = { ... }, Fixed = { ... } }`. `Order` on an entry places it in the menu (lower first; the template's are 101 and up) | `Shared.PlayerSettings.Guns` adds Fire, Aim, Reload … and FOV, camera bob, hold-to-sprint |
| Touch buttons | `UI.AddTouchButton(name, { Side, X, Y, Size })` for a button built in `Main.Mobile` | `Client.Guns.GunTouchLayout` adds FIRE, AIM, RELOAD … |
| HUD on touch | `UI.AddWidget(name, { Touch, Boost, Bottom, Above, AboveBottom, OnLayout })` for a frame built in `Main` | The ammo box beside health, the weapon row above them |
| Rules between systems | `Shared.Extensions` points (`Any`, `Product`, `Fire`) | `Gun.PreventFire`, `Gun.Killed` |

Children are read in name order. A packet group, packet or effect name may only be used once: a repeat stops the
game at load with a message naming both.

## Require aliases

Modules require each other by alias, not by path (Roblox's require-by-string aliases, 2026-12):

```lua
local Packets = require("@Shared/Packets")
local EffectService = require("@Systems/Effects/EffectService")
```

The aliases live in ModuleScripts named `.config` that return `{ luau = { aliases = { ... } } }`. Roblox uses the
nearest `.config` above the requiring script, and a `.config` only reaches scripts in its own service, so there are
two. Paths are relative to the `.config`'s parent.

| Alias | Points at | In |
| --- | --- | --- |
| `@Modules`, `@Shared`, `@Client`, `@Handlers`, `@Helpers`, `@Classes`, `@Packages`, `@Utilities` | `ReplicatedStorage.Modules` and its folders | both |
| `@Content`, `@Assets` | `ReplicatedStorage.Content`, `ReplicatedStorage.Assets` | both |
| `@Server`, `@Systems`, `@Services`, `@ServerHelpers`, `@ServerUtilities` | `ServerScriptService.Modules` and its folders | `ServerScriptService` only |

- **Where aliases are not used:**
    - Scripts in `StarterPlayer`: they are copied out of it at runtime, away from any `.config`.
    - `ReplicatedFirst`: it runs before `ReplicatedStorage` arrives.
    - Requires that use `WaitForChild`.
    - The off-limits code: `ModuleLoader`, the `Start` scripts, `Packages/` and `Utilities/`.
- **Tested in Studio (2026-12-08):**
    - A `../ReplicatedStorage/...` path from a `ServerScriptService` `.config` works.
    - `@game/...` works in a `require`, but not as an alias's value.
    - A `.config` in `ReplicatedStorage` does not reach `ServerScriptService`.
- `ReplicatedStorage.config` (no dot) is a different module: the game's settings table.

## Client data is read-only

Scribe lets a client write its own copy of its data. The write stays on that client and the server never sees it, so
the copy quietly stops matching. The template blocks this: `Shared.Data` wraps `Data.Client` with `Shared.ReadOnly`.

- **Reads work:** `Get`, `Observe`, `Changed`, `Has`, `Find`, `Count`, `Min`, `Max`, `Active` and `Child`. `Child`
  returns another read-only node.
- **Scribe's client API works:** `WaitForData`, `Request`, the purchase and leaderboard calls, `GetShared`.
- **Writes error:** `Set`, `Increment`, `Update`, `Insert`, `Remove`, `Toggle`, calling a node, and looping over a node.
  So do `Batch`, `Raw`, `Mock` and `Stop`. Any method Scribe adds later is blocked too, unless it is on the allow list.
- **To change data,** the client asks the server: a packet the server checks, or `Data.Client.Request`.

Checked against Scribe 2.9.0, whose client node methods are listed in `Shared.ReadOnly`'s header.

## Rules every game keeps

These come from Gun Game's [AI coding guide](../Gun%20Game/AI_CODING_GUIDE.md) and apply to every game on the
template:

- **One loader.** Everything is a ModuleScript under a Folder in a loaded container. No new Scripts or LocalScripts.
- **The server decides.** Clients send intent through `Shared.Packets`; server systems check it and own the state.
- **Content is data.** Tuning numbers live in `ReplicatedStorage.Content`.
- **UI is built in Studio.** Scripts find and change UI, they don't build it. Every feature works with keyboard and
  mouse, gamepad and touch.
- **Systems don't name each other** when an extension point will do.
- **Require by alias** (`require("@Shared/Packets")`), not by path.
- **The client never writes its data.** It asks the server.

## Updating the template

The template was taken from Gun Game on 2026-11-27 and lives in that place at
`ServerStorage.MangoShark.GameTemplate`. When a shared module changes in Gun Game:

1. Copy the changed module over the template's copy at the same path. Gun Game's modules still require by path:
   change their requires to aliases, and keep the template's own changes (no gun code, read-only client data).
2. Right-click `ServerStorage.MangoShark.GameTemplate`, **Save to File…**, and save `GameTemplate.rbxm`.
3. Replace `game-templates/GameTemplate.rbxm` in this repository and add a line to [Changes](#changes).

!!! warning "Keep tags parked"

    CollectionService tags inside the asset are stored in a `MangoSharkTags` attribute instead of as real tags, so the
    running game never finds the copies (Gun Game's own `Shared.Data` would add a tagged `ScribeFragment` copy twice
    and stop). When you copy a tagged module into the asset, move its tags into that attribute. `Install` puts them back.

## Changes

| Date | Change |
| --- | --- |
| 2026-11-27 | First version, taken from Gun Game. 268 scripts; every one compiles. Installed from `GameTemplate.rbxm` into an empty Baseplate with the Gun System and played: player data loads, no errors in Output |
| 2026-12-08 | **No gun code.** The gun pieces moved out to the Gun System (see its [Changes](../systems/gun-system/index.md#changes)): `Client.Guns.Quality`; effect parts `MuzzleFlash`, `Shell`, `Impact`, `Dust`, `Debris`, `SpatialFootstep`; touch buttons FIRE, AIM, RELOAD, BASH, NADE, ABILITY, SPRINT, CROUCH; the Loadout menu button; the gun and movement keys and options. Comments that named guns were reworded. `Shared.PlayerSettings` merges child modules; `Client.Core.UI` gained `AddTouchButton` and `AddWidget`. **Scribe 2.9.0** (was 2.4.0). **Read-only client data** built into `Shared.Data`. **Require aliases** (two `.config` modules; 55 requires in 27 modules converted). **Fixed:** the template on its own failed to load `Client.Effects`, `Notice` and `UIFeel`, because effect parts `SpatialFootstep` and `Template` needed Gun System pieces (`Assets.Models` is now an empty folder in the template). The `Extensions` header now lists the points `Combat` really asks. **Checked:** 277 scripts compile; every alias resolves; installed into an empty Baseplate and played alone (no errors; the server added 5 coins and the client saw 5; client `Set`, `Increment`, a call, a loop and `Child().Set` were all refused; the Settings menu builds) and again with the gun additions (keys merge in Gun Game's order, no errors). **Not checked:** touch layout on a phone, the full Gun System on top. `GameTemplate.rbxm` not uploaded yet |
| 2026-12-08 | **Siege leftovers removed:** the Drone, DroneView, Scoreboard, Play, Party and ClassAbility keys and the drone gamepad keys (`Shared.PlayerSettings`); the drone and camera feed layout, training panel layout and `SiegeHUD` widgets (`Client.Core.UI`); the `DroneButton` and `CameraButton` touch buttons; the Banner's selection-screen and feed placement. **Checked:** every script compiles, and the template plus the gun additions install with nothing kept and load with no errors. **Not checked:** the touch layout on a phone |
