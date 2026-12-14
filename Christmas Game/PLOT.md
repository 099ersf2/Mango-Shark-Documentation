# Plot and upgrades

The plot itself: what is built on it for the lot's upgrades, where trees may stand, where cars park, which gate
people use, the road, and the weather. Everything is read from the plot's own parts. Lot1 is the one plot you build;
the others are copies of it ([one plot template](#one-plot-template)). Other businesses on the plot (pumpkin patch,
mall) are [areas](AREAS.md).

!!! info "Status"

    Current. Last verified: 2026-11-30 in Studio: festive lights hidden on unowned plots (0/144 bulbs) and shown on
    a lot that bought them (144/144); HQ locks refuse purchases. **Not verified:** the side gate in use (needs parking
    tier 6).

## At a glance

| Concern | Details |
| --- | --- |
| Runtime | Server: `Systems.TreeLot.Plot`. Shared: `Shared.TreeLot.PlotRules`. Client: the Land tab of `Client.TreeLot.Manager` |
| Tuning | `Content.TreeLot.Land` |
| Plot parts | `Workspace.Lots.LotN`: `LotExpansions`, `Fences`, `Parking`, `Paths`, `Posts`, `DropOffs`, `HouseFree`, `Regester`, `Computer` |
| Actions | `BuyExpansion`, `BuyParking`, `UpgradeHq`, `BuyExtra { Id, Area? }`, `UnlockArea { Area }`, `BuyAreaLevel { Area, Track }` ([Areas](AREAS.md)) |
| Save | `save.Areas.TreeLot = { Expansion, Parking, Hq, Extras }` (was `save.Land`, kept as `LandBackup`) |

## Upgrades

Three kinds grow together: each **expansion** and **parking tier** needs an **HQ level**, and each HQ level needs the
land and parking the one before opened.

| HQ level | Name | Opens | Sales bonus | Cars | Needs |
| --- | --- | --- | --- | --- | --- |
| 1 | Tree Stand | Back Lot; parking tiers 1–3 | ×1 | ×1 | — |
| 2 | Cabin Shop ($15,000) | Deep Back Lot, East Field; parking 4–5 | ×1.5 | ×1.25 | expansion 1, parking 3, 3.5★, 20 served |
| 3 | Holiday Lodge ($40,000) | North Field; parking 6–7 | ×2.25 | ×1.5 | expansion 3, parking 5, 4.0★, 80 served |
| 4 | Winter Market ($75,000) | Bus Stop; parking 8–9 | ×3.5 | ×2 | expansion 4, parking 7, 4.5★, 250 served |

- **Sales bonus** (`Land.Hq` `Market`): every tree sale earns its price × this (on top of Tree Quality). Prices and
  budgets don't change; the HQ card shows it.
- **Cars** (`Land.Hq` `Customers`): cars come this many times as often.

- **Expansions** (`Land.Expansions`) show `LotExpansions.<Part>` and `Fences.<Fence>`, and add delivery storage,
  turkey room and tree space. Fence pieces named `Removes<N>` open when expansion N is bought.
- **Parking** (`Land.Parking`) shows `Parking.<Model>` (its `ParkingSpot` parts are spaces). Tier 6 (`5Lot`) opens
  the side gate (`Posts.Post1`, and fence pieces named `RemovesSlot5`). `Paths.UnlockLot<N>` appears with parking
  lot N.
- **HQ levels 2–4** replace the plot's `HouseFree` with the owner's `House1/2/3`; each brings its own registers
  (one checkout station each) and computer (`Computer`), which takes over from `PurchaseComputer`.
- **Extra upgrades** (`Land.Extras`) are anything else the Land tab sells. See below.

The Land tab shows a locked upgrade as **LOCKED: NEEDS HQ N** with a red line naming the HQ; the server refuses it
too. The whole card gets a gray see-through cover with a lock badge in its middle (the `LandCard` template's
`Locked` frame, built by `TreeLotUIRestyle.lockedCards`). The same goes for extras whose other needs aren't met and for
Player Upgrades cards whose next level needs a higher HQ. The HQ card itself is never covered, because its checklist
shows what's missing. Owned, maxed or affordable cards stay clear.

## Changing the plot for upgrades

No code needed. Build the thing anywhere inside a plot and give it a String attribute:

| Attribute | Meaning |
| --- | --- |
| `ShowWhen` | Only there while the condition holds |
| `HideWhen` | Gone while the condition holds |

| Condition | True when |
| --- | --- |
| `Parking>=5` | the lot has parking tier 5 or more (also `<=`, `>`, `<`, `==`, `~=`) |
| `Expansion==3`, `Hq>=2` | the same for expansion level and HQ level |
| `Lights` | the extra upgrade `Lights` is bought |
| `!Lights` | it isn't |
| `Expansion>=2 & Hq>=2` | both |
| `PumpkinPatch` | that area is unlocked |
| `TreeLot.Hq>=3`, `PumpkinPatch.HayMaze` | another area's track or extra |

Bare names mean the area the thing is in: inside an area's folder (`Lot1.PumpkinPatch`) that area's tracks and
extras, everywhere else the Tree Lot's. See [Areas](AREAS.md#placing-things-that-come-and-go).

Join checks with a vertical bar for "either": `Parking>=6 | Hq>=4`. `&` binds tighter than the bar, so
`A | B & C` means A, or both B and C.

- It works on a part, a model or a folder; everything inside follows. Hidden things go see-through, can't be
  touched or walked into, and their lights, particles and prompts switch off.
- These rules sit on top of the built-in ones: what they hide stays hidden whatever else would show it.
- A typo prints a warning naming the object, for example `"Cars" isn't one of TreeLot's tracks (Expansion, Parking, Hq)`.
- Build it in Lot1 only: the other plots are copies of it.

!!! example "Swap a sign when the HQ grows"

    Give the old sign `HideWhen = "Hq>=2"` and the new sign `ShowWhen = "Hq>=2"`.

### Extra upgrades

One line in `Land.Extras` makes a card in the Land tab, saves the purchase in `save.Areas.TreeLot.Extras[Id]` and changes the
plot through the attributes above.

```lua
-- Content.TreeLot.Land
Land.Extras = {
	{ Id = "Lights", Name = "Festive Lights", Cost = 4000, Hq = 1, Appeal = 8,
		Text = "Strings of coloured lights along the front fence. Customers love them." },
	{ Id = "Snowman", Name = "Giant Snowman", Cost = 6000, Hq = 2, Needs = "Expansion>=2", Appeal = 10,
		Text = "A huge snowman by the gate." },
}
```

| Field | Meaning |
| --- | --- |
| `Id` | Used in saves and in `ShowWhen`; no spaces, never rename |
| `Name`, `Text` | Shown on the card |
| `Cost`, `Hq` | Price and the HQ level it needs |
| `Needs` | Optional extra condition (`PlotRules`) |
| `Appeal` | Lot appeal it adds, like decor ([Customers](CUSTOMERS.md#budgets-and-appeal)) |

The shipped example is **Festive Lights**: 144 bulbs per plot in a `FestiveLights` folder tagged `ShowWhen = "Lights"`.

## One plot template

`Workspace.Lots.Lot1` is the plot you build. Every other plot (`Lot2`...) is an empty Folder with two attributes:
`CopyOf = "Lot1"` and `Offset` (a Vector3, how far it sits from Lot1). When the server starts, `Systems.TreeLot.Plot`
fills each one with a copy of Lot1 moved by its Offset, so anything placed in Lot1 is on every plot.

The four plots sit side by side along the one road, one per road piece (`Workspace.World.Road`, `Road1`,
`Road3`, `Road2`, 160 studs each), and every other plot is turned around so it faces the road from the other side.
Lot1 spans both sides of its road piece: the tree lot on one side, its plaza (Treesmas tree, elf, Advent calendar,
leaderboards), pine trees and corn maze entrance with it.

| Plot | Offset | Turn |
| --- | --- | --- |
| `Lot1` | (the template) | |
| `Lot2` | 160, 0, 0 | 180 |
| `Lot3` | 320, 0, 0 | |
| `Lot4` | 480, 0, 0 | 180 |

`Turn` (degrees) spins the copy around Lot1's `Centre` attribute (27.25, 0, 57.5: the middle of the road in front of
Lot1) before the Offset moves it. Each plot needs a different Offset; to add one, give it a road piece too, and keep
the border (`Workspace.World.Border`) and `Workspace.Baseplate` around the row.

Because everything is copied, each plot has its own plaza and corn maze entrance, and the code finds the one on the
player's own plot: the Treesmas tree (`Content.TreeLot.Treesmas.Place(plot)` / `Places()`), the corn maze
(`CornMaze.Door(lot)`; every entrance leads into the one maze), the elf and maze guide (`Festive NPC Dialogue`), every
Advent calendar and every set of leaderboards.

After building the copies the server stamps `ViewFocus` and `ViewToRoad` on every plot: the place streams, and a
player at spawn is about 1,300 studs from Lot4, so the plot picker reads those instead of measuring parts that
haven't loaded, then asks for the plot to stream in. To add a plot, add another such Folder. The hand-built Lot2 from before 2026-12-03 is kept in
`ServerStorage.PlotBackup_2026_12_03`.

## How Lot1 is laid out

Each business has its own folder, so it is clear where a new thing goes:

| Folder | Holds |
| --- | --- |
| `Shared` | Things every business uses: `Parking`, `Paths`, `Posts`, `Snow`, `BusStopLot1`, marketing signs |
| `TreeLot` | The tree business: `LotExpansions`, `Fences`, `DropOffs`, `HouseFree`, `Regester`, `PurchaseComputer` (opens the shop: trees and decor), `Radio`, the campfires, `FestiveLights` |
| `PumpkinPatch` | The pumpkin patch (`PumkinPatch3`, `PumkinPatchFence`) |
| `Mall` | Empty, for the mall |

`PumpkinPatch` and `Mall` are area folders: hidden until that area is enabled and unlocked
([Areas](AREAS.md)). Code finds things by name with `PlotLayout.Find(plot, name)` (the plot, then `TreeLot`, then
`Shared`), so moving something between `TreeLot` and `Shared` needs no code change. Put new tree lot things in
`TreeLot`, things for every business in `Shared`, and a business's own things in its folder.

## Gates

People on foot use the gate nearest their parking space: the front gate (`Posts.PostFree`) or, once parking tier 6
opens it, the side gate (`Posts.Post1`). Each space keeps its gate as `spot.Gate = { Outside, Entrance }`.

## Where trees may stand

`Display.Room` asks the plot: the point must be on owned land (`Plot.OnLand`) and not blocked (`Plot.Blocked`): clear
of the HQ, bays and computer by `Land.KEEP_CLEAR`, and off the walkways from the gates to the registers
(`Land.WALKWAY_WIDTH`). `lot.Slots` is a grid of suggested spots (every `Land.SLOT_SPACING` studs) for Lot Workers
and FILL. `Plot.TreeBlocked` is the tree check (`Display.Room`, the cleanup of trees left on a no-go spot); it
uses the same zones as `Plot.Blocked`. The client's placement ghost (`Client.TreeLot.Carry`) checks the same rules
from `snapshot.Plot.Blocked` (`Boxes` kept `Clear` studs away, `Walks` of `Width`), with the same math as `DecorFit`.
Spacing between trees is `Models.PlacementRadius` (half the footprint, times `Trees.PLACEMENT_RADIUS_SCALE`, 1) times
`Land.TREE_GAP`.

## Parking spaces and the road

`Plot` measures the road (every asphalt part in `Workspace.World.Road*`) and gives each lot a lane: the one nearest
the lot, driven so the lot is on the driver's right (`lot.RoadZ`, `lot.RoadDir`, `lot.RoadStart`, `lot.RoadEnd`).
Each parking space gets a driving path (along the lane, a smooth quarter turn, straight in), a corner to back out
to, and a way to leave. See [Vehicles and traffic](VEHICLES.md).

The truck's route (`lot.TruckPath`) goes up the long side lane nearest the bays and backs up to them.

## Weather

Each lot day rolls a weather event (Snow, Snowstorm, Blizzard, Clear Skies) that sets snowfall, NPC walk speed and
customer spawn times. **Christmas Eve** is an hourly event: it only comes on the first new lot day after each real
hour and lasts that one lot day (the daily roll never picks it) (`Plot.GetWeather`, `Plot.NpcSpeedMultiplier`, `snapshot.Weather`). The HUD
shows it.

## Examples

**Runs on:** server.

```lua
local Plot = require(game.ServerScriptService.Modules.Systems.TreeLot.Plot)
local PlotRules = require(game.ReplicatedStorage.Modules.Shared.TreeLot.PlotRules)

print(Plot.Storage(lot), Plot.TurkeyCap(lot), Plot.Hq(lot).Name)
print(PlotRules.Check("Parking>=5 & Lights", lot.Save))
print(PlotRules.Check("Size>=1", lot.Save, "PumpkinPatch")) -- bare names in another area
print(PlotRules.Problem("Parkng>=5")) -- why it can't be read
```

## Verify changes

1. Tag something `ShowWhen = "Hq>=2"` in Lot1 and play: it is hidden on a level-1 lot, on every plot.
2. For a quick look at a bought state, mark it on your own test lot's save from a playtest server
   (`save.Areas.TreeLot.Extras.<Id> = true`), then open the lot.
