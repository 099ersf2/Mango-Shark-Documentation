# Trees and bays

Trees on the lot and the drop-off bays they come from: planting, moving, pricing, and sold trees waiting for their
car.

!!! info "Status"

    Current. Last verified: 2026-11-30 in Studio (planting, saving trees, bundles in bays). **Not verified:** moving
    a tree on a touch screen.

## At a glance

| Concern | Details |
| --- | --- |
| Runtime | Server: `Systems.TreeLot.Display`. Client: `Client.TreeLot.Carry`, `Client.TreeLot.Aim` |
| Tuning | `Content.TreeLot.Trees` (species, sizes, prices), `Content.TreeLot.Land` (`TREE_GAP`, `ROTATE_STEP`, `KEEP_CLEAR`) |
| Models | `Assets.Models.Trees.SPineTree` / `M…` / `L…` and `Assets.Models.TreeBundles.Pine.SPineBundle` / `M…` / `L…` (one per species shape), via `Shared.TreeLot.Models` |
| Actions | `Place`, `AutoFill`, `CarrySize`, `CarryDone`, `SellBack` |
| Saved | `save.Bays`, `save.Display` (each tree: species, size, height, position relative to the plot, turn) |

## Bays

The plot's `DropOffs` hold four bays (`Economy.BAYS`). A bay holds either **one species** of tree in any sizes (shown
as the owner's bundles) or **one decor crate**. Deliveries fill them (`Display.AddToBays`, `Display.AddCrate`). Its
prompt reads "Take trees" or "Unpack decor". A bay of trees can be sold back from the Supplier tab for
`Economy.SELL_BACK` of the wholesale price.

## Planting

1. The player uses a bay's prompt and carries that bay (carry Kind `Bay`).
2. A see-through copy of the tree follows the mouse (or stands in front of the character on gamepad and touch). It is
   green where the tree fits and red where it doesn't (the same rules as `Display.Room`). Its outline draws on top,
   so it shows through trees in front. While PLACE is grey a red line over the bar says why: "That's off your land",
   "Too close to the HQ, a path or the drop-offs", "Too close to another tree" or "Aim at an empty spot on your lot"
   (2026-12-14). The tree you carry fades for you while the camera is inside it.
3. Controls (input context `TreeLotCarry`):

| Action | Keyboard / mouse | Gamepad |
| --- | --- | --- |
| Place | click | R2 |
| Rotate | R | L1 |
| Next size the bay has | F | Y |
| Fill nearby free spots with this size | G | X |
| Done | Q | B |

When the bay runs out of trees, whoever is placing from it stops: the place bar closes and the bundle leaves their
hands, with the toast "No trees of that kind left in the bay." (not for the player who took the last tree themselves, by
planting or FILL: `Display.TakeFromBay`'s `taker`, 2026-12-14). That happens however it ran out: planting the last
tree, a lot worker or teammate taking the last ones, selling the bay back, or the bay being refilled with another
kind (`Display.RefreshBays` checks every carrier; the carry remembers its `Species`). If only the chosen size runs out,
the bar switches to a size the bay still has.

The server places it with `Display.Place(lot, species, size, point, degrees)`; the tree gets a random height for its
size (`Trees.HEIGHT`) and a label with its species, size, height and price.

## Moving a tree

A tree for sale (not reserved or sold) has a **Move tree** prompt (F, held 0.8 s, within 6 studs; E is "Carry to car", 2026-12-14). The player picks it up (carry Kind `Move`), the
tree hides, and they put it down anywhere it fits with the same ghost, PLACE and ROTATE. PUT BACK (or leaving) puts it
back where it stood. Customers ignore a tree while it is being carried.

## Prices

| Species | HQ | Sell (S / M / L) | Wholesale (S / M / L) |
| --- | --- | --- | --- |
| Pine | 1 | 85 / 95 / 125 | 25 / 30 / 45 |
| Birch | 1 | 80 / 100 / 125 | 25 / 30 / 45 |
| Maple | 1 | 95 / 125 / 150 | 30 / 42 / 55 |
| Spruce | 2 | 140 / 180 / 220 | 40 / 60 / 75 |
| Cedar | 2 | 170 / 220 / 280 | 55 / 70 / 90 |
| Gingerbread Tree | 3 | 340 / 450 / 600 | 110 / 150 / 200 |

Each HQ level's species earn more per tree than the last. What a sale earns is also multiplied
by the HQ sales bonus ([Plot and upgrades](PLOT.md#upgrades)).


Players don't set prices. Every lot sells at the species' fair **Medium** price (`Trees.TypicalPrice`), and Small and
Large follow by `Trees.SIZE_PRICE` (×0.75 and ×1.4): `Trees.RetailPrice(medium, size)` (`Display.Price` adds weather
and damage). Old saves still have `save.Prices`, but nothing reads it. A species' fair price is
`Trees.TypicalPrice(species)` (wholesale × `TYPICAL_MARKUP`); customers' budgets and price reviews compare against it.

## Sold trees

When a customer pays, their tree gets an **order number**, a gold highlight and a "Carry to car" prompt
(`Display.MarkOrder`). A player or a Lot Worker picks it up (`Display.PickUpOrder`) and carries it as a bundle on the shoulder
(`Npc.Hold`); the real tree goes on the car's roof lying down, tip forward (`Npc.RoofLoad`). The
car waiting for it glows for the carrier. A player can take an order a worker is walking to: the worker stops.

| Tree field | Meaning |
| --- | --- |
| `Reserved` | The customer standing at it, before they pay |
| `Order` | Order number after they paid |
| `Carrier` | Who carries it now (player or worker character) |
| `ClaimedBy` | The worker walking to it (a player may still take it) |

## Examples

**Runs on:** server.

```lua
local Display = require(game.ServerScriptService.Modules.Systems.TreeLot.Display)

-- Put a medium Pine at a ground point, turned 30 degrees
local tree = Display.Place(lot, "Pine", "Medium", Vector3.new(10, 0, -20), 30)
if not tree then
	warn("no room there")
end

-- Is there room for a large tree here?
print(Display.Room(lot, Vector3.new(0, 0, 0), "Large"))

-- The trees customers can buy right now
print(#Display.ForSale(lot))
```

## Verify changes

- Plant a tree, leave, rejoin: it stands in the same place at the same turn.
- Try to plant on a path: the ghost is red and the server says "No room there".

## Candy Cane trees

The Candy Cane models (`Assets.Models.Trees.Robux.CandyCanes.<Red|Green|Blue>`) were built lying along +X.
`Shared.TreeLot.Models` stands them up (hook on top) and turns them so the bow and bell face the front (-Z) and the
hook curls off to the side, seen in profile from the front (fixed 2026-12-13; they used to face the bow sideways with
the hook pointing away).

In the supplier, a Candy Cane card without the pass shows the tree under a big lock, "Candy Cane pass · click to buy"
and a gold UNLOCK WITH THE PASS bar; clicking anywhere on the card sends the shop's `Buy` action for the pass
(Roblox's purchase prompt). Other locked trees (HQ level) just show the lock.
