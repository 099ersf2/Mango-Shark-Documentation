# Items, carrying and shelves

Buying, carrying, pockets and stocking.

## At a glance

| | |
| --- | --- |
| Server | `Systems.Items`: `ItemService` (loose items), `Inventory`, `ShelfService`, `StoreService`, `CheckoutService`, `CargoService`, `ItemRequests` |
| Client | `Client.Items`: `Holding`, `Interact`, `Targeting`, `ViewArms`, `ShelfViews`, `ShelfHints`, `ItemViews` |
| Tuning | `Content.Items`, `Carry`, `Store` |
| Models | `ReplicatedStorage.Assets.Items`, `Boxes` ([how to edit them](#boxes-and-their-models)) |
| Packets | `Shared.Packets.Items` |

## Controls

| Action | Keyboard and mouse | Gamepad |
| --- | --- | --- |
| Drag: hold to carry, let go to drop | Left mouse button | R2 |
| Throw | Right click | L2 |
| Put in a pocket | F | Y |
| Closer or further | Mouse wheel | |
| Turn it, hold to keep turning | R | D-pad right |
| Stock everything held or pocketed, near the van's shelves | G | B |
| Take one out of the box pointed at | G | B |
| Put the picked hotbar goods on a shelf | Left mouse button | R2 |
| Weld it to the outside of the van ([Van](VAN.md#welding-things-to-the-outside)) | T | D-pad left |
| Pay at the counter | E | X |
| Drop what is out | Q | D-pad down |
| Pockets | 1 to 8, mouse wheel | Cycle |

On touch, tap to grab and tap again to drop. The other actions get a button when they make sense.

## Carrying

A grabbed item stays as far away as it was when you took it, the way round it was, and leans with your view. Your right
hand reaches out toward it. It lifts on your own screen at once, and the server confirms a moment later. Weight comes from `Mass`: light things snap to your view, a full box lags and slows you down. If it is
stuck behind something for 0.4 s, it slips out of your hands.

`F` works while you drag: on a single thing, or one at a time out of a box. Pressed before the thing has reached your hands,
it counts as soon as it does. Unpaid goods are refused.

With something in your hand and somebody right in front of you, a click punches with the free hand and the thing stays where
it is.

Things with `Pocket = true` go into the inventory: 5 slots, 3 more with the Backpack pass. Boxes never fit. The prompt only shows
for something that is paid for, small enough, and has room.

## First-person arms

`Client.Items.ViewArms` draws copies of the avatar's arms, sleeves included, in front of the camera. The real body is
hidden in first person.

| Doing | Arms you see |
| --- | --- |
| Nothing | None |
| Holding or dragging something | Right |
| Putting something in a pocket or on a shelf, throwing | Right, for a moment |
| Punching | Both. They stay up 4 s after the last punch (`READY_SECONDS`) |
| A weapon | Right, and the left while reloading |
| Driving | The avatar's own hands on the wheel (`Client.Items.Arms`) |

The poses are in `Client.Items.HandPlaces`; swings in first person are in `Client.Npc.WeaponView.Moves`, everything in third person is in `Client.Items.BodyMoves`.

## The body follows the view

Everybody else, and you in third person, sees the avatar do the same. `Client.Items.BodyAim` turns the head and chest to where the
player looks, and bends the real arms with `IKControl`. Things are held beside the body, so they can be seen from behind.

| Doing | What others see |
| --- | --- |
| Looking around | Head and chest turn. In a seat only the head |
| Something from the pockets, a weapon | In the right hand, beside the body: `BESIDE` and `ON_TOP` in `Client.Items.HandPlaces` |
| Dragging | One hand on a small thing, both on a big one. It is closer than in first person: `THIRD_PERSON` in `Content.Carry` |
| Punching, swinging, shooting, reloading | Moves made for third person, with both hands where they belong. The body turns to the target |
| Healing, eating, spraying, throwing, pocketing | A short move with the thing in the hand. The server starts it: `Gestures.Play(player, "Heal", itemId)` |
| Driving | Hands on the wheel. A weapon is put away |
| Knocked out, in the lobby or in a cutscene | Nothing: the animation plays |

Every move is in `Client.Items.BodyMoves`. To look at one, set the attribute `ForceMove` on `workspace` in Studio while playing: `Bat:0.13` freezes
everybody 0.13 seconds into a swing. Clear it afterwards.

Each device sends its look up to 10 times a second (`UnreliablePackets.Look`), and `Systems.Items.Looks` shares it as the player
attribute `Look`. It is only for looks: never aim or check a hit with it.

## Boxes and their models

| Folder in `ReplicatedStorage.Assets` | What is in it |
| --- | --- |
| `Items` | One model for each item id. `Candy2`, `Candy3` and so on are other looks of `Candy`, mixed on shelves |
| `Boxes` | The plain closed boxes `Large`, `Small`, `Frozen`. The game sizes them and puts on the item's name and number |
| `OpenBoxes` | One open box for each item, made by the team. `Large`, `Small`, `Frozen` are for items without their own: the game fills those |

### Edit an item or its box

1. Drag the model from `Assets.Items` or `Assets.OpenBoxes` into Workspace.
2. Change it: colors, meshes, new parts. Keep its name.
3. Resize the invisible part `Hitbox` so it fits around everything. It is the size the game uses.
4. Drag it back into the same folder. Delete the old one if you worked on a copy.

It changes everywhere: in the hand, on shelves, in boxes, on pallets and in the UI. Closed boxes need no model.

| In the model | What it does |
| --- | --- |
| Part `Hitbox` | The size and the middle. Invisible, and never shown in the game |
| Attachment `Grip` in the Hitbox | Where the hand holds it. Without one: the middle |
| Model attribute `Hold` = `OnTop` | It rests on top of the hand, like the pie |
| Attachment `Muzzle` | Where shots come out: `Pistol`, `Taser` |
| Part attribute `Detail` | Left out on shelves and in boxes, to keep them fast |

The front is −Z. A box's long side goes along X.

An open box is named after its item. Give its goods the number attribute `Unit` (1, 2, 3…) and they go away one by one. The closed
box takes its size from it.

An item without a model is a plain block of its `Size` and `Color`. `Shared.Items.ItemLooks` puts it all together. Pallets, price
signs and price cards are still built there by code.

## Shelves and cargo

### Stocking

| Way | What it does |
| --- | --- |
| Press `G` | Puts away the held box or item. With empty hands: everything customers buy from your pockets |
| Point a carried box at a shelf | It unpacks itself, and goes on with the next place when one is full |
| Pick goods in the hotbar and click a shelf | Puts one there. Hold for more |
| Let go of a single item over a shelf | It goes there |

`G` works within 12 studs of a shelf (`Content.Carry.STOCK_REACH`). It fills places with the same item first, then empty
ones, the nearest first, and cold ones for what melts. Places with room light up green. A box of 12 takes about 0.6 s; the
times are the `STOCK_` values in `Content.Carry`, and the Packer skill shortens them.

Each unit is one `Items.Stock` packet, and the server checks reach, room and that you have it.

A shelf slot holds one kind of item, as many as fit. Only counts are stored, as attributes on the slot; clients draw the
goods. Loose cargo that comes to rest in the van is fixed to it, so it never flies around on the road.

**Ice cream** is worth half once it has been off a cold shelf too long.

## Stores

A `PalletSpot` sells boxes, an `ItemSpot` sells single things, and a `ShelfSpot` is a shelf board with a few things on it. Buying takes three steps:

1. Drag it off the pallet (**Pick up to buy**). A yellow tag shows its price.
2. Put it on the **counter**. The register adds up everything on it, from everybody.
3. Press **Pay** at the register. The register and the tags turn green and say PAID, and a receipt lists what you got.

Nothing is bought straight off the shelf. Unpaid goods can't be pocketed, stocked, sold or loaded. Taken 40 studs from the store, put in the van, or left lying for
60 s, they go back to their place. Stock doesn't come back when the building unloads.

On the server an unpaid item has the attribute `Price`; paying swaps it for `Paid`. Ask `ItemService.IsUnpaid(item)`
before a new system uses an item.

Treasure is only found, never sold in a store: see [Exploring and treasure](EXPLORING.md).

## Limits

- Goods picked in the hotbar go on a shelf that has room when you click it. Put them away first to take something off.
- First-person arms need an R15 avatar. They show classic shirts, not 3D (layered) clothing.
- Not tested: two people at the same shelf or box, real phones, slots 6 to 8 with the pass.
- There is no pallet jack.
