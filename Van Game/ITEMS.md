# Items, carrying and shelves

Buying, carrying, pockets and stocking.

## At a glance

| | |
| --- | --- |
| Server | `Systems.Items`: `ItemService` (loose items), `Inventory`, `ShelfService`, `StoreService`, `CheckoutService`, `CargoService`, `ItemRequests` |
| Client | `Client.Items`: `Holding`, `Interact`, `Targeting`, `Arms`, `ShelfViews`, `ShelfHints`, `ItemViews` |
| Tuning | `Content.Items`, `Carry`, `Store`, `ItemLooks` |
| Packets | `Shared.Packets.Items` |

## Controls

| Action | Keyboard and mouse | Gamepad |
| --- | --- | --- |
| Drag: hold to carry, let go to drop | Left mouse button | R2 |
| Throw | Right click | L2 |
| Put in a pocket | F | Y |
| Closer or further | Mouse wheel | |
| Turn it, hold to keep turning | R | D-pad right |
| Change the way it turns | T | D-pad left |
| Take one out of a box | G | B |
| Pay at the counter | E | X |
| Drop what is out | Q | D-pad down |
| Pockets | 1 to 8, mouse wheel | Cycle |

On touch, tap to grab and tap again to drop. The other actions get a button when they make sense.

## Carrying

A grabbed item stays as far away as it was when you took it, the way round it was, and leans with your view. Your hands
reach out toward it. It lifts on your own screen at once, and the server confirms a moment later. Weight comes from `Mass`: light things snap to your view, a full box lags and slows you down. If it is
stuck behind something for 0.4 s, it slips out of your hands.

Things with `Pocket = true` go into the inventory: 5 slots, 3 more with the Backpack pass. Boxes never fit.

## Shelves and cargo

**Point a carried box at a shelf and it unpacks itself**, one item at a time. Places with room light up green. A single
item goes on the shelf you let go over.

A shelf slot holds one kind of item, as many as fit. Only counts are stored, as attributes on the slot; clients draw the
goods. Loose cargo that comes to rest in the van is fixed to it, so it never flies around on the road.

**Ice cream** is worth half once it has been off a cold shelf too long.

## Stores

A `PalletSpot` sells boxes and an `ItemSpot` sells single things. Buying takes three steps:

1. Drag it off the pallet. A yellow tag shows its price.
2. Put it on the **counter**. The register adds up everything on it, from everybody.
3. Press **Pay** at the register. The register and the tags turn green and say PAID, and a receipt lists what you got.

Unpaid goods can't be pocketed, stocked, sold or loaded. Taken 40 studs from the store, put in the van, or left lying for
60 s, they go back to their place. Stock doesn't come back when the building unloads.

On the server an unpaid item has the attribute `Price`; paying swaps it for `Paid`. Ask `ItemService.IsUnpaid(item)`
before a new system uses an item.

## Limits

- Not tested: two people at the same shelf or box, real phones, slots 6 to 8 with the pass.
- Touch has no button to change the way an item turns.
- There is no pallet jack.
