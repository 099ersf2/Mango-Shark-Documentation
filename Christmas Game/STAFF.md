# Staff

Employees who run the lot while players do other things.

!!! info "Status"

    Current. Last verified: 2026-11-29 in Studio (cashier checkout, worker loading and stocking). 2026-11-30 changes
    (sidewalk route, giving way to players) are **not verified** in play.

## At a glance

| Concern | Details |
| --- | --- |
| Runtime | Server: `Systems.TreeLot.Staff`. Client: Employees tab of `Client.TreeLot.Manager` |
| Tuning | `Content.TreeLot.Staff`; how many at once: `Land.Hq[level].Staff` and one cashier per register |
| Actions | `Hire { Role }`, `Fire { Id }`, `Upgrade { Id, Stat }`, `Look { Id, Step }`, `RenameStaff { Id, Name }` |
| Saved | `save.Staff`: `{ { Id, Role, Name, Look, Levels = { [stat] = level } } }` |

## Roles

| Role | Hire | Does | Stats |
| --- | --- | --- | --- |
| Cashier | see `Staff.Roles.Cashier.Hire` | Stands behind one checkout station and checks out the customer there | Quick checkout (seconds per customer), Stamina, Recovery, Charm (tip chance) |
| Lot Worker | $1,800 | Brings paid orders to cars first (by order number), otherwise stocks trees from the fullest bay onto free spots | Speed, Stamina, Recovery, Quick hands |

- A stat's value at level L is `Base + PerLevel × L`, up to `MAX_LEVEL` (5). The next level costs
  `UpgradeBase × (L + 1) × UPGRADE_GROWTH ^ L`.
- After **Stamina** jobs they take a break of **Recovery** seconds behind the stand.
- Looks (`Staff.Looks`: Elf, Lumberjack, Snow Day, Cocoa) only change their clothes.

## How a Lot Worker delivers

1. Claims the oldest waiting order (`tree.ClaimedBy`) and walks to the tree. Other workers leave it.
2. If a player picks it up first, the walk is called off (`Npc.WalkTo`'s `keepGoing`) and the worker moves on.
3. Carries it out through the gate nearest the car, along the sidewalk, hands it over, and walks back the same way.

## Example

**Runs on:** client.

```lua
local State = require(game.ReplicatedStorage.Modules.Client.TreeLot.State)

State.Action("Hire", { Role = "LotWorker" })
State.Action("Upgrade", { Id = staffId, Stat = "Speed" })
```

`snapshot.Staff` lists every employee with their stats, status text and stamina.
