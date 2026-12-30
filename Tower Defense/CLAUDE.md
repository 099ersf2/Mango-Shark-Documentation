# CLAUDE.md: Tower Defense (Roblox place "Tower Defense")

Context for Claude working on this project. Next, read the guide for the system you touch. Open the others when the
task needs them: the [AI coding guide](AI_CODING_GUIDE.md) for new code, the [code map](CODE_MAP.md) to find a module,
and [For AI agents](../ai-agents.md) for the rules every Mango Shark game shares.

## The project

- **What it is:** a co-op tower defense game with endless waves. The place is "Tower Defense": placeId `128406905074726`, universe
  `10796722876`.
- **Built on:** the [Game Template](../game-templates/game-template.md), installed 2026-12-28. No separate systems are
  installed.
- **How you work on it:** in Roblox Studio, through the Studio tools. There is no local source tree. Source assets
  (icons, images, models, marketing) are in the owner's `Tower Defense/` folder next to this repository; you may
  upload assets from there.
- **Docs:** the `Tower Defense/` folder of `099ersf2/Mango-Shark-Documentation`.

## Hard rules

1. **Loading:** everything loads through `ReplicatedStorage.ModuleLoader`. Never add a Script or LocalScript. Client
   modules get `ClientOnly`.
2. **Code style:** `--!strict`, a `--[[ ]]` header, typed functions, `UPPER_CASE` constants at the top.
3. **UI:** built in Studio under `ReplicatedFirst.UILoader.TowerDefense` (the owner removed the template's `Main`) or as templates in `Assets.UI.Templates`, never by
   scripts while the game runs. Building it once in Edit mode with execute Luau counts.
4. **Trust:** the server decides; clients send intent only.
5. **Networking:** only through `Shared.Packets` / `Shared.UnreliablePackets`. A system adds its own group as a child
   ModuleScript of `Packets`.
6. **Tuning numbers** live in `ReplicatedStorage.Content`. Require modules by alias: `require("@Shared/Packets")`.
   `Data.Client` is read-only; the client asks the server to change its data.
7. **Inputs:** every feature works on keyboard and mouse, gamepad and touch.
8. **Off limits:** `ModuleLoader`, the `Start` scripts, `Packages/`, `Utilities/`, and the owner's models
   (`ReplicatedStorage.Assets.Towers`, `Assets.Units`, `Assets.Models`: the game clones them, never edits them).
9. **Publishing:** never publish without the user asking.
10. **Docs, every change:** the system page, `CHANGELOG.md`, `NEXT_STEPS.md`, then `mkdocs build --strict`.
11. **Privacy:** treat the user's personal details as private.

## How the user wants you to work

- Do the work inline. Don't spawn sub-agents.
- Verify with numbers in a playtest, and report what you checked and what you didn't.
- Ask before stopping a playtest the user may be playing in. Use Studio's `screen_capture` only.

## Map of the code

| Area | Where |
| --- | --- |
| Server systems | `ServerScriptService.Modules.Systems.TowerDefense.*`: GameService, EnemyService, TowerService, UnitService, Cash |
| Client | `ReplicatedStorage.Modules.Client.TowerDefense.*`: Hud, Build, TowerPanel, Visuals |
| Shared | `ReplicatedStorage.Modules.Shared.*`: Packets (+ `Packets.TowerDefense`), UnreliablePackets (+ `TowerDefense`), `TowerDefense.Placement`, `TowerDefense.Models`, Data |
| Content | `ReplicatedStorage.Content.TowerDefense.*`: Config, Towers, Units, Enemies, Waves |

## Key facts you'll need

- **Damage:** `Combat.ApplyHit(humanoid, dmg, { Attacker, Item })`. Every death fires `Combat.Death`.
- **Enemies don't use Humanoids or Combat:** `EnemyService.Damage(enemy, amount, pierce, source)` deals damage;
  towers find enemies with `EnemyService.InRange`.
- **Tower stats** are only in `Content.TowerDefense.Towers` (one module per tower); never read stats from model
  attributes. Models are `Assets.Towers.<ModelFolder>.<Level.Model>`.
- **Placement** is one shared check, `Shared.TowerDefense.Placement.Check`; change the rules there only.
- **Saved data:** DataStore `TowerDefenseData`. New fields go in a module tagged `ScribeFragment`, never in
  `Shared.Data` itself.

## Testing in Studio

- Command-bar and execute-Luau code gets its own copy of every module; reach live state through attributes or a
  temporary Script.
- Before **every** Play that changes saved data, check that `ScribeNoSave` is `true`. Someone else in the place can clear it
  between two tests, and then the test changes your real save.
- Leave `ScribeNoSave` off in a place that was never published: it kicks the player.
