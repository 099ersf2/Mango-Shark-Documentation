# Items, carrying and shelves

Buying, carrying, pockets and stocking.

## At a glance

| | |
| --- | --- |
| Server | `Systems.Items`: `ItemService` (loose items), `Inventory`, `ShelfService`, `StoreService`, `CargoService`, `ItemRequests` |
| Client | `Client.Items`: `Holding`, `Interact`, `Targeting`, `ShelfViews`, `ItemViews` |
| Tuning | `Content.Items`, `Carry`, `Store`, `ItemLooks` |
| Packets | `Shared.Packets.Items` |

## Controls

| Action | Keyboard and mouse | Gamepad |
| --- | --- | --- |
| Grab, buy, take, put on a shelf | Left click | R2 |
| Throw | Right click | L2 |
| Put in a pocket | F | Y |
| Turn it | R | D-pad right |
| Keep stocking from a box | G | B |
| Drop what is out | Q | D-pad down |
| Pockets | 1 to 8, mouse wheel | Cycle |

Touch gets a button for each one that makes sense right now.

## Carrying

A grabbed item floats in front of you and follows your view. It lifts on your own screen at once, and the server confirms
a moment later. Weight comes from `Mass`: light things snap to your view, a full box lags and slows you down. If it is
stuck behind something for 0.4 s, it slips out of your hands.

Things with `Pocket = true` go into the inventory: 5 slots, 3 more with the Backpack pass. Boxes never fit.

## Shelves and cargo

A shelf slot holds one kind of item, as many as fit. Only counts are stored, as attributes on the slot; clients draw the
goods. Loose cargo that comes to rest in the van is fixed to it, so it never flies around on the road.

**Ice cream** is worth half once it has been off a cold shelf too long.

## Stores

A `PalletSpot` sells boxes and an `ItemSpot` sells single things. What stands there is only a display until it is paid
for, so nothing can be carried out unpaid. Stock doesn't come back when the building unloads.

## Limits

- Not tested: two people at the same shelf or box, real phones, slots 6 to 8 with the pass.
- There is no pallet jack.
