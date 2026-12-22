# CLAUDE.md starter

Copy the block below into a new game's folder as `CLAUDE.md`, then replace every `<…>`. The rules without a `<…>`
come with the [Game Template](game-template.md) and stay as they are. Gun Game's
[CLAUDE.md](../Gun%20Game/CLAUDE.md) is a filled-in example.

````markdown
# CLAUDE.md: <Game name> (Roblox place "<place name>")

Context for Claude working on this project. Next, read the guide for the system you touch. Open the others when the
task needs them: the [AI coding guide](AI_CODING_GUIDE.md) for new code, the [code map](CODE_MAP.md) to find a module,
and [For AI agents](../ai-agents.md) for the rules every Mango Shark game shares.

## The project

- **What it is:** <one sentence>. The place is "<place name>": placeId `<id>`, universe `<id>`.
- **Built on:** the [Game Template](../game-templates/game-template.md), installed <date>, plus
  <the separate systems installed, for example the [Gun System](../systems/gun-system/index.md)>.
- **How you work on it:** in Roblox Studio, through the Studio tools. There is no local source tree.
- **Docs:** the `<Game folder>/` folder of `099ersf2/Mango-Shark-Documentation`.

## Hard rules

1. **Loading:** everything loads through `ReplicatedStorage.ModuleLoader`. Never add a Script or LocalScript. Client
   modules get `ClientOnly`.
2. **Code style:** `--!strict`, a `--[[ ]]` header, typed functions, `UPPER_CASE` constants at the top.
3. **UI:** built in Studio under `StarterGui.Main` or as templates in `Assets.UI.Templates`, never by
   scripts while the game runs. Building it once in Edit mode with execute Luau counts.
4. **Trust:** the server decides; clients send intent only.
5. **Networking:** only through `Shared.Packets` / `Shared.UnreliablePackets`. A system adds its own group as a child
   ModuleScript of `Packets`.
6. **Tuning numbers** live in `ReplicatedStorage.Content`. Require modules by alias: `require("@Shared/Packets")`.
   `Data.Client` is read-only; the client asks the server to change its data.
7. **Inputs:** every feature works on keyboard and mouse, gamepad and touch.
8. **Off limits:** `ModuleLoader`, the `Start` scripts, `Packages/`, `Utilities/`, <game-specific systems>.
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
| Server systems | `ServerScriptService.Modules.Systems.*`: <list> |
| Client | `ReplicatedStorage.Modules.Client.*`: <list> |
| Shared | `ReplicatedStorage.Modules.Shared.*`: Packets, Extensions, Data, PlayerSettings |
| Content | `ReplicatedStorage.Content.*`: Effects.Registry, Theme, Icons, <list> |

## Key facts you'll need

- **Damage:** `Combat.ApplyHit(humanoid, dmg, { Attacker, Item })`. Every death fires `Combat.Death`.
- **Saved data:** new fields go in a module tagged `ScribeFragment`, never in `Shared.Data` itself.
- <game-specific facts>

## Testing in Studio

- Command-bar and execute-Luau code gets its own copy of every module; reach live state through attributes or a
  temporary Script.
- Leave `ScribeNoSave` off in a place that was never published: it kicks the player.
````
