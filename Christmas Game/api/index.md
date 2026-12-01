# API

The public functions of every Christmas Game module, with what they take and return. Every signature here was read
from the place's source in Studio on 2026-11-30. Each module's `--[[ ]]` header is the source of truth: if this page
and a header disagree, the header wins, and this page should be fixed in the same change.

| Page | Covers |
| --- | --- |
| [Server systems](server.md) | `LotService`, `SaveStore`, `Plot`, `Display`, `Customers`, `Supply`, `Staff`, `Turkeys`, `DecorService`, `Quests`, `Shop`, `Npc`, `Traffic` |
| [Client modules](client.md) | `State`, `Hud`, `Saves`, `Panels`, `Manager`, `Carry`, `Decorate`, `Aim`, `CustomerTags`, `Views`, `Sfx`, `Fit`, `Contrast`, `ActionButtons`, `Shop` |
| [Shared modules](shared.md) | `Models`, `PlotRules` |
| [Content](content.md) | `Trees`, `Land`, `Economy`, `Customers`, `Staff`, `Turkeys`, `Decor`, `Quests`, `Shop`, `Style`, `Icons` |
| [Packets and actions](packets.md) | The `Lot` packet group, every action, the snapshot |
| [Attributes](attributes.md) | Attributes on plots, characters, cars and parts |

## Short names

| Short name | Full path | Runs on |
| --- | --- | --- |
| `Systems.TreeLot.*` | `ServerScriptService.Modules.Systems.TreeLot.*` | Server |
| `Client.TreeLot.*` | `ReplicatedStorage.Modules.Client.TreeLot.*` (`ClientOnly`) | Client |
| `Shared.TreeLot.*` | `ReplicatedStorage.Modules.Shared.TreeLot.*` | Both |
| `Content.TreeLot.*` | `ReplicatedStorage.Content.TreeLot.*` | Both (data) |

## The lot table

Server functions take `lot`, the table for one open lot (from `LotService.Get(player)` or a hook). Fields every system
can read:

| Field | Meaning |
| --- | --- |
| `lot.Save` | The saved table (cash, land, trees, …) |
| `lot.SaveId` | The save's id |
| `lot.Folder` | The plot (`Workspace.Lots.LotN`) |
| `lot.Runtime` | A folder in the plot for things made while it runs |
| `lot.Online` | Players on the lot now |
| `lot.Closed` | True once the lot has closed; check after every yield |
| `lot.GroundY` | The plot's ground height |
| `lot.Trees`, `lot.Bays`, `lot.Spots`, `lot.Registers`, `lot.Slots` | Added by `Display` and `Plot` |
| `lot.Customers`, `lot.Queue`, `lot.Orders`, `lot.Offers` | Added by `Customers` |
