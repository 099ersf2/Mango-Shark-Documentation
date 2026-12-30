# API

The functions and events other systems use. Each module's header has the details.

## Services (server)

| Module | Functions |
| --- | --- |
| `@Systems/Trip/Wallet` | `Get`, `CanAfford`, `Spend(amount, reason, player?)`, `Earn(amount, reason, player?, position?)` |
| `@Systems/Trip/Notify` | `Toast(player or nil for everyone, text, "Info" / "Good" / "Bad")` |
| `@Systems/Trip/Skills` | `GetPerk(player, perk)` |
| `@Systems/Trip/PlayerData` | `Get(player)`: the saved data, or nil while it loads |
| `@Systems/Trip/Store` | `Owns(player, key)`, `UseCredit(player, key)`, `Prompt(player, key)` |
| `@Systems/World/WorldService` | `GetRoadCFrame`, `GetRoadPosition`, `GetCities`, `GetCityAt`, `GetStructures(kind?)`, `EnsureLoaded`, `GetState(id)` |
| `@Systems/Van/VanService` | `Get`, `GetFuel`, `AddFuel`, `Repair`, `Damage`, `SetTier`, `SetPart`, `MoveTo`, `SetDoors`, `GetDriver`, `IsAboard`, `IsParked`, `GetSlots`, `GetCargoZone`, `GetRespawnCFrame` |
| `@Systems/Van/MarkerPrompts` | `Add(markerName, look, handler)`: a prompt on every marker of a kind |
| `@Systems/Items/ItemService` | `Spawn(itemId, cframe)`, `Destroy`, `GetHeld(player)`, `Hold`, `Release`, `TakeUnits`, `CanReach`, `IsMelted` |
| `@Systems/Items/Inventory` | `Add`, `Remove`, `Count`, `GetEquipped`, `Clear` |
| `@Systems/Items/ShelfService` | `Counts()`, `Take(itemId?)`, `Put(itemId)`, `Clear` |
| `@Systems/Trip/Reputation` | `Get`, `Add(amount)`, `ArrivalFactor`, `TipFactor` |
| `@Systems/Npc/CustomerService` | `Serve`, `GetCustomers`, `GetStreak` |
| `@Systems/Npc/ShopService` | `IsOpen`, `SetOpen(open)`, `GetSpot`, `Score(position)`, `NextWait` |
| `@Systems/Npc/AngryCustomers` | `Provoke(npc, name, timid, player, direction, knockback)`, `Count` |
| `@Systems/Npc/Homes` | `IsFresh(id)`, `TakeOne(id)`, `Close(id)` |
| `@Systems/Npc/Loot` | `New`, `TakeGoods`, `TakeCash`, `Drop`, `Has`, `Value`, `StockValue` |
| `@Systems/Npc/RobberService` | `StartRaid(size?)`, `IsActive` |
| `@Systems/World/Encounters` | `Register(kind, start)`, `Take(name)`, `Release(name)`, `IsBusy()` |
| `@Systems/Npc/NpcService` | `Board(npc, offset, pose?)`, `Unboard(npc, position?)`: a person fixed to the van |
| `@Systems/Van/VanCore` | `SetDrag(name, { MaxSpeed, Pull, Grip } or nil)`, `SetFrozen(on)` |
| `@Systems/Trip/Classes` | `Get(player)`, `GetPerk(player, perk)` |
| `@Systems/World/WorldService` | `GetExtraWidth(distance, side)`, `GetOuterLane(distance, dir)`, `IsWide(from, to)`, `GetWide()` |
| `@Shared/World/PropTag` | `Set(model, kind, id, radius?)`, `Hit(part, radius)`: something the van can knock over |
| `@Systems/Npc/HealthService` | `Damage`, `Heal`, `Revive`, `IsDown` |

## Events

Server events, through `Shared.Extensions`: `Extensions.Add("Sales.Sold", function(player, itemId, price, tip) end)`.

| Group | Events |
| --- | --- |
| Trip | `Trip.PhaseChanged(phase)`, `Trip.Driven`, `Trip.Finished(summary)` |
| World | `World.StructureSpawned(structure)`, `World.StructureRemoving(structure)`, `World.CityEntered(city)`, `Road.PropBroken(player, kind)`, `World.CityLeft(city)` |
| Van | `Van.Spawned(model)`, `Van.Rebuilt(model)`, `Van.Moved`, `Van.DriveStarted`, `Van.Parked`, `Van.Driven(studs, driver)`, `Van.Seated(player, seat)`, `Van.Left`, `Van.Crashed(lost, driver)`, `Van.Repaired(fraction)`, `Van.OutOfFuel(model)`, `Van.Horn` |
| Items | `Items.Bought(player, itemId, units, price)`, `Items.Stocked`, `Items.Held`, `Items.Released`, `Items.Equipped`, `Items.Use` (a question: answer it to handle using an item) |
| Sales | `Sales.Sold(player, itemId, price, tip)`, `Sales.OrderFinished(player, tips)`, `Shop.Changed(open)`, `Customers.Punched(player)`, `Customers.Beaten(player)`, `Reputation.Changed(now, change)` |
| Robbers | `Robbers.RaidStarted`, `Robbers.RaidEnded`, `Robbers.Defeated` |
| Players | `Player.KnockedOut`, `Player.Recovered`, `Skills.LevelledUp` |
| Open road | `Encounter.Started(kind)`, `Encounter.Finished(kind)` |
| Counting | `Stats.Add(player, name, amount)`: for awards and daily challenges. `Collection.Found(player or nil, category, id)`: for the collection book |
| Money | `Wallet.Earned(amount, reason, player)`, `Wallet.Spent(amount, reason, player)`, `Store.CreditAdded(player, credit)` |

## Attributes

| Where | Attributes |
| --- | --- |
| `Shared.TripState` | `Phase`, `Cash`, `Seed`, `CityIndex`, `CityName`, `NextCityName`, `NextCityDistance`, `RoadPosition`, `Distance`, `DestinationName`, `TimeOfDay`, `WantedItem`, `NextWantedItem`, `StoreAt`, `GasAt`, `ShopOpen`, `Spot`, `Reputation`, `RaidActive`, `Stranded`, `TowPrice` |
| The van (tag `Van`) | `Fuel`, `MaxFuel`, `Speed`, `MaxSpeed`, `Health`, `MaxHealth`, `Tier`, `Driver`, `DoorsOpen`, `EngineOn`, `LightsOn`, `UpEngine` and the other `Up…` levels |
| Players | `Weapon`, `KnockedOut`, `SkillDriver` / `Seller` / `Packer` / `Guard`, `Setting…` (own client only) |

## Client

| Module | Use |
| --- | --- |
| `@Client/Core/ClientSignals` | Tell the UI something |
| `@Client/Core/Input` | `Input.Action("Hands", "Grab").Pressed:Connect(…)` |
| `@Client/Van/View` | `SetMode("Third")`, `SetFov(name, amount)`, `FaceVan()`. Code that needs the final camera runs after `Camera + 1` |
| `@Client/Effects` | `Effects.Play(name, options)` |
