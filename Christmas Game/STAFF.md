# Staff

Employees who run the lot while players do other things.

!!! info "Status"

    Current. Last verified: 2026-11-30 in Studio (break by hand and back to work, stamina bar, click card, LET GO
    reverting after 5 s and on tab change); 2026-11-29 (cashier checkout, worker loading and stocking). 2026-11-30 changes
    (sidewalk route, giving way to players) are **not verified** in play.

## At a glance

| Concern | Details |
| --- | --- |
| Runtime | Server: `Systems.TreeLot.Staff`. Client: Employees tab of `Client.TreeLot.Manager` |
| Tuning | `Content.TreeLot.Staff`; how many at once: `Land.Hq[level].Staff` and one cashier per register |
| Actions | `Hire { Role }`, `Fire { Id }`, `Upgrade { Id, Stat }`, `Look { Id, Step }`, `RenameStaff { Id, Name }`, `Break { Id, On }` |
| Model attributes | `StaffId`, `Role`, `Status`, `Stamina` (0–1), `OnBreak`, `Held` |
| Saved | `save.Staff`: `{ { Id, Role, Name, Look, Levels = { [stat] = level } } }` |

## Roles

| Role | Hire | Does | Stats |
| --- | --- | --- | --- |
| Cashier | see `Staff.Roles.Cashier.Hire` | Stands behind one checkout station and checks out the customer there | Quick checkout (seconds per customer), Stamina, Recovery, Charm (tip chance) |
| Lot Worker | $1,800 | Brings paid orders to cars first (by order number), otherwise stocks trees from the fullest bay onto free spots | Speed, Stamina, Recovery, Quick hands |

- A stat's value at level L is `Base + PerLevel × L`, up to `MAX_LEVEL` (5). The next level costs
  `UpgradeBase × (L + 1) × UPGRADE_GROWTH ^ L`.
- Each job uses stamina (**Stamina** jobs from full). At empty they take a break behind the stand and stamina
  refills over **Recovery** seconds; the break ends when it is full.
- **Breaks by hand:** BREAK (Employees tab or the click card) sends them on break after their current job; they stay
  on break, refilling, until BACK TO WORK. BACK TO WORK also ends an automatic break early (with at least one job
  of stamina).
- **Stamina bar:** over every employee's head, above their name (template `NameTag`): green, yellow under 50%, red
  under 20%, blue with "BREAK" while resting.
- **LET GO** asks SURE?; it goes back to LET GO after 5 s, or when the window closes or another tab opens.
- Looks (`Staff.Looks`: Elf, Lumberjack, Snow Day, Cocoa) only change their clothes.

## Click card

Clicking an employee selects them (blue circle under them) and shows the card in the bottom right: name, 3D view,
role, what they are doing, the stamina bar and BREAK / BACK TO WORK. See
[Customers](CUSTOMERS.md#customer-cards).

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
State.Action("Break", { Id = staffId, On = true })   -- false: back to work
```

`snapshot.Staff` lists every employee with their stats, status text, stamina, `OnBreak` and `Held`.
