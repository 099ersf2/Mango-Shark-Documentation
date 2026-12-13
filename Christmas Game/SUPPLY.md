# Supplier and delivery truck

Buying trees and decor, and the truck that brings them.

!!! info "Status"

    Current. Last verified: 2026-11-30 in Studio: the truck drives the lane, backs up to the bays and leaves with
    traffic; an order is saved within 4 s. **Not verified:** the truck skipping a run with no orders (logic only).

## At a glance

| Concern | Details |
| --- | --- |
| Runtime | Server: `Systems.TreeLot.Supply`. Client: Tree Supplier and Catalog tabs of `Client.TreeLot.Manager` |
| Tuning | `Economy.SUPPLY_REFRESH` (300 s), `TRUCK_INTERVAL` (60 s), `UNLOAD_SECONDS`, `RETURN_TRUCK` (20 s), `BAYS`, `MAX_ORDER_LINES`; `Trees.Species[*].Supply` and `.Wholesale` |
| Action | `Order { Trees = { { Species, Size, Count } }, Decor = { [id] = count } }` |
| Saved | `save.Pending` (orders on their way), `save.RecentOrders`, `save.NextOrder` |

## The supplier

The supplier has a limited stock of each species and size, refilled every `SUPPLY_REFRESH` seconds (between the
species' `Supply` min and max; large trees a few fewer). Species above the lot's HQ level are locked. The refill
is silent: there's no toast for it, since nothing was delivered.

An order is paid at once and must fit:

- trees waiting in bays + trees on their way + this order ≤ delivery storage (`Plot.Storage`), and
- at most `BAYS` bays in use at once: one per species, one per decor crate.

## The truck

A truck run is scheduled every `TRUCK_INTERVAL` seconds. When it is time to leave:

- **No orders:** no truck comes.
- **Orders:** the truck (the owner's `DelivryTruck`) carries them on its flatbed (a bundle for every 4 trees, up to
  18, and the decor crate). It drives the lot's lane from the start of the road, honks, turns up the side lane, backs
  up to the bays and unloads the moment it parks (the bundles fly off at once; `UNLOAD_SECONDS` is no longer used),
  then drives on with traffic. With **Instant Delivery** the truck starts 45 studs up the road from the lot's
  turn (`INSTANT_ROAD`) instead of at the start of the road, so it parks at the bays in about 7 s. An order placed
  while that truck is already on its way in (it hasn't started unloading, `truckRun.Unloading`) gets onto it: it's
  added to the run's orders and the bed is reloaded with the new bundles, so in co-op a partner's order a moment
  after yours comes on the same truck instead of waiting for the next one.

The runs keep their schedule in the background, but players only see a countdown while an order is on its way: the
HUD's DELIVERY ARRIVING bar and the cart's "Your order arrives in …" (from `snapshot.DeliveryAt`). With nothing
ordered the cart just says "Arrives within 01:00 of ordering".

When a truck unloads, the lot gets one toast saying what came, such as "Your delivery arrived: 12 trees and a decor
crate." A stop with nothing ordered says nothing.

Unloading moves each order from `save.Pending` into the bays (`Display.AddToBays`) and decor into a crate
(`Display.AddCrate`; with no free bay the decor goes straight to storage). A lot that reopens with orders still on
their way gets a truck after `RETURN_TRUCK` seconds.

## Examples

**Runs on:** client.

```lua
local State = require(game.ReplicatedStorage.Modules.Client.TreeLot.State)

State.Action("Order", {
	Trees = { { Species = "Pine", Size = "Medium", Count = 8 } },
	Decor = { Snowman = 1 },
})
```

The snapshot tells the client what is coming: `Stock`, `RestockAt`, `Incoming` (trees on their way), `Deliveries`,
`NextTruckAt`, `DeliveryAt`, `TruckHere`, `DecorStored`.

## Verify changes

- Order trees, then read `snapshot.Incoming`; when the truck has unloaded, `snapshot.Bays` has them and `Incoming`
  is 0.
- With no orders, watch a lot for two truck intervals: no `Truck` model appears in the lot's `Runtime`.
