# CLAUDE.md: Iron Man [Suits]

Context for Claude working on this project. Next, read the guide for the system you touch, from the
[overview](index.md#system-guides). Open the others when the task needs them: the [AI coding guide](AI_CODING_GUIDE.md)
for new code, the [code map](CODE_MAP.md) to find a module, and [For AI agents](../ai-agents.md) for the rules every
Mango Shark game shares.

## The project

- **What it is:** a hero fighting game on Roblox, "Iron Man [Suits]": placeId `126315812086428`, universe `10796055433`.
- **Built on:** the [Game Template](../game-templates/game-template.md), with require aliases. No separate systems are
  installed.
- **How you work on it:** in Roblox Studio, through the Studio tools. Other people and their agents edit the same
  place: re-read a module right before you edit it.
- **Docs:** the `Iron Man Suits/` folder of `099ersf2/Mango-Shark-Documentation`.

## Hard rules

1. **Loading:** everything loads through `ReplicatedStorage.ModuleLoader` (`:Init()`, then `:Start()`). Never add a Script
   or LocalScript. Client modules get the `ClientOnly` attribute.
2. **Networking:** only through `Shared.Packets`. One child module per system, for example `Shared.Packets.Dread`.
3. **Trust:** the client shows its own attack at once; the server decides what it hit and rate limits every packet.
4. **Tuning numbers** live in `ReplicatedStorage.Content`, one module per hero.
5. **Damage** goes through `WeaponService` or `Combat.ApplyHit`, never `Humanoid:TakeDamage` directly. Otherwise armor,
   blocking and the hitbox view miss it.
6. **UI:** built in Studio in `StarterGui`. Scripts find it, fill it and clone templates. Colors and tiles come from
   `Client.UI.AbilityHud`, icons from `Client.UI.Kit.Icon`.
7. **Inputs:** Input Action System actions in `ReplicatedStorage.Input`, with a keyboard and a gamepad binding. Touch
   comes from the hero's tiles.
8. **Each hero has its own sounds**, in `Assets.<Hero>.Sounds` through `Content.FormSounds`. Don't reuse the power suit's.
   New sounds come from Roblox's own licensed library.
9. **Wording:** no "magic" or "dark magic" anywhere in the game. It is energy, lightning or technology.
10. **Off limits:** `ModuleLoader`, the `Start` scripts, `Packages/`, `Utilities/`. Look before you delete anything you
    didn't make.
11. **Publishing:** never publish without the user asking.
12. **Docs, every change:** the system page, [Changelog](CHANGELOG.md), [Next steps](NEXT_STEPS.md), then
    `mkdocs build --strict`.
13. **Privacy:** treat the user's personal details as private.

## Choices the user made

Don't bring these back:

- Dashing and rolling with the power suit.
- F to fly: flying is a double jump, for the power suit and for Thor.
- Tricks and the web bridge for the Weaver.
- Roblox's shift lock and its cursor (`StarterPlayer.EnableMouseLockOption` is false).

And keep these:

- The power suit's top speed is 150 mph (239.6 studs per second).
- The helmet display keeps its own look when the rest of the UI changes.
- On phones the most used buttons sit closest to the jump button.

## Testing in Studio

- Wait until the character exists and the player has the attribute `_ModulesLoaded` before you do anything.
- Change by code from the client: `Packets.<Hero>.Act:Fire("Change", Vector3.zAxis)` (the Titan and the Weaver take a
  number as well). The suit is `Packets.Suit.Act:Fire("Recall", Vector3.zero, Vector3.zAxis)`. The hero is ready when
  the player attribute with its name is `"On"`.
- Press an ability with its action: `ReplicatedStorage.Input.<Context>.<Action>:Fire(true)`, then `:Fire(false)`.
- Test each hero from a fresh spawn. Leftover state and cooldowns give false results.
- Robots skip a character with a `ForceField`, so take it off before you measure their damage. If your test heals the
  player on every hit, they can't die either.
- `require` from execute Luau gives you a fresh copy of a module, not the running one. Read live state from attributes
  and instances.
- Turn on [`hitboxes`](ADMIN.md#hitboxes) to see what the server checked.
- The user may be playing in the same playtest. Ask before stopping one you didn't start.
