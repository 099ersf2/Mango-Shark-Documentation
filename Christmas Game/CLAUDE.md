# CLAUDE.md: Christmas Game (Roblox place "New Game")

Context for Claude working on this project. Read it before doing anything. Read
[For AI agents](../ai-agents.md) for the rules every Mango Shark game shares, then the
[AI coding guide](AI_CODING_GUIDE.md), the [code map](CODE_MAP.md) and the guide for the system you touch.

## The project

- **What it is:** a co-op Christmas tree lot tycoon. The place is "New Game": placeId `121025983730234`, universe
  `10779702393`.
- **Built on:** the [Game Template](../game-templates/game-template.md), installed before 2026-11-29. No separate
  systems are installed (the template's gun-related modules are leftovers and may be removed by other developers).
- **How you work on it:** in Roblox Studio, through the Studio tools, in **Team Create**: another developer edits
  the same place at the same time. Re-read a module right before you edit it.
- **Docs:** the `Christmas Game/` folder of `099ersf2/Mango-Shark-Documentation`.

## Hard rules

1. **Loading:** everything loads through `ReplicatedStorage.ModuleLoader`. Never add a Script or LocalScript. Client
   modules get the `ClientOnly` attribute.
2. **Code style:** `--!strict`, a `--[[ ]]` header that is the module's contract, typed functions, `UPPER_CASE`
   constants at the top. A statement can't start with `;(` right after `then`, `do` or a function header: assign to
   a local first.
3. **UI:** built in Studio in `ReplicatedFirst.UILoader.Lot` or as templates in `ReplicatedStorage.Assets.TreeLot.Templates`.
   Scripts find, fill and clone UI; they don't build screens.
4. **Trust:** the server decides; clients send intent with `Packets.Lot.Action(name, args)` and the server checks
   every argument.
5. **Networking:** only through `Shared.Packets`. The lot's packets are the `Lot` group in
   `Shared.Packets.TreeLot`.
6. **Tuning numbers** live in `ReplicatedStorage.Content.TreeLot`.
7. **Inputs:** every feature works on keyboard and mouse, gamepad and touch (Input Action System contexts in
   `ReplicatedStorage.Inputs`).
8. **Use the owner's models** in `ReplicatedStorage.Assets.Models` (trees, bundles, turkeys, houses, car, truck).
   Search the place before building any model yourself.
9. **Off limits:** `ModuleLoader`, the `Start` scripts, `Packages/`, `Utilities/`, and the owner's models.
10. **Publishing:** never publish without the user asking.
11. **Saves are the players' lots.** Never write to, restore or delete a save that isn't a test lot you made
    without the user saying so. DataStore writes don't work from Edit mode: run them from a playtest server.
12. **Docs, every change:** the system page, [Changelog](CHANGELOG.md), [Next steps](NEXT_STEPS.md), then
    `mkdocs build --strict`.
13. **Privacy:** treat the user's personal details as private.

## How the user wants you to work

- Address the user as **Dragon** at the start of every message.
- Do the work inline. Don't spawn sub-agents.
- Verify with numbers in a playtest, and report what you checked and what you didn't.
- Ask before stopping a playtest the user may be playing in. Use Studio's `screen_capture` only.
- Copy the layout and features of reference videos and screenshots the user sends, but with this game's own look
  and wording.

## Map of the code

| Area | Where |
| --- | --- |
| Server systems | `ServerScriptService.Modules.Systems.TreeLot.*`: LotService, SaveStore, Plot, Display, Supply, Customers, Staff, Turkeys, DecorService, Quests, Shop, Npc, Traffic |
| Client | `ReplicatedStorage.Modules.Client.TreeLot.*`: State, Hud, Saves, Manager, Panels, Carry, Decorate, Aim, CustomerTags, Views, Sfx, Fit, Contrast, ActionButtons, Shop, LotName |
| Shared | `ReplicatedStorage.Modules.Shared.TreeLot.*`: Models, PlotRules; `Shared.Packets.TreeLot` |
| Content | `ReplicatedStorage.Content.TreeLot.*`: Trees, Land, Economy, Customers, Staff, Turkeys, Decor, Quests, Shop, Style, Icons |
| UI | `ReplicatedFirst.UILoader.Lot`, `ReplicatedStorage.Assets.TreeLot.Templates`, `ReplicatedStorage.Assets.TreeLot.Sounds` |
| Plots | `Workspace.Lots.Lot1` â€¦ `Lot4`; the road is `Workspace.World.Road*` |

## Key facts you'll need

- **One lot table per open plot.** `LotService.Get(player)` gives it. Other systems add fields to it in `Load`
  hooks and send state to clients in `Snapshot` hooks. See [Lots, saves and co-op](LOTS_AND_SAVES.md).
- **Money and ratings:** always `LotService.Spend`, `LotService.Earn`, and `LotService.Score` / `SetLive` for the rating, so stats and the HUD
  stay right.
- **Player actions:** `LotService.Action(name, fn)` on the server, `State.Action(name, args)` on the client. The
  full list is in [Packets and actions](api/packets.md).
- **Plot changes for upgrades** need no code: `ShowWhen` / `HideWhen` attributes. See
  [Plot and upgrades](PLOT.md#changing-the-plot-for-upgrades).
- **Sounds:** `LotService.Sound(lot, name, at?)` on the server, `Sfx.Play(name)` on the client.

## Testing in Studio

- Command-bar and execute-Luau code gets its **own copy of every module**: requiring `LotService` there gives an
  empty copy. Read live state from instances and attributes, or fire packets from the client
  (`Packets.Lot.Start:Fire(saveId, "Lot3")`).
- Use a test lot of your own (make one with `Packets.Lot.Create:Fire("Test", "Solo")`); don't open the user's lots.
- Another developer may stop or start playtests while you work. Check `get_studio_state` before reading the
  Client or Server data model.
