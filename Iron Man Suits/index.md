# Iron Man [Suits]

A hero fighting game. Players pick one of seven powers, each with its own body, abilities, sounds and finisher, and
fight other players, waves of robots, or one opponent of their choice in a city.

!!! info "Status"

    Current. Last verified: 2026-12-28, Roblox Studio playtests with one player on keyboard. Phones, controllers and
    fights between two real players are **not verified**; see [Next steps](NEXT_STEPS.md). These pages describe the
    place in Studio, which is ahead of the published game: see [Changelog](CHANGELOG.md#not-published-yet).

## At a glance

| | |
| --- | --- |
| Place | "Iron Man [Suits]": placeId `126315812086428`, universe `10796055433`, owned by a group |
| Built on | The [Game Template](../game-templates/game-template.md) (module loader, Packets, Scribe, settings, Cmdr), with [require aliases](../game-templates/game-template.md#require-aliases) |
| Code | `ServerScriptService.Modules.Systems.*` and `ReplicatedStorage.Modules.Client.*`, one folder per hero |
| Tuning | `ReplicatedStorage.Content`, one module per hero |
| Models and sounds | `ReplicatedStorage.Assets`, one folder per hero |
| Inputs | `ReplicatedStorage.Input` (Input Action System), one context per hero |
| UI | Built in Studio in `StarterGui` |

## The game loop

1. **Pick a power.** M or the yellow tile opens the menu. See [Heroes and controls](HEROES.md).
2. **Fight.** Robots come out of the sky for whoever has a power. B changes who that is: the robots, their boss, a hero
   bot, or nobody. See [Opponents](OPPONENTS.md).
3. **Use the finisher.** Every hero has one big move with its own scene. See [Finishers](FINISHERS.md).
4. **Turn back** with T, and pick another power.

## Start here

| You want to… | Read |
| --- | --- |
| Work on the game as an AI agent | [CLAUDE.md](CLAUDE.md), then the guide below for the system you touch |
| Add a hero | [Adding a hero](HEROES.md#adding-a-hero) |
| Add an opponent or change how a bot fights | [Opponents](OPPONENTS.md#adding-an-opponent) |
| Change damage, speed or cooldowns | The hero's module in `ReplicatedStorage.Content` |
| See where attacks really hit | The [`hitboxes` command](ADMIN.md#hitboxes) |
| Call a system from code | [API](api/index.md) |
| See what changed | [Changelog](CHANGELOG.md) |

## System guides

| Guide | Covers |
| --- | --- |
| [Heroes and controls](HEROES.md) | All seven, every key and button, what they share, adding one |
| [Power suit](POWER_SUIT.md) | Calling and recalling, armor and pieces, flight, rockets, flares, lock-on |
| [Titan](TITAN.md) | The horned monster: leaps, rocks, charge, rage |
| [Weaver](WEAVER.md) | Web swinging, zips, web shots, the web bomb |
| [Size Shift](SIZE_SHIFT.md) | Tiny, normal and giant; the maze inside a body |
| [Dread](DREAD.md) | Blasts, the force field, the vortex, the flash step |
| [Thor](THOR.md) | The hammer, lightning, flight, the storm |
| [Onyx](ONYX.md) | Kinetic energy: claws, absorbing, the explosion |
| [Finishers](FINISHERS.md) | The big move of every hero and its scene |
| [Opponents](OPPONENTS.md) | The robot army, the Overmind, hero bots, the menu |
| [Combat](COMBAT.md) | How a hit is decided, lock-on, flying shots, blocking |
| [UI](UI.md) | The ability bar, menus, touch layout, icons |
| [Admin commands](ADMIN.md) | `hitboxes`, `powersuit`, `announce` |
