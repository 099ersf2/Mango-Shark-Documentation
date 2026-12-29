# Tower Defense

A tower defense game built on the [Game Template](../game-templates/game-template.md). The template is installed;
no game systems are built yet.

!!! info "Status"

    Started 2026-12-28. The Game Template is installed and checked without a playtest (every script compiles, every
    aliased require resolves). Nothing is playtested yet; see [Next steps](NEXT_STEPS.md).

## At a glance

| | |
| --- | --- |
| Place | "Tower Defense": placeId `128406905074726`, universe `10796722876` |
| Built on | The [Game Template](../game-templates/game-template.md) (module loader, Packets, Scribe, settings, menus) |
| Saves | Scribe on ProfileStore, DataStore `TowerDefenseData` (`ProfileStoreIndex` in `Shared.Data`) |
| Code | Game systems go in `ServerScriptService.Modules.Systems`, `ReplicatedStorage.Modules.Client` and `ReplicatedStorage.Content` |
| Assets | Source files (icons, images, models, marketing) in the owner's `Tower Defense/` folder next to this repository |

## Start here

| You want to… | Read |
| --- | --- |
| Work on the game as an AI agent | [CLAUDE.md](CLAUDE.md) |
| Write new code | [AI coding guide](AI_CODING_GUIDE.md) |
| Find a module | [Code map](CODE_MAP.md) |
| Write a system page | [Documentation authoring](DOC_TEMPLATE.md) |
| See what changed | [Changelog](CHANGELOG.md) |

## System guides

None yet. Each system gets a page here when it lands (see [Documentation authoring](DOC_TEMPLATE.md)).
