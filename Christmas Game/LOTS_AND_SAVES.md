# Lots, saves and co-op

How a lot save gets onto a plot, who plays it, how it is saved, and the menus a player sees before play.

!!! info "Status"

    Current. Last verified: 2026-11-30 in Studio (one player): making a lot, opening it on a chosen plot, saving
    an order before the truck comes. **Not verified:** two players in one lot; following a friend to another server
    (teleports don't run in Studio).

## At a glance

| Concern | Details |
| --- | --- |
| Runtime | Server: `Systems.TreeLot.LotService`, `Systems.TreeLot.SaveStore`. Client: `Client.TreeLot.Saves`, `Client.TreeLot.State` |
| Data | DataStore `TreeLotSaves_v1` (lots), `TreeLotPlayers_v1` (daily rewards) |
| Tuning | `Content.TreeLot.Economy`: `MODES`, `MAX_SAVES`, `MAX_LOTS`, `MAX_MEMBERS`, `NAME_MAX`, `START_CASH` |
| UI | `Lot.PlotPicker`, `Lot.Saves`, `Lot.Popup`, template `SaveCard` |

## Lots, plots and players

- A **lot** is one save: cash, land, trees, bays, staff, turkeys, decor, quests, stats. It belongs to its
  **Members** (user ids), not to one player.
- A **plot** is one of `Workspace.Lots.Lot1` … `Lot4`. Each server can run one lot per plot.
- Every member on the server plays the same lot together (co-op): one cash total, one set of trees, staff and
  upgrades.
- When the last member leaves, the lot is saved, its lock is released and the plot goes back to "FOR SALE".

### Modes

Each lot is **Solo** or **Co-op**. A player can be in `MAX_SAVES` (3) lots of each mode and `MAX_LOTS` (6) in all.

| Mode | Players | Co-op code |
| --- | --- | --- |
| Solo | 1 | none |
| Coop | up to `MAX_MEMBERS` (4) | yes |

A Solo lot can become co-op from the Co-op panel: CO-OP, then SURE? (it goes back after 5 s or when the panel
closes), sends `MakeCoop`, and the lot gets a code (`SaveStore.EnsureCode`). It can't go back to solo. The Co-op
panel then shows 4 slots (players, then open slots) and the code. Duo, Trio and Quad lots from before
(2026-11-30) and lots from before modes are Coop (`Economy.ModeOf`).

## Saving

`SaveStore` keeps three kinds of key in `TreeLotSaves_v1`:

| Key | Value |
| --- | --- |
| `save_<id>` | The lot table, plus `Members`, `Code`, `Owner`, `Mode` and `Lock` |
| `idx_<userId>` | `{ Saves = { id, ... } }`: the lots a player is in |
| `code_<CODE>` | A co-op code → save id |

- **Session lock:** `SaveStore.Load` sets `Lock = { Job, Place, Time }`. Another server can't open the lot while the
  lock is younger than `LOCK_STALE` (150 s); every save refreshes it.
- **When it saves:** every 60 s, 3 s after an order is placed or a delivery lands (`LotService.SaveSoon`), when the
  last member leaves, and on shutdown (`BindToClose` waits for every save to finish, up to 25 s).
- **Members and the code** are always taken from the stored copy, so a friend who joined by code on another server
  isn't lost.
- **Without DataStore access** (an unpublished place), saves live in memory for the session and the HUD knows
  (`snapshot.InMemory`).

!!! warning "Edit mode can't write"

    DataStore writes from Studio's Edit mode fail. To fix or restore a save, run the code from a playtest's server.
    Old versions can be read with `ListVersionsAsync` / `GetVersionAsync` on the `save_<id>` key.

## Opening a lot

1. The client calls `Packets.Lot.Start:Fire(saveId, plotName)`.
2. If the lot already runs on this server, the player joins it wherever it is.
3. If it runs on another server, the answer has `Busy = true` and the client follows (below).
4. Otherwise `SaveStore.Load` locks it, old saves are filled in (prices for new species, modes, ratings), and every
   system's `Load` hook runs in order. Ticks and snapshots wait until loading is done (`lot.Loading`).

### Following friends to another server

`Packets.Lot.Follow:Fire(saveId)` reads the lot's lock and teleports the player to that server
(`TeleportService:TeleportAsync` with `ServerInstanceId`), carrying `{ JoinLot = saveId }`. On arrival the server
puts them straight into that lot. If nobody has it open any more, it opens on the player's own server. In Studio
it only shows a message.

## The menus before play

=== "Plot picker"

    `Lot.PlotPicker`: "CHOOSE YOUR PLOT". The camera flies over one plot at a time. Browse with ◀ ▶, A / D, the
    arrow keys, or the gamepad bumpers / D-pad (input context `TreeLotPlotPicker`). The card says **AVAILABLE** with
    SELECT THIS PLOT, or **TAKEN** with the lot running there (the plot's `SaveName` attribute). The first free plot
    shows first.

=== "Lots panel"

    `Lot.Saves`: "YOUR TREE LOTS", beside the chosen plot. Tabs SOLO / DUOS / TRIOS / QUADS list the player's lots of
    that mode (`SaveCard`): name and RENAME, day and cash, players, the co-op code, PLAY (or JOIN THEM when it runs on
    another server) and LEAVE (asks "SURE?"). + NEW … LOT makes one of the tab's mode; JOIN A … (CODE) joins a
    friend's. ◀ PLOTS goes back.

=== "Popup"

    `Lot.Popup`: typing a code or a new name, and "MAKING YOUR LOT" / "OPENING YOUR LOT" while the server works.

While a lot runs, Menu → My Lots opens the lots panel without the plot step.

### Renaming while playing

Any member of the lot can rename it while playing: **MENU → LOT NAME**, or the pencil (or the name) in the Lot
Manager's header, opens the **LOT NAME** window (`Lot.LotName`, `Client.TreeLot.LotName`): the name in a box with a
count (up to `Economy.NAME_MAX`, 20), and SAVE (or Enter). It sends `Packets.Lot.Rename(saveId, name)`; the server
filters the name, renames the running lot, saves it with the lot, and tells everyone on it ("*name* named the lot …").
Errors show under the box.

## Examples

**Runs on:** client.

```lua
local Packets = require(game.ReplicatedStorage.Modules.Shared.Packets)

local made = Packets.Lot.Create:Fire("Test Lot", "Solo") -- { Ok, Error, SaveId }
if made and made.Ok then
	local opened = Packets.Lot.Start:Fire(made.SaveId, "Lot3") -- "" for any free plot
	print(opened.Ok, opened.Error, opened.Busy)
end
```

**Runs on:** server.

```lua
local LotService = require(game.ServerScriptService.Modules.Systems.TreeLot.LotService)

local lot = LotService.Get(player)
if lot and LotService.Spend(lot, 500, "Land") then
	LotService.Toast(lot, "Bought something for $500", "Good")
end
```

## Verify changes

- Make a lot from the menu and open it: Output shows no `TreeLot:` warnings; the HUD shows `$1,500` and day 1.
- Place an order, wait 4 s, then read `save_<id>` from a playtest server: `Pending` holds the order.
- Leave and rejoin: the lot reopens with the same trees, bays and cash.

## Limits and history

- The Packet library's 10 s default answer time was too short for making and opening a lot on a slow server; the lot
  packets wait 60 s (2026-11-30).
- One lot per plot per server; four plots per server.
