# CLAUDE.md: Racing Game (Roblox place "Race")

Context for Claude working on this project. Read the page for the system you touch, the [code map](CODE_MAP.md) to find a
module, and [For AI agents](../ai-agents.md) for the rules every Mango Shark game shares.

## Hard rules

1. **Loading:** everything loads through `ReplicatedStorage.ModuleLoader`. Never add a Script or LocalScript. Client modules
   get the attribute `ClientOnly = true`, or the server loads them too and fails.
2. **Code style:** `--!strict`, a `--[[ ]]` header, constants at the top.
3. **Networking:** only through `Shared.Packets.Vehicles` and `Shared.UnreliablePackets.Vehicles`.
4. **Trust:** driving runs on the driver's device; the server owns seats, parts, saves and the speed check.
5. **Numbers** live in `ReplicatedStorage.Content.Vehicles`.
6. **Inputs:** everything works on keyboard and mouse, gamepad and touch.
7. **UI:** use `CarKit` and the look in [UI](UI.md). Show a picture of a new screen and get a yes before building it.
8. **Off limits:** `ModuleLoader`, the `Start` scripts, `Packages/`, `Utilities/`.
9. **Publishing:** never without the user asking.
10. **More than one editor** works in this place at once. Re-read a script just before changing it.

## Testing in Studio

- Leave the workspace attribute `ScribeNoSave` off: it kicks the player. Studio has no access to saves in this place, so a
  playtest can't change them.
- Never `require` a game module from execute Luau during play.
- Put the car in the garage from the client: `car:PivotTo(CFrame.new(-82, 2.8, -86) * CFrame.Angles(0, math.pi, 0))`.
