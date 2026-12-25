# Building structures and the van

How to replace the flat pads and the test van with real models. No code needed.

## At a glance

| | |
| --- | --- |
| Buildings go in | `ServerStorage.Structures.<Kind>` |
| Vans go in | `ServerStorage.VanModels` |
| Tools | `ServerStorage.StructureTools`: `NewMarkers`, `StockShelves`, `Check`, `CheckVan` |

A kind with no models uses a flat pad with its markers, so the game always runs. Several models in a folder are picked
at random.

## Build a building

1. Open **View > Command Bar** and paste this. It puts a set of see-through markers in front of the camera:

    ```lua
    require(game.ServerStorage.StructureTools.NewMarkers)("House")
    ```

2. The big white box is the **Footprint**. Resize it to cover the whole building. Its bottom is the ground, and the side
   that says **FRONT** faces the road.
3. Build inside it. Move each marker to where it belongs, with its own FRONT the way it points. Copy the ones you need
   more of (keep the name) and delete the rest.
4. Put your parts in the same model, anchor them, and name the model.
5. Move the model to `ServerStorage.Structures.House`.
6. Run the checker, and fix every line that says **FIX**:

    ```lua
    require(game.ServerStorage.StructureTools.Check)("House")
    ```

7. Press Play. The game hides the markers.

## Kinds

| Kind | Must have | Can also have | Largest size | Most parts |
| --- | --- | --- | --- | --- |
| `House` | `Door`, `CustomerSpot` | `LootSpot` | 120 × 80 × 110 | 150 |
| `Shop` | `Door`, `CustomerSpot` | `ShelfSpot`, `ItemSpot`, `Checkout`, `LootSpot`, `RobberSpot` | 140 × 80 × 110 | 200 |
| `GasStation` | `Pump` | `ShelfSpot`, `ItemSpot`, `Checkout`, `SignText`, `RobberSpot` | 200 × 80 × 150 | 250 |
| `BulkStore` | `PalletSpot`, `Checkout` | `ShelfSpot`, `ItemSpot`, `SignText`, `LootSpot`, `RobberSpot` | 420 × 120 × 320 | 600 |
| `RoadStore` | `PalletSpot`, `Checkout` | `ShelfSpot`, `ItemSpot`, `SignText`, `LootSpot`, `RobberSpot` | 200 × 80 × 150 | 300 |
| `CarShop` | `UpgradeDesk`, `CarLift` | `SignText`, `LootSpot` | 200 × 80 × 150 | 300 |
| `Landmark` | | `LootSpot`, `RobberSpot` | 200 × 250 × 200 | 250 |
| `Prop` | | | 60 × 120 × 60 | 25 |
| `Destination` | `GiftDesk` | `SignText` | 320 × 200 × 280 | 800 |

## Markers

| Marker | What happens there |
| --- | --- |
| `Door` | A doorbell. Somebody comes out to buy |
| `CustomerSpot` | Where they stand |
| `Pump` | The pump itself: gets a nozzle on a 26-stud hose, so the van must fit close by. See [Your own pump](#your-own-pump) |
| `PalletSpot` | A pallet of boxes for sale |
| `ItemSpot` | Single things for sale. Attribute `ItemId` or `Category` chooses what |
| `ShelfSpot` | A board of a shelf that sells things. `StockShelves` makes these. See [Shelves that sell](#shelves-that-sell) |
| `Checkout` | The counter where goods are paid for. Make the marker as big as your counter: its top is where goods lie, and the game puts a register on its right end. Without one, a counter appears near the front |
| `LootSpot` | Something small and free, sometimes |
| `CarLift` | Where the van parks to be upgraded |
| `UpgradeDesk` | Opens the upgrade menu. An empty marker gets the game's workbench (`Assets.Shop.UpgradeDesk`), its front toward −Z |
| `RobberSpot` | Where robbers may come from |
| `GiftDesk` | Where the ending is chosen |
| `SignText` | The city's or the store's name is written on its front |

A model may also have the attributes `Weight` (how often it is picked), `Biomes` ("Desert, Coast"; [all 15](WORLD.md#kinds-of-country)), `MinDistance`,
`MaxDistance` and `MinSpacing`.

## Doors that open

Name the part, and it works. No marker, no script.

| Part name | What it does |
| --- | --- |
| `CarDoor` | A garage door. Rolls up when the van drives at it from up to 46 studs. Shuts once the whole van, trailers included, stands still inside. Opens again when somebody gets in at the wheel or the van drives off. Never shuts on a player |
| `PlayerDoor` | Swings on its side edge, away from whoever walks up, and falls shut behind them. Attribute `HingeRight = true` moves the hinge |

One part is one whole door: make it exactly as big as the opening. The game draws the slats, the rail and the handles in its color.

## Shelves that sell

1. Build the shelves as Models with "Shelf" in their name, such as `SnackShelf`. Boards must lie flat.
2. Click the building, or only the shelves you want to fill.
3. Open **View > Command Bar** and run one of these:

    ```lua
    require(game.ServerStorage.StructureTools.StockShelves)()          -- a mix
    require(game.ServerStorage.StructureTools.StockShelves)("Snack")   -- one category
    require(game.ServerStorage.StructureTools.StockShelves)("Soda")    -- one item
    ```

4. Every board now has a green see-through `ShelfSpot`. Copy the shelf and the copy sells too.
5. Put the building in `ServerStorage.Structures.<Kind>`. If it was there already, replace it with the new one.

Example: for a soda aisle, select two shelves and run the command with `"Soda"`. For the rest, select the others and run it
without a name.

Running it again replaces the markers. The names are in `Content.Items`. How full shelves are is `SHELF` in `Content.Store`:
`FILL` is the share of places that have something, `STOCK` how many of a thing. What the mix has is `SHELVES`.

Players carry things to the `Checkout` and pay there. A building with an empty `Pump` or `Checkout` marker gets the game's own
pump or counter.

## Your own pump

Make the `Pump` marker as big as your pump, its front (−Z) toward the van. The game hangs a nozzle and a hose on it. The
test pump on empty pads is `ReplicatedStorage.Assets.Shop.Pump`. All of these are optional and go inside the marker:

| Piece | What it does |
| --- | --- |
| Attachment `NozzleRest` | Where the nozzle hangs, its spout along +Z. Without it: the right side of the front |
| Attachment `HoseStart` | Where the hose comes out. Without it: the top, over the nozzle |
| SurfaceGui `Display` with TextLabels `Total` and `Note` | Shows the money spent, and AUTO PAY or NOT ENOUGH CASH. Set its Adornee to your screen part |

## Build the van

The vans in the game are in `ServerStorage.VanModels`: `StarterVan`, made from the `Van` model in Workspace, `BigVan`, made
from `Semi`, and `LongVan`, with two trailers. All three were finished by hand (trailers, dashboard) and have the attribute `ByHand`, which stops the tool from
replacing them. Take it off to build one anew from Workspace, without those changes. After changing one of those models, stop the game and run `require(game.ServerStorage.StructureTools.OrganizeVan)()` in the command bar. It builds
both again and leaves the originals alone. Keep the names of the groups in `Van`: the tool finds the pieces by them. The cab of
`Semi` is recognised by being the same as the cab of `Van`, so change them together.
The height of the cab may differ: the tool measures it from the driver's seat.

To build another van from nothing, the test van is the size to copy: about **9 wide, 20 long and 9.9 high**, 6.8 studs of headroom, a 5-stud aisle and
3-stud wheels. The nose points along −Z.

1. Build a model in `ServerStorage.VanModels` with these pieces. Everything else is only looks.

    | Piece | What it is |
    | --- | --- |
    | `Chassis` | A flat, low frame between the wheels, and the model's PrimaryPart. May be invisible |
    | `DriverSeat` | A `VehicleSeat` facing forward |
    | `PassengerSeat1` | A `Seat` beside the driver. `PassengerSeat2` and `PassengerSeat3` are optional, may be in the back and face any way |
    | `WheelFL`, `WheelFR`, `WheelRL`, `WheelRR` | The wheels. The axle is the X axis. `WheelRL2` and `WheelRR2` are an optional second rear axle |
    | `BackDoorLeft`, `BackDoorRight` | Closed, each with an Attachment `Hinge` on the hinge line |
    | `CargoZone` | An invisible box filling the inside of the back |
    | `FuelCap`, `RepairPoint`, `CashBox` | Where to refuel, where to repair (the nose), where robbers grab cash |
    | `HeadlightLeft`, `HeadlightRight` | Their front face shines |
    | Shelf places | Attachments with `Id` ("L-2-3"), `Cold` (true or false) and `SlotSize`, facing the aisle |

2. Don't weld or unanchor anything. The game does that, and adds prompts, lights and sounds.
3. Select it and run `require(game.ServerStorage.StructureTools.CheckVan)()`.
4. Put its name in `Content.Vans`, in `Tiers.Small.Model`.

Optional: `TaillightLeft`, `TaillightRight`, `SteeringWheel` (the driver's hands go on it), `Gauges` (copy it from the test
van with its `Dials`: gas, speed and health), the attribute `Paint` (`true` or `"Trim"`) on parts that take
the paint, and `NeedsPart = "ExtraShelves"` (or `ColdShelf`, `Doors`, `Lights`, `Engine`) on parts that come with an
upgrade. Keep the same shelf `Id`s in every size of van, so stock survives an upgrade.

More optional pieces: `Ramp` (behind the back doors, solid only while parked with them open), `StandSpot` (where somebody
who gets up on the move stands), `CabDoorLeft` and `CabDoorRight`.

Attributes make parts work, with no code:

| Attribute | On a part, it means |
| --- | --- |
| `Switch`, `SwitchName` | This part has the prompt. The switch is listed in `Content.Vans`, `Switches` |
| `Moves` with `Turn` or `Slide` | It turns or slides when that switch is on, around an Attachment `Hinge` |
| `Rolls` | It rolls up like a blind |
| `ShownWhen`, `HiddenWhen`, `LitWhen` | It shows, hides or glows with a switch |
| `Trophy` | It appears after that many cities |
| `TurboFlame`, `TurboButton` | Fire comes out of it, or it glows when the turbo is ready |

On a shelf place, `Inside` names the switch it is behind, and `Fits` is the most items it takes. The top of
`Shared.Van.VanModel` has the full list.

## Items

A model in `ReplicatedStorage.Assets.Items` named after the item id (`Chips`, `Soda`) is that item everywhere:
in the hand, on shelves, in boxes and in the UI. [How to edit one](ITEMS.md#edit-an-item-or-its-box).

## Limits

- The command bar keeps the first copy of a tool it loads. If its rules changed, reopen the place.
- Loose models in Workspace are moved away while the game runs, so they never block the road. The attribute
  `KeepInGame = true` keeps one.
