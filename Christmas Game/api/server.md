# Server systems

Modules in `ServerScriptService.Modules.Systems.TreeLot`. All run on the server.

```lua
local TreeLot = game.ServerScriptService.Modules.Systems.TreeLot
local LotService = require(TreeLot.LotService)
```

## LotService

Runs the lots on this server; every other system plugs into it. Guide: [Lots, saves and co-op](../LOTS_AND_SAVES.md).

| Function | Returns | Does |
| --- | --- | --- |
| `Hook(name, fn, order?)` | | Adds a handler for a lot event (table below). Lower `order` runs first (default 100) |
| `Run(name, ...)` | | Runs every handler of a hook (for hooks one system raises for others, like `Registers`) |
| `Action(name, fn)` | | Handles `Packets.Lot.Action(name, args)`: `fn(player, lot, args)`. The player is always a member on that lot. Names must be unique |
| `Get(player)` | lot? | The lot the player plays on |
| `All()` | `{ [plotName]: lot }` | Every open lot |
| `Changed(lot)` | | Marks the lot changed: clients get a new snapshot within 0.25 s |
| `Toast(lot, text, kind?)` | | A message for everyone on the lot; kind `"Good"`, `"Bad"` or `"Info"` |
| `ToastPlayer(player, text, kind?)` | | A message for one player |
| `Say(lot, character, text)` | | A speech bubble over a character |
| `Sound(lot, name, at?)` | | A sound for everyone on the lot ([Sound](../SOUND.md)); 3D at `at` |
| `Progress(lot, kind, amount?)` | | Quest progress ([Quests](../QUESTS.md)) |
| `Spend(lot, amount, reason)` | boolean | Takes cash; false (nothing taken) if the lot can't afford it. `reason`: `"Supplier"`, `"Land"`, `"Staff"`, `"Turkeys"`, `"Decor"`, `"Refund"` |
| `Earn(lot, amount, reason)` | | Gives cash. `"Sale"`, `"Tip"` and `"Turkey"` count as revenue |
| `Score(lot, part, value)` | | A customer's 1–5 score for `"Delivery"` or `"Checkout"` (keeps the last `REVIEW_WINDOW`); announces a new whole star or blue |
| `SetLive(lot, part, value)` | | Where `"Variety"` or `"Decor"` stands now; the shown value eases toward it |
| `RatingParts(lot)` | `{ Variety, Delivery, Checkout, Decor }` | Each part 1–5 |
| `Rating(lot)` | number | `Economy.RatingOf` of the parts: 1–5, rounded down to 0.1; 5 is blue |
| `GroundY(lot)` | number | The plot's ground height |
| `SaveSoon(lot)` | | Saves in 3 s (once, however often asked) |
| `SendToLot(player, lot)` | | Moves the player's character to the lot's gate |

### Hooks

| Hook | Called with | When |
| --- | --- | --- |
| `Load` | `lot` | A save was put on a plot (in `order`) |
| `Unload` | `lot` | Before the plot is cleared |
| `Tick` | `lot, dt` | Once a second while open |
| `Snapshot` | `lot, snapshot` | Building the state sent to clients: add fields |
| `BeforeSave` | `lot` | Write runtime state into `lot.Save` |
| `Leave` | `lot, player` | A player leaves the lot |
| `Registers` | `lot` | The checkout stations changed (HQ upgrade) |
| `NewDay` | `lot` | A new lot day began |
| `Progress` | `lot, kind, amount` | Quest progress was reported |
| `TreePickedUp` | `lot, tree` | Raised by `Display` when a tree is picked up (turkeys hop off) |

**Example:**

```lua
LotService.Hook("NewDay", function(lot)
	LotService.Toast(lot, "Good morning!", "Info")
end)
```

## SaveStore

Lot saves in DataStore `TreeLotSaves_v1`. Guide: [Lots, saves and co-op](../LOTS_AND_SAVES.md#saving).

| Function | Returns | Does |
| --- | --- | --- |
| `NewSave(name, userId, mode?)` | save | A fresh save table |
| `ListFor(userId)` | `{ { Id, Mode, Name, Day, Cash, Members, Code, Owner, Busy } }` | Summaries of the player's lots |
| `Create(userId, name, mode?)` | saveId?, error? | Makes a lot (respects `MAX_SAVES` per mode, `MAX_LOTS`); co-op modes get a code |
| `JoinCode(userId, code)` | saveId?, error? | Joins a lot by its code (`AddMember`) |
| `AddMember(userId, saveId)` | saveId?, error? | Adds a member (checks the mode's cap and `MAX_SAVES`); codes and accepted invites use it |
| `Load(saveId, userId)` | save?, error?, busyLock? | Loads and locks a lot; `busyLock` when another server has it |
| `Save(saveId, save, release?)` | members? | Writes a running lot (keeps stored `Members`, `Code`, `Owner`); `release` drops the lock |
| `Forget(userId, saveId)` | ok, error? | Leaves a lot; deletes it when nobody is left |
| `Rename(userId, saveId, name)` | ok, error? | Renames a lot that isn't running elsewhere |
| `EnsureCode(saveId)` | code? | Gives a lot a co-op code if it has none |
| `InMemory()` | boolean | True when DataStores couldn't be reached |

## Plot

Guide: [Plot and upgrades](../PLOT.md).

| Function | Returns | Does |
| --- | --- | --- |
| `OnLand(lot, point, margin?)` | boolean | The point is on owned land (and `margin` studs inside it) |
| `Blocked(lot, point)` | boolean | The point must stay clear (HQ, bays, computer, walkways) |
| `SideGateOpen(lot)` | boolean | The lot owns the parking tier that opens the side gate |
| `Storage(lot)` | number | Delivery storage for the lot's land |
| `TurkeyCap(lot)` | number | Turkeys the lot can keep |
| `Hq(lot)` | `Land.Hq` entry | The lot's HQ level info |
| `Refresh(lot)` | | Re-applies the plot (visuals, slots, spaces, prompts) |
| `SetSign(folder, text)` | | Writes text on a plot's gate signs |
| `Reset(folder)` | | Shows a plot as nobody's ("FOR SALE") |
| `ApplyFor(folder, save)` | | Shows a plot for a save's land |
| `GetWeather(lot)` | weather | Today's weather (`Name`, `Rate`, `NpcSpeed`, …) |
| `NpcSpeedMultiplier(lot)` | number | Walk speed factor for the weather |
| `SetNpcWalkSpeed(lot, humanoid, base)` | | Sets a humanoid's speed for the weather |

Actions: `BuyExpansion`, `BuyParking`, `UpgradeHq`, `BuyExtra { Id }`.

## Display

Guide: [Trees and bays](../TREES.md).

| Function | Returns | Does |
| --- | --- | --- |
| `Place(lot, species, size, point, degrees?, height?)` | tree? | Puts a tree on the lot; nil if there's no room |
| `Room(lot, point, size, ignore?)` | boolean | A tree of that size fits there (`ignore`: a tree not to count) |
| `FreeSpots(lot, size, near?)` | `{ Vector3 }` | Suggested free spots, nearest first |
| `Remove(lot, tree)` | | Takes a tree off the lot |
| `ForSale(lot)` | `{ tree }` | Trees not reserved, sold or carried |
| `Price(lot, tree)` | number | What the tree sells for now |
| `MarkReserved(lot, tree, by)` / `MarkOrder(lot, tree, orderNo)` / `ClearOrder(lot, tree)` | | Customer states of a tree |
| `Carry(lot, who, carry)` / `Carrying(lot, who)` / `DropCarry(lot, who)` / `ConsumeCarry(lot, who)` | | What a player or worker carries: Kind `"Bay"`, `"Order"` or `"Move"` |
| `PickUpOrder(lot, who, tree)` | boolean | Picks up a sold tree to take to its car |
| `PickUpTree(lot, player, tree)` | boolean | Picks up a tree for sale to move it |
| `AddToBays(lot, species, size, count)` | fit, bay? | Delivered trees into a bay |
| `AddCrate(lot, decor)` | bay? | A decor crate into a free bay |
| `BaysFor(lot, speciesList, crates?)` | fits, used | Whether the bays can take more kinds |
| `TakeFromBay(lot, index, size)` | species? | Takes one tree from a bay |
| `StoredCount(lot)` | number | Trees waiting in bays |
| `RefreshBays(lot)` | | Redraws bundles, crates and labels |
| `PlayTreeImpact(origin, delivery?)` | | The landing sound and dust |
| `Money(n)` | string | `"$1,234"` |

Actions: `Place`, `AutoFill`, `CarrySize`, `CarryDone`, `SellBack`.

## Customers

Guide: [Customers](../CUSTOMERS.md).

| Function | Returns | Does |
| --- | --- | --- |
| `Appeal(lot)` | 0..1 | Lot appeal (fullness, variety, decor and extras) |
| `IsHighDemand(lot, species, size)` | boolean | In High Demand today |
| `Ready(lot, register)` | customer? | The customer at a station, ready to pay |
| `Checkout(lot, customer, tipChance?)` | | Takes their payment, makes the order |
| `WaitingOrders(lot)` | `{ customer }` | Paid, at their car, nobody bringing their tree yet (oldest first) |
| `Deliver(lot, who, customer)` | boolean | Hands over the carried tree; true if it was theirs |

Actions: `OfferAccept { Id }`, `OfferDecline { Id }`, `SetOfferRules { Kind, Accept, Decline }` (one set of rules per kind of bird).

Also runs the people on the sidewalk and walk-ins (`lot.Sidewalks`, `lot.WalkInSpot`, `customer.OnFoot`,
`customer.CarriesOwn` for bus shoppers and walk-ins): [Marketing and foot traffic](../MARKETING.md).

## Supply, Staff, Turkeys, DecorService, Quests, Shop

| Module | Public API | Actions |
| --- | --- | --- |
| `Supply` | (hooks only) | `Order { Trees, Decor }` |
| `Staff` | (hooks only) | `Hire { Role }`, `Fire { Id }`, `Upgrade { Id, Stat }`, `Look { Id, Step }`, `RenameStaff { Id, Name }` |
| `Turkeys` | `All(lot)` → `{ [id] = turkey }`; `Get(lot, id)`; `Take(lot, id)` (removes without paying, returns it) | `BuyTurkey`, `SellTurkey { Id }` |
| `DecorService` | (hooks only) | `PlaceDecor { Id, X, Z, R }`, `PickUpDecor { Index }` |
| `Quests` | `Packets.Lot.Daily` handler | `ClaimQuest { Index }`, `ClaimBonus` |
| `Invites` | (packets `Invite`, `Answer`; `Leave` hook; MessagingService `TreeLotInvites`) | — ([Inviting friends](../LOTS_AND_SAVES.md#inviting-friends)) |
| `Shop` | (hooks only; sets `lot.IncomeMultiplier`, `lot.TruckIntervalScale`, `lot.BoostEnds`) | `Buy { Key }` ([Shop](../SHOP.md)) |
| `Marketing` | (hooks only; ad timers, `Snapshot.Marketing`) | `BuySign { Id }`, `BuyAd { Id }` ([Marketing](../MARKETING.md)) |

## Npc

Characters and vehicles. No `Init`; other systems call it. Guide: [Vehicles and traffic](../VEHICLES.md).

| Function | Returns | Does |
| --- | --- | --- |
| `Character(colors, parent, name?)` | Model | An R15 character. `colors = { Skin, Shirt, Pants, Hat?, Gold? }` |
| `Place(model, point, look?)` | | Stands a character at a ground point |
| `WalkTo(model, point, timeout?, keepGoing?)` | boolean | Pathfinding walk; `keepGoing()` asked at each waypoint can call it off |
| `WalkLine(model, points, keepGoing?)` | boolean | Straight walk through each point, no pathfinding (sidewalks, through a gate); no headway for ~1.5 s moves it onto the point |
| `Follow(model, leader, offset)` | | Keeps following another character (families) |
| `Face(model, point)` | | Turns to face a point |
| `Hold(model, prop?, upright?)` | | Holds a bundle on the shoulder, or with `upright` a whole tree standing at their side (nil drops it); nothing uses `upright` now |
| `Vehicle(kind, parent)` | Model | `"Car"` or `"Truck"`, physics-driven |
| `PlaceVehicle(model, point, facing)` | | Places it and hands it to physics |
| `Drive(model, points, speed, reverse?, facing?)` | | Drives through the points (yields); `facing` straightens up at the end |
| `RoofLoad(car, tree)` | | Lays a sold tree on a car's roof, tip forward, shrunk to fit, welded |

## Traffic

`Traffic:Start()` runs the passing cars. Tuning in `Content.TreeLot.Customers` (`TRAFFIC_*`).
