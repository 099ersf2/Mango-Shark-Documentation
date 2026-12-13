# Attributes

Attributes the game reads or sets, and who owns them.

## On plots and plot parts

| Attribute | On | Set by | Meaning |
| --- | --- | --- | --- |
| `ShowWhen`, `HideWhen` | Anything in a plot | You, in Studio | Upgrade conditions ([Plot and upgrades](../PLOT.md#changing-the-plot-for-upgrades)) |
| `Centre` | `Workspace.Lots.Lot1` | You, in Studio | The point turned copies spin around (the middle of Lot1's road) |
| `CopyOf`, `Offset`, `Turn` | `Workspace.Lots.Lot2`..`Lot4` | You, in Studio | Build this plot as a copy of Lot1, turned by Turn degrees and moved by Offset ([Plot](../PLOT.md#one-plot-template)) |
| `ViewFocus`, `ViewToRoad` | `Workspace.Lots.LotN` | Plot | Where the plot picker's camera looks, so it works before a far plot has streamed in |
| `SaveName` | `Workspace.Lots.LotN` | LotService | The lot running there (the plot picker reads it) |
| `Weather` | the plot | Plot | Today's weather |
| `LotBaseTransparency`, `LotBaseCollide` | plot parts | Plot | A part's own look, kept while it is hidden |
| `LotId` | the computer's `ManagerPrompt`; the player | Plot; LotService | Which plot |

## On characters

| Attribute | Set by | Meaning |
| --- | --- | --- |
| `CustomerName` | Customers | Shown on the card ("Ava's family") |
| `WantSpecies`, `WantSize`, `Budget`, `HighDemand` | Customers | What a tree customer wants |
| `WantTurkey`, `Gold` | Customers | A turkey buyer, and whether the turkey is gold |
| `Rich` | Customers | A rich customer (gold gem badge) |
| `Family` | Customers | How many are in their family |
| `Leader` (ObjectValue, not an attribute) | Customers | On each family member: the customer who leads them (clicks select the leader) |
| `StaffId`, `Role` | Staff | An employee, and their role's name |
| `Status`, `Stamina`, `Cold`, `OnBreak`, `Held` | Staff | What they are doing, warmth left 0–1, cold meter 0–1 (`1 − Stamina`), warming up, sent to warm up by a player |
| `BaseLotWalkSpeed` | Plot | Walk speed before the weather |

Family members are models named `CustomerFamily` (no card); customers are named `Customer`.

## On vehicles

| Attribute | On | Meaning |
| --- | --- | --- |
| `RideHeight`, `Length` | `Root` | Studs from ground to Root; vehicle length |
| `BedCenter`, `BedSize` | the truck's `Root` | Where cargo sits on the flatbed |
| `Order` | a customer's car | The order number it waits for |
| `CarriedBy` | a customer's car | User id carrying its tree (-1 for a worker); that player's screen makes the car glow |

## On trees, turkeys and decor

| Attribute | On | Meaning |
| --- | --- | --- |
| `TreeId`, `Size` | tree models | Which tree; its size (the placement ghost reads it) |
| `Room` | decor models | Cached room it takes |
| `DecorIndex` | placed decor | Its index in `save.Decor.Placed` |
| `Sleeping`, `Perched` | turkeys | What the turkey is doing |

## On UI

| Attribute | On | Meaning |
| --- | --- | --- |
| `Sound` | any button | The sound it plays instead of `Click` |
| `Silent` | any button | No click sound |
| `EdgeFromFill` | a button's `UIStroke` | Its color follows the button's fill (`Contrast.Edge`) |
| `HintKey` | a button with `InputAction` | Which of the action's keyboard keys its keycap shows (`KeyCode` name, e.g. `D`) |
| `Showing` | ViewportFrames | What `Views` last put in it |
