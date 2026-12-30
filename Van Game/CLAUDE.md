# CLAUDE.md: Van Game (Roblox place "Sell Stuff to Kids")

Context for Claude working on this project. Next, read the guide for the system you touch. Open the others when the
task needs them: the [AI coding guide](AI_CODING_GUIDE.md) for new code, the [code map](CODE_MAP.md) to find a module,
and [For AI agents](../ai-agents.md) for the rules every Mango Shark game shares.

## The project

- **What it is:** a co-op road trip in a van that is also a shop, 1 to 4 players, first person. The place name and the
  title "Van Trip" are both placeholders. placeId `99856361481779`, universe `10793222523`.
- **Built on:** the [Game Template](../game-templates/game-template.md), with its combat and UI removed: only the single
  loader, the libraries and Scribe were kept.
- **How you work on it:** in Roblox Studio, through the Studio tools. There is no local source tree.
- **Docs:** the `Van Game/` folder of `099ersf2/Mango-Shark-Documentation`.

## Hard rules

1. **Loading:** everything loads through `ReplicatedStorage.ModuleLoader`. Never add a Script or LocalScript. Client
   modules get `ClientOnly`. `Start` runs one module after another, so never yield in it: use `task.spawn`.
2. **Code style:** `--!strict`, a `--[[ ]]` header, typed functions, `UPPER_CASE` constants at the top.
3. **UI:** built in Studio under `StarterGui`, never by scripts while the game runs. Building it once in Edit mode counts.
4. **Trust:** the server decides; clients send intent only. The one exception is the driver's own van, which the server
   checks ([Security](SECURITY.md)).
5. **Networking:** only through `Shared.Packets` / `Shared.UnreliablePackets`, one child module per department.
6. **Tuning numbers** live in `ReplicatedStorage.Content`. Require modules by alias: `require("@Shared/Packets")`.
7. **Inputs:** every feature works on keyboard and mouse, gamepad and touch. Actions are in `ReplicatedStorage.Input`.
8. **The owner builds the models.** Never make structures, the real van or item models. Give a marker, a placeholder and
   a checker instead ([Building structures and the van](STRUCTURES.md)).
9. **Off limits:** `ModuleLoader`, the `Start` scripts, `Packages/`, `Utilities/`, the owner's loose models in Workspace.
10. **Publishing:** never publish or save the place without the user asking.
11. **Docs, every change:** the system page, `CHANGELOG.md`, `NEXT_STEPS.md`, then `mkdocs build --strict`.
12. **Tone:** candy is one product among many. Customers are townspeople of all ages. Never "free candy", nothing that
    invites children into the van. Fights are cartoonish: stars, no blood.
13. **Privacy:** treat the user's personal details as private.

## How the user wants you to work

- Verify with numbers in a playtest, and report what you checked and what you didn't.
- Decide and flag instead of asking many questions.
- At most five agents, and only when the user asks for agents. Otherwise work inline.
- Ask before stopping a playtest the user may be playing in. Use Studio's `screen_capture` only.

## Key facts you'll need

- **Trip facts** (cash, phase, city, distance) are attributes behind `Shared.TripState`. Only the server writes them.
- **Money** changes only in `Systems.Trip.Wallet`.
- **Fuel** is measured in studs of driving.
- **People aboard are part of the van's body.** Check `VanService.IsAboard(player)` before you move or anchor a
  character, or the whole van moves with it.
- **Rebuilding the van** keeps the model and replaces everything in it. Read its parts again after `Van.Rebuilt`.
- **Saved data:** use `PlayerData.Get(player)`, which is nil while a save loads. `Data.Server.Get` throws.
- **Prompts** need `Style = Custom`, or two pictures are drawn.

## Testing in Studio

- Play goes straight into a trip. Workspace attributes: `TripSeed` (number) fixes the road, `StudioLobby = true` starts
  in the lobby, `ScribeNoSave = true` saves nothing. Remove them afterwards.
- Command-bar and execute-Luau code gets its own copy of every module, so it can't see the running game's state. Use
  attributes, packets, or a temporary module that offers a `BindableFunction`. Delete it afterwards.
- `screen_capture` leaves out every `BillboardGui` with `AlwaysOnTop`. Prompts, order bubbles and cash popups are missing
  from pictures but are there in the game.
- A `ProximityPrompt` only shows while the camera faces it.
