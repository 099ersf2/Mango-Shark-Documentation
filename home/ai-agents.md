# For AI agents

Start here when you work in this repository or on any Mango Shark game. It says which file to read for each kind of
task, the rules every game shares, and how the docs site is built.

*Updated 2026-12-23.*

## What to read first

Read the game's `CLAUDE.md`, then only the pages the task needs. A small change needs `CLAUDE.md` and the page for the
system it touches; the coding guide and the code map are for new code and for finding your way.

| You are working on… | Start with | Open when the task needs it |
| --- | --- | --- |
| **Gun Game** (SiegeBlox) | [CLAUDE.md](Gun%20Game/CLAUDE.md) | The system's page, [AI coding guide](Gun%20Game/AI_CODING_GUIDE.md), [Code map](Gun%20Game/CODE_MAP.md) |
| **Christmas Game** (Run a Christmas Empire) | [CLAUDE.md](Christmas%20Game/CLAUDE.md) | The system's page, [AI coding guide](Christmas%20Game/AI_CODING_GUIDE.md), [Code map](Christmas%20Game/CODE_MAP.md) |
| **Van Game** | [CLAUDE.md](Van%20Game/CLAUDE.md) | The system's page, [AI coding guide](Van%20Game/AI_CODING_GUIDE.md), [Code map](Van%20Game/CODE_MAP.md) |
| **Iron Man [Suits]** | [CLAUDE.md](Iron%20Man%20Suits/CLAUDE.md) | The system's page, [AI coding guide](Iron%20Man%20Suits/AI_CODING_GUIDE.md), [Code map](Iron%20Man%20Suits/CODE_MAP.md) |
| **Tower Defense** | [CLAUDE.md](Tower%20Defense/CLAUDE.md) | The system's page, [AI coding guide](Tower%20Defense/AI_CODING_GUIDE.md), [Code map](Tower%20Defense/CODE_MAP.md) |
| **A new game** | [Game Template asset](game-templates/game-template.md), [New game docs](game-templates/new-game-docs.md) | The [CLAUDE.md starter](game-templates/claude-template.md), copied into the game's folder |
| **The Game Template** | [Game Template asset](game-templates/game-template.md): what is in it, merge points, how to update it | |
| **A separate system** (Gun System …) | The system's page, such as [Gun System asset](systems/gun-system/index.md) | [Separate systems](systems/index.md) |
| **Only the docs** | This page | [Documentation authoring](Gun%20Game/DOC_TEMPLATE.md) |

A game's own `CLAUDE.md` wins over this page when they disagree.

## Rules for every game

Every game is built on the [Game Template](game-templates/game-template.md), so these hold everywhere unless a rule says
otherwise:

1. **One loader.** Everything loads through `ReplicatedStorage.ModuleLoader`. New code is a ModuleScript under a
   Folder in a loaded container; client modules get `ClientOnly`. No new Scripts or LocalScripts in the game; a temporary one for a
   playtest is fine, deleted afterwards.
2. **The server decides.** Clients send intent through `Shared.Packets` / `Shared.UnreliablePackets`; the server
   checks every request. No RemoteEvents.
3. **Content is data.** Tuning numbers live in `ReplicatedStorage.Content`.
4. **UI is built in Studio**, never by scripts while the game runs. Building it once in Edit mode, by hand or with
   execute Luau, counts as building it in Studio. Every feature works with keyboard and mouse, gamepad and touch.
5. **Extension points, not edits.** Systems change each other through `Shared.Extensions`, so a system can be
   dropped into another game.
6. **Off limits:** `ModuleLoader`, the `Start` scripts, `Packages/` and `Utilities/`, plus anything a game's
   `CLAUDE.md` adds.
7. **Never publish** a place unless the user asks.
8. **Require by alias** in games started from the template of 2026-12-08 or later. Gun Game and the Christmas Game are
   older: match the module you are editing. An alias looks like `require("@Shared/Packets")` and comes from the
   `.config` modules in `ReplicatedStorage` and `ServerScriptService`
   ([Require aliases](game-templates/game-template.md#require-aliases)).
9. **The client never writes its data.** The template of 2026-12-08 makes `Data.Client` read-only; in older games a
   write there stays on that client and never reaches the server. The client asks the server through a packet or
   `Data.Client.Request` ([Client data is read-only](game-templates/game-template.md#client-data-is-read-only)).

## How the user wants work done

- Do the work inline; don't spawn sub-agents.
- Verify with numbers in a playtest, and say plainly what you didn't check.
- Ask before stopping a playtest the user may be playing in. Use Studio's `screen_capture`, never desktop
  screenshots.
- Treat the user's personal details as private.

## Shared assets

The template and the separate systems are kept in the Gun Game place under `ServerStorage.MangoShark` and published
here as `.rbxm` downloads.

| Asset | In the place | Download | Install |
| --- | --- | --- | --- |
| Game Template | `ServerStorage.MangoShark.GameTemplate` | [GameTemplate.rbxm](game-templates/GameTemplate.rbxm) | `require(game.ServerStorage.MangoShark.GameTemplate.Install)()` |
| Gun System | `ServerStorage.MangoShark.GunSystem` | [GunSystem.rbxm](systems/gun-system/GunSystem.rbxm) | `require(game.ServerStorage.MangoShark.GunSystem.Install)()` |

How they are built, so a change keeps working:

- **Same paths as the game.** Each asset mirrors the services (`ReplicatedStorage`, `ServerScriptService`,
  `StarterPlayer`, `ReplicatedFirst`, `StarterPack`). Modules require each other by path, so keep the hierarchy
  exact.
- **`Install` merges.** Anything missing from the game is moved in. Folders and items marked `MangoSharkMerge = true`
  are merged into. Anything else that already exists is kept and reported as **Kept**.
- **Tags are parked** in a `MangoSharkTags` attribute, and `Install` turns them back into tags. A real
  `ScribeFragment` tag on a copy would make the source game's `Shared.Data` add it twice and stop.
- **Child-merge points** let a system add to the template without editing it: child ModuleScripts of
  `Shared.Packets`, `Shared.UnreliablePackets`, `Shared.PlayerSettings` and `Content.Effects.Registry` are merged
  in name order, and names must be unique. Touch buttons and HUD widgets register with `Client.Core.UI`
  (`AddTouchButton`, `AddWidget`).
- **Saving a new `.rbxm`** is manual: right-click the asset folder in Studio, **Save to File…**, then replace the
  file in this repository and add a line to the page's **Changes**.

## How this site is built

| Folder | Served at | Holds |
| --- | --- | --- |
| `home/` (`docs_dir`) | `/` | The home page and this page |
| `Gun Game/` | `/Gun Game/` | Everything about Gun Game |
| `Christmas Game/` | `/Christmas Game/` | Everything about the Christmas Game (tree lot) |
| `Van Game/` | `/Van Game/` | Everything about the Van Game (road trip) |
| `Iron Man Suits/` | `/Iron Man Suits/` | Everything about Iron Man [Suits] (hero fighting) |
| `Tower Defense/` | `/Tower Defense/` | Everything about Tower Defense |
| `game-templates/` | `/game-templates/` | The Game Template, new game docs, the CLAUDE.md starter |
| `systems/` | `/systems/` | Separate systems, one folder each |

- `hooks/multi_root.py` adds each folder in its `ROOTS` list to the site at the same path, so relative links between
  folders work (`../systems/index.md` from `Gun Game/`).
- Every `nav` entry in `mkdocs.yml` keeps its folder prefix (`Gun Game/SIEGE.md`).
- A new top-level folder needs three edits: `ROOTS`, `nav`, and the `paths` lists in `.github/workflows/docs.yml`.
- Don't name a folder `templates/`: MkDocs leaves it out of the site.

## Before you push doc changes

1. `git pull`, and diff each file against yours. Other agents edit this repository too: merge, don't overwrite.
2. Run `mkdocs build --strict` and fix every warning.
3. Commit, then check `git show --stat HEAD` for deletions you didn't mean.
4. Add an entry to the game's `CHANGELOG.md`, or to the asset page's **Changes**.
