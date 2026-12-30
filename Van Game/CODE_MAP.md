# Code map

Every module has a header that explains it. This page says where to look.

## Server: `ServerScriptService.Modules.Systems`

| Folder | Modules |
| --- | --- |
| `Trip` | `TripService` (the trip from start to end), `Wallet`, `Skills`, `Reputation`, `TripStats`, `Ending`, `Paint`, `Store`, `Notify`, `PlayerData`, `SettingsSave`, `Classes`, `ClassEffects`, `Recycling`, `Fines`, `AgencyCases` (visits of the Dev Enforcement Agency), `Challenges`, `Collection`, `HardMode` |
| `Party` | `PartyService`, `Travel` (every teleport), `ServerRole`, `Lobby` |
| `World` | `DevStream` (the developers' live stream), `DevAgency` (who goes behind its stage gets pruned), `DevAgencyVan` (the same for a van far off the road), `Encounters` (what happens where on the road), `RoadEvents`, `WorldService` with `Planner` (decides where everything goes), `Builder` (makes it), `Landform` (the shape of the land), `LandLoader` (writes it as Terrain), `Land` (the strip under the road, tunnels), `Nature` (trees and rocks), `Caves` (what stands underground), `Sites` (places to explore), `PowerGrid` (pylons, poles, substations), `Bridges`, `Scenery` (roadside places), `Plants` and `Parts`, `Trains` (railroad crossings), `RoadLoot` (small things to search), `Places` (where the store, pumps and selling spots are), `SellingSpots`, `WrongWay`, `Explore` (treasure), `Traffic`, `LooseParts`, `EmptyMarker` (the game's own pump, counter or upgrade desk at an empty marker), `ShopDoors` (garage and shop doors) |
| `Van` | `VanService` (use this one), `VanCore`, `VanDrive`, `VanBuilder`, `VanMove`, `Riders`, `VanFuel`, `Pumps`, `VanShop`, `VanSwitches`, `MarkerPrompts`, `Cars` (admin cars) |
| `Items` | `ItemService`, `Inventory`, `ShelfService`, `StoreService`, `CheckoutService` (the counter), `CargoService`, `PalletService`, `ItemRequests`, `VanLink`, `Looks` (where players look) |
| `Npc` | `SharkSuit` (the admins' suit of armour), `FbiScene`, `AgencyEnding`, `SceneCast` (who is in a cutscene), `Hitchhikers` with `Aliens`, `CustomerService`, `RoadVisitors` (customers who come by car), `Pedestrians`, `Exits`, `Police`, `PoliceGuns`, `ShopService`, `Homes`, `AngryCustomers`, `RobberService`, `Loot`, `Brawl`, `NpcService`, `VanAround` (the way around the van), `WeaponService`, `HealthService`, `Goods`, `Targets`, `VanInfo`, `Streamer` (the $25 cutscene) |
| `Effects` | `EffectService` |
| `Fun` | Mystery boxes, throwing, fireworks, the radio ([Toys](TOYS.md)) |

## Client: `ReplicatedStorage.Modules.Client`

| Folder | Modules |
| --- | --- |
| `Core` | `ClientSignals`, `Input`, `DayNight`, `SavedSettings`, `Pointer` (the mouse cursor), `StudioKeys` (F in Studio), `AdminConsole` |
| `Audio` | `SoundGroups`, `Ambience`, `Landings`, `Cues` |
| `Van` | `VanDriver` (driving), `View` (the camera), `VanClient`, `VanVisuals`, `VanAudio`, `FuelCap`, `Riding`, `VanSwitches`, `TurboView`, `Trailers`, `Movement`, `PropHits` (what stands beside the road), `PumpBlast` (gas pumps), `CabDoors` (opens the door you look at), `CarClient` and `CarDriver` (admin cars) |
| `Items` | `Holding` (the floating item), `Interact`, `Mounting` (welding to the van, stacking on pallets), `Targeting`, `Aim`, `ItemViews`, `ShelfViews`, `HandView`, `ViewArms` (first-person arms), `HandPlaces` (where hands go), `BodyAim` (the real body follows the view), `Arms` (hands on the wheel), `ShelfHints`, `Pockets` |
| `Npc` | `NpcRig`, `NpcView`, `Faces`, `OrderBoard`, `Speech`, `Babble` (voices), `WeaponController`, `WeaponView`, `CombatFeedback`, `TaserView`, `PoliceGunView`, `FbiEndingScene`, `AgencyEndingScene`, `DevAgencyScene`, `DevAgencyVanScene`, `SceneStage` (what every cutscene shares), `StreamerScene` (films the cutscene) |
| `Suit` | `SuitView` (draws the Mango Shark suit on everybody), `SuitControl` (flying and attacks), `SuitHud` (inside the helmet, and the voice) |
| `Fun` | What everybody sees of the toys and surprises |
| `World` | `RoadEvents`, `Environment`, `Falling` (snow, leaves, petals), `SceneryView` (windmills, balloons), `TrainView` (trains, gates, traffic lights), `PlaceMarks` (the pins over loot), `BlackoutView` and `TownLights` (a town without and with power), `TrafficView`, `CarEngine` (what cars sound like), `CarDamage`, `SpotView` (the words, sign and party of selling spots), `ShopDoorView` (garage and shop doors) |
| `UI` | `Kit` (parts every screen uses), `Hud`, `Menus` |

## Shared: `ReplicatedStorage.Modules.Shared`

`TripState`, `Packets` (`Trip`, `Party`, `Van`, `Items`, `Npc`), `UnreliablePackets`, `Extensions`, `Data`, `World`
(`RoadPath`, `Relief`: the hills, `Cities`, `Biomes`, `PropTag`), `Van` (`VanModel`, `VanPhysics`, `VanTrailers`, `PalletStack`), `Items` (`ItemLooks`, `ShelfLayout`, `ShelfPlaces`: which places on a shelf are taken), `Npc.Motion`.

## Content: `ReplicatedStorage.Content`

`Trip`, `Items`, `Store`, `Carry`, `Vans`, `World`, `Biomes` (kinds of country), `Landscape` (hills, tunnels, bridges), `Scenery` (surfaces and roadside places), `Shop`, `Reputation`, `Customers`, `Pedestrians`, `Police`, `Traffic`, `RoadProps`, `Voices`, `Streamer`, `Robbers`, `Faces`, `Weapons`, `Skills`, `Gifts`,
`Paints`, `Blasts` (explosions), `Blackout`, `RoadLoot`, `Reading` (how long words stay), `Ferris`, `Products`, `Progress` (saved fields), `Style`, `Icons`, `Effects.Registry`.

## In the place

| Where | What |
| --- | --- |
| `ServerStorage.Structures.<Kind>` | The owner's buildings. Empty folders use flat pads |
| `ServerStorage.VanModels` | `StarterVan`, `BigVan` and `LongVan` (in the game), `TestVan`, `TestVanMedium`, `TestVanLarge` |
| `ServerStorage.StructureTools` | `NewMarkers`, `Check`, `CheckVan`, `OrganizeVan` |
| `ReplicatedStorage.Assets.Items` | Item models, named after the item id |
| `ReplicatedStorage.Assets.Boxes`, `OpenBoxes` | The three plain closed boxes, and the open ones the team makes |
| `ServerStorage.Cars` | Admin cars. Their numbers are in `Content.Cars` |
| `ServerStorage.AdminButton` | The button that opens the command bar on a phone |
| `ReplicatedStorage.Assets.Wheels`, `Tools`, `Landmarks` | Wheel sets, exploring tools, the Ferris wheel |
| `ReplicatedStorage.Assets.Traffic` | The cars |
| `ReplicatedStorage.Assets.Heads` | Dynamic heads for customers and robbers |
| `ReplicatedStorage.Assets.Shop` | The placeholder counter, the register and the upgrade desk |
| `ReplicatedStorage.Assets.Clothes` | What people wear |
| `ReplicatedStorage.Input` | Input actions and their keys |
| `ReplicatedStorage.TripState` | The trip's shared attributes |
