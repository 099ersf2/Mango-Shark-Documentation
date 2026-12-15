# Staff

Employees who run the lot while players do other things.

!!! info "Status"

    Current. The cold meter (2026-12-01) is **not verified** on a running lot; only its labels were checked in a
    playtest. Last verified: 2026-11-30 in Studio (break by hand and back to work, stamina bar, click card, LET GO
    reverting after 5 s and on tab change); 2026-11-29 (cashier checkout, worker loading and stocking). 2026-11-30 changes
    (sidewalk route, giving way to players) are **not verified** in play.

## At a glance

| Concern | Details |
| --- | --- |
| Runtime | Server: `Systems.TreeLot.Staff`. Client: Employees tab of `Client.TreeLot.Manager` (a card per employee; UPGRADES drops it down to their stats, [UI](UI.md#manage-window)) |
| Tuning | `Content.TreeLot.Staff`; how many at once: `Land.Hq[level].Staff` and one cashier per register |
| Actions | `Hire { Role }`, `Fire { Id }`, `Upgrade { Id, Stat }`, `Look { Id, Step }`, `RenameStaff { Id, Name }`, `Break { Id, On }` |
| Model attributes | `StaffId`, `Role`, `Status`, `Stamina` (0–1, warmth left), `Cold` (0–1), `OnBreak` (warming up), `Held` |
| Saved | `save.Staff`: `{ { Id, Role, Name, Look, Levels = { [stat] = level } } }` |

When an employee's cold meter fills, they go warm up and the lot gets a toast that says what helps: "Raise Cold
resistance in MANAGE > Employees" (and "or build the Sheltered Campfire" when the lot has none). On their card, once
the meter is past 60% the COLD label turns red and BREAK reads WARM UP in gold (2026-12-14).

## Roles

| Role | Hire | Does | Stats |
| --- | --- | --- | --- |
| Cashier | see `Staff.Roles.Cashier.Hire` | Stands behind one checkout station and checks out the customer there | Quick checkout (seconds per customer: 6, then 0.9 less a level, 1.5 at level 5), Cold resistance, Warm-up, Charm (tip chance) |
| Lot Worker | $1,800 | Brings paid orders to cars first (by order number), otherwise stocks trees from the fullest bay onto free spots | Speed, Cold resistance, Warm-up, Quick hands |

- A stat's value at level L is `Base + PerLevel × L`, up to `MAX_LEVEL` (5). The next level costs
  `UpgradeBase × (L + 1) × UPGRADE_GROWTH ^ L`.
- **Cold meter:** working outside makes them cold. Each job fills the meter a little; it is full after **Cold
  resistance** jobs (stat id `Stamina`). Then they go behind the stand to warm up, and the meter empties over
  **Warm-up** seconds (stat id `Recovery`); they go back to work when it is empty. The ids are unchanged so saved
  levels keep working; on the server the meter is still `member.Jobs` (warmth left), and `Cold = 1 − Stamina`.
- **Warming up by hand:** WARM UP (Employees tab or the click card) sends them to warm up after their current job;
  they stay until BACK TO WORK. BACK TO WORK also ends an automatic warm-up early (with room for at least one job).
- **The meter:** over every employee's head, above their name (template `NameTag`, frame still named `Stamina`):
  frosty light blue when warm, deep blue as it fills, orange with "WARMING UP" while warming up. The Employees tab and
  the click card show "COLD 40%" or "WARMING UP · COLD 40%".
- **LET GO** asks SURE?; it goes back to LET GO after 5 s, or when the window closes or another tab opens.
- **Level badge:** each employee card has an `LV n` pill (template `StaffCard.Level`), n = 1 + every stat level.
  Its color shows the tier: copper (1-2), frost blue (3-4), holly green (5-6), gold ★ (7-8), cranberry ★ (9+)
  (`Manager.LEVEL_TIERS`).
- Looks (`Staff.Looks`: Elf, Lumberjack, Snow Day, Cocoa) only change their clothes.

## Click card

Clicking an employee selects them (blue circle under them) and shows the card in the bottom right: name, 3D view,
role, what they are doing, the cold meter and WARM UP / BACK TO WORK. See
[Customers](CUSTOMERS.md#customer-cards).

## Sitting and getting stuck

NPCs can't sit by accident (`Npc.Character` turns the Seated state off): brushing the Sheltered Campfire's staff bench
used to sit a worker down for good. A break turns it on for the one seat they use (`Npc.AllowSitting`) and stands
them up after. When `Npc.WalkTo` finds no route at all (often because something was placed on top of them), they walk
straight at the point for up to 3 s to get clear instead of standing frozen.

## How a Lot Worker delivers

1. Claims the oldest waiting order (`tree.ClaimedBy`) and walks to the tree. Other workers leave it.
2. If a player picks it up first, the walk is called off (`Npc.WalkTo`'s `keepGoing`) and the worker moves on.
3. Carries it out through the gate nearest the car: to the gate, straight across it to the sidewalk, along to the
   car, hands it over, and comes back the same way, stepping 3 studs inside the gate before routing again so the
   path never loops around the outside of the plot.

## How a Lot Worker stocks

Takes a tree from the fullest bay, carries it to a free spot and stands beside it to set it down. The place to
stand (`standBeside`) is one of 8 points just outside the tree's radius that is on the plot, nearest the worker, so
they never walk off the land or around the fence to reach a spot.

## Example

**Runs on:** client.

```lua
local State = require(game.ReplicatedStorage.Modules.Client.TreeLot.State)

State.Action("Hire", { Role = "LotWorker" })
State.Action("Upgrade", { Id = staffId, Stat = "Speed" })
State.Action("Break", { Id = staffId, On = true })   -- false: back to work
```

`snapshot.Staff` lists every employee with their stats, status text, `Stamina`, `Cold`, `OnBreak` and `Held`.

## Employees for other areas

A role with `Area = "<Id>"` works in that [area](AREAS.md): it can be hired once the area is open, counts against
that area's own staff cap (the Tree Lot's cap counts only tree roles), and spawns at the area's `StaffSpot` part.
Its work comes from `Staff.AddJob(roleId, fn)`; with none it waits at its spot. See
[Areas: employees](AREAS.md#employees).
