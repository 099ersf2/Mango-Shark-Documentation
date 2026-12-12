# Packets and actions

The lot's network messages are the `Lot` group, defined in `ReplicatedStorage.Modules.Shared.Packets.TreeLot` and
merged into `Shared.Packets`.

```lua
local Packets = require(game.ReplicatedStorage.Modules.Shared.Packets)
```

## Packets

| Packet | Direction | Arguments → answer |
| --- | --- | --- |
| `Saves` | client asks | → `{ Saves = { summary }, Max, Playing }` |
| `Create` | client asks | `name, mode` → `{ Ok, Error, SaveId }` |
| `Rename` | client asks | `saveId, name` → `{ Ok, Error, Name }` |
| `JoinCode` | client asks | `code` → `{ Ok, Error, SaveId }` |
| `Start` | client asks | `saveId, plot` (`""` for any) → `{ Ok, Error, Busy }` |
| `Forget` | client asks | `saveId` → `{ Ok, Error }` |
| `Follow` | client → server | `saveId`: go to the server running it |
| `Daily` | client asks | `"Get"` or `"Claim"` → `{ Streak, Next, CanClaim, Rewards, ResetsAt, Ok?, Claimed?, Error? }` |
| `Invite` | client asks | `userId` (0 = any friend; a member who isn't on the lot = invite back) → `{ Ok, Error, Id, LaunchData }` |
| `Invited` | server → client | `{ Id, FromId, FromName, LotName, Players, Job, Member }`, `{ Cancel = id, FromName }`, or `{ Undelivered = id, ToId }` (no server had that player) |
| `Answer` | client asks | `id, accept` → `{ Ok, Error, Teleporting? }` |
| `Action` | client → server | `name, args`: one lot action (below) |
| `State` | server → client | `snapshot`: the whole lot (below) |
| `Toast` | server → client | `text, kind` |
| `Say` | server → client | `character, text` |
| `Sound` | server → client | `name, at, placed` |
| `TreesmasOpen` | client → server | `view`: `"Ornaments"`, `"Buffs"` or `"Mission"` ([Treesmas](../TREESMAS.md)) |
| `Treesmas` | server → client | `{ View, Ornament, Star, Complete, Progress, Mission }`, or `{ Celebrate = true }` |
| `Advent` | server → client | `{ Open, Close, Today, Claimed = { ["day"] = true }, HasPlot }`: show, update or close the Advent calendar |
| `AdventClaim` | client → server | `day`: open that day's gift (only while standing at the calendar) |
| `CafeOpen` | server → client | `anchor`: open DRINK SUPPLIER; the anchor's attributes hold the stock |
| `CafeOrder` | client asks | `{ [drink id] = count }` → `{ Ok, Message }` |
| `Raccoon` | server → client | `"Start"`, `"Move"` or `"Stop"`, `frame`: your maze raccoon |

The packets that touch saves and lots (`Saves`, `Create`, `Rename`, `JoinCode`, `Start`, `Forget`, `Daily`, `Invite`, `Answer`) wait up
to 60 s for an answer; the Packet library's default is 10 s.

## Actions

Send with `State.Action(name, args)` (client); handle with `LotService.Action(name, fn)` (server).

| Action | Args | System |
| --- | --- | --- |
| `ToggleOpen` | | LotService |
| `RenameLot` | `name` | LotService (same as `Rename` for the lot you're on; the LOT NAME window uses `Rename` for its answer) |
| `MakeCoop` | | LotService (a solo lot becomes co-op) |
| `Snapshot` | | LotService (send me a snapshot now) |
| `Order` | `{ Trees = { { Species, Size, Count } }, Decor = { [id] = count } }` | Supply |
| `Place` | `{ Size, X, Z, R }` | Display (plant from a bay, or put down a moved tree) |
| `AutoFill` | `{ Size }` | Display |
| `CarrySize` | `{ Size }` | Display |
| `CarryDone` | | Display |
| `SellBack` | `{ Bay }` | Display |
| `BuyExpansion` / `BuyParking` / `UpgradeHq` | | Plot |
| `BuyExtra` | `{ Id, Area? }` (no Area = Tree Lot) | Plot |
| `UnlockArea` | `{ Area }` | Plot |
| `BuyAreaLevel` | `{ Area, Track }` | Plot |
| `BuySign` | `{ Id }` | Marketing (a sign from `Content.TreeLot.Marketing.Signs`) |
| `BuyAd` | `{ Id }` | Marketing (runs or adds time to an ad) |
| `Hire` | `{ Role }` | Staff |
| `Fire` | `{ Id }` | Staff |
| `Upgrade` | `{ Id, Stat }` | Staff |
| `Look` | `{ Id, Step }` | Staff |
| `RenameStaff` | `{ Id, Name }` | Staff |
| `Break` | `{ Id, On }` | Staff (`On` true: break after this job, until taken off; false: back to work now) |
| `BuyTurkey` | | Turkeys |
| `SellTurkey` | `{ Id }` | Turkeys |
| `OfferAccept` / `OfferDecline` | `{ Id }` | Customers |
| `SetOfferRules` | `{ Kind, Accept, Decline }` (Kind `"Turkey"` or `"Goose"`; fractions of value, `false` = off) | Customers |
| `PlaceDecor` | `{ Id, X, Z, R }` | DecorService |
| `PickUpDecor` | `{ Index }` | DecorService |
| `ClaimQuest` | `{ Index }` | Quests |
| `ClaimBonus` | | Quests |
| `Buy` | `{ Key }` | Shop (opens Roblox's purchase prompt) |

Prompts in the world (bays, trees, cars, registers, turkeys, the computer) are `ProximityPrompt`s the server handles
directly.

## The snapshot

`Packets.Lot.State` carries one table. `State.Get()` returns it.

| From | Fields |
| --- | --- |
| LotService | `LotId`, `SaveId`, `Name`, `Code`, `Cash`, `Rating`, `RatingParts` (`{ Variety, Delivery, Checkout, Decor }`), `Open`, `Day`, `DayProgress`, `Members`, `MemberIds`, `Owner`, `Mode`, `Online`, `OnlineIds`, `Land`, `Stats`, `RecentOrders`, `InMemory` |
| Plot | `Plot` (storage, spaces, registers, slots, `Blocked` for the placement ghost, …), `Weather`, `WeatherNpcSpeed`, `WeatherSpawnMin`, `WeatherSpawnMax` |
| Display | `Bays`, `Stored`, `OnLot`, `Kinds`, `Counts`, `Carry` (by user id) |
| Supply | `Stock`, `RestockAt`, `Incoming`, `Deliveries`, `NextTruckAt`, `DeliveryAt`, `TruckHere`, `DecorStored` |
| Customers | `Orders`, `Offers`, `HighDemand`, `QueueLength`, `CustomersHere`, `Appeal`, `AppealBonus`, `RatingEffect`, `OfferRules` |
| Staff | `Staff` (each with `Stamina`, `Cold`, `OnBreak`, `Held`) |
| Turkeys | `Turkeys`, `TurkeyBuyPrice` |
| DecorService | `DecorPlaced`, `DecorAppeal` |
| Customers (patience) | `DecorAbilities` (`{ Tips, Line, Car }`), `LineBonus` (Patient Lines plus decor) |
| Quests | `Quests = { List, Bonus, AllDone, EndsAt }` |
| Shop | `Shop = { BoostEnds, BoostBy, Multiplier, Express }` |
