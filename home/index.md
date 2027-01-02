# Mango Shark Documentation

Developer documentation for Mango Shark Studio's Roblox games, the template every new game starts from, and the
systems that can be dropped into any of them.

## Games

| Game | What it is | Start here |
| --- | --- | --- |
| **Gun Game** (SiegeBlox) | A first-person tactical shooter based on Rainbow Six Siege: 1v1 and 5v5 Siege, Ranked, Clear House, Recruit Training, bots, a lobby with parties | [Gun Game overview](Gun%20Game/index.md) |
| **Christmas Game** | A co-op Christmas tree lot tycoon: order trees, put them out, check customers out and load their cars, raise turkeys, grow the lot with friends | [Christmas Game overview](Christmas%20Game/index.md) |
| **Van Game** (working title) | A co-op road trip for up to four friends: fill a van with goods, sell them from town to town, fend off robbers, drive 26 miles | [Van Game overview](Van%20Game/index.md) |
| **Iron Man [Suits]** | A hero fighting game: seven powers with their own abilities and finishers, against other players, robots or a hero bot of your choice | [Iron Man [Suits] overview](Iron%20Man%20Suits/index.md) |
| **Tower Defense** | A co-op tower defense game: towers on three height levels, upgrades and abilities, endless waves with bosses | [Tower Defense overview](Tower%20Defense/index.md) |
| **Racing Game** (working title) | A driving game: real-feeling cars that are easy to drive, with a tuning garage and a test track | [Racing Game overview](Racing%20Game/index.md) |

New games get their own folder at the top of this repository; [New game docs](game-templates/new-game-docs.md) says how.

## Build a new game

1. Install the [Game Template asset](game-templates/game-template.md) into a new place: the module loader, networking,
   player data, effects, settings and combat that every Mango Shark game shares.
2. Add the [separate systems](systems/index.md) the game needs, such as the [Gun System](systems/gun-system/index.md).
3. Start the game's docs from [New game docs](game-templates/new-game-docs.md).

## Downloads

| File | What it is | Page |
| --- | --- | --- |
| [GameTemplate.rbxm](game-templates/GameTemplate.rbxm) | The framework every game starts from | [Game Template asset](game-templates/game-template.md) |
| [GunSystem.rbxm](systems/gun-system/GunSystem.rbxm) | First-person guns, loadouts, movement and camera, no skins | [Gun System asset](systems/gun-system/index.md) |

Both are also kept, ready to save again, in the Gun Game place under `ServerStorage.MangoShark`.

## How this site is organized

| Section | Folder in the repository | Holds |
| --- | --- | --- |
| Home | `home/` | This page |
| Gun Game | `Gun Game/` | Everything about one game: its rules for AI agents (`CLAUDE.md`), code map, system guides, API, changelog |
| Christmas Game | `Christmas Game/` | The same for the Christmas tree lot game |
| Van Game | `Van Game/` | The same for the van road trip |
| Iron Man [Suits] | `Iron Man Suits/` | The same for the hero fighting game |
| Tower Defense | `Tower Defense/` | The same for the tower defense game |
| Racing Game | `Racing Game/` | The same for the racing game |
| Game templates | `game-templates/` | The Game Template asset, and the docs layout a new game copies |
| Separate systems | `systems/` | Drop-in assets that work in any game built on the template |

!!! note "For AI agents"

    Start with [For AI agents](ai-agents.md): which file to read for each task, the rules every game shares, the
    shared assets and how this site is built. Work on a game then goes to that game's `CLAUDE.md` (for Gun Game:
    [CLAUDE.md](Gun%20Game/CLAUDE.md)).
