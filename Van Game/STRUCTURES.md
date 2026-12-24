# Building structures and the van

How to replace the flat pads and the test van with real models. No code needed.

## At a glance

| | |
| --- | --- |
| Buildings go in | `ServerStorage.Structures.<Kind>` |
| Vans go in | `ServerStorage.VanModels` |
| Tools | `ServerStorage.StructureTools`: `NewMarkers`, `Check`, `CheckVan` |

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
| `Shop` | `Door`, `CustomerSpot` | `ItemSpot`, `Checkout`, `LootSpot`, `RobberSpot` | 140 × 80 × 110 | 200 |
| `GasStation` | `Pump` | `ItemSpot`, `Checkout`, `SignText`, `RobberSpot` | 200 × 80 × 150 | 250 |
| `BulkStore` | `PalletSpot`, `Checkout` | `ItemSpot`, `SignText`, `LootSpot`, `RobberSpot` | 420 × 120 × 320 | 600 |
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
| `Checkout` | The counter where goods are paid for. Make the marker as big as your counter: its top is where goods lie, and the game puts a register on its right end. Without one, a counter appears near the front |
| `LootSpot` | Something small and free, sometimes |
| `CarLift` | Where the van parks to be upgraded |
| `UpgradeDesk` | Opens the upgrade menu |
| `RobberSpot` | Where robbers may come from |
| `GiftDesk` | Where the ending is chosen |
| `SignText` | The city's or the store's name is written on its front |

A model may also have the attributes `Weight` (how often it is picked), `Biomes` ("Desert, Coast"), `MinDistance`,
`MaxDistance` and `MinSpacing`.

## Your own pump

Make the `Pump` marker as big as your pump, its front (−Z) toward the van. The game hangs a nozzle and a hose on it. The
test pump on empty pads is `ReplicatedStorage.Assets.Shop.Pump`. All of these are optional and go inside the marker:

| Piece | What it does |
| --- | --- |
| Attachment `NozzleRest` | Where the nozzle hangs, its spout along +Z. Without it: the right side of the front |
| Attachment `HoseStart` | Where the hose comes out. Without it: the top, over the nozzle |
| SurfaceGui `Display` with TextLabels `Total` and `Note` | Shows the money spent, and AUTO PAY or NOT ENOUGH CASH. Set its Adornee to your screen part |

## Build the van

The test van is the size to copy: about **9 wide, 20 long and 9.9 high**, 6.8 studs of headroom, a 5-stud aisle and
3-stud wheels. The nose points along −Z.

1. Build a model in `ServerStorage.VanModels` with these pieces. Everything else is only looks.

    | Piece | What it is |
    | --- | --- |
    | `Chassis` | A flat, low frame between the wheels, and the model's PrimaryPart. May be invisible |
    | `DriverSeat` | A `VehicleSeat` facing forward |
    | `PassengerSeat1` to `PassengerSeat3` | `Seat`s: one beside the driver, two in the second row |
    | `WheelFL`, `WheelFR`, `WheelRL`, `WheelRR` | The wheels. The axle is the X axis |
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

## Items

A model in `ReplicatedStorage.Assets.Items` named after the item id (`Chips`, `Soda`) replaces its placeholder everywhere:
in the hand, on shelves, in boxes and in the UI. The front is −Z.

## Limits

- The command bar keeps the first copy of a tool it loads. If its rules changed, reopen the place.
- Loose models in Workspace are moved away while the game runs, so they never block the road. The attribute
  `KeepInGame = true` keeps one.
