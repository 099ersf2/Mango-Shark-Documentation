# World

The road, the cities and everything beside it, made from a seed.

## At a glance

| | |
| --- | --- |
| Server | `Systems.World.WorldService` (`Planner`, `Builder`, `Landform`, `LandLoader`, `Land`, `Bridges`, `Nature`, `Caves`, `Scenery`, `Sites`, `PowerGrid`, `Plants`, `Parts`), `Trains`, `Traffic` |
| Shared | `Shared.World.RoadPath`, `Relief`, `Cities`, `Biomes`: the same answers on server and client from the same seed |
| Client | `Client.World.Environment`: air, night, cave light, far hills. `GroundCover`: grass and flowers near the player. `Falling`: snow, leaves, petals. `SceneryView`: windmills, balloons, trains. `TrafficView`, `Client.Van.CloseCalls` |
| Tuning | `Content.World`, `Content.Biomes`, `Content.Landscape`, `Content.Landforms`, `Content.Nature`, `Content.Caves`, `Content.Scenery`, `Content.PowerGrid`, `Content.Trip`, `Content.Traffic` |

## The road

The road is 115,000 studs long but folded into a wide spiral, so nothing is further than about 12,000 studs from the
middle. Physics and cameras stay steady that way. No bend is tighter than about a 460-stud radius, and two stretches of road
are never closer than about 1,700 studs, so there are no shortcuts.

**Every trip has its own road.** It changes style as it goes: Flowing, Straight, Winding or Sweeping (`PATH.STYLES` in `Content.World`),
and half of all trips turn the other way around. For the same road twice while testing, set the attribute `TripSeed` on `workspace` in Edit, and
clear it afterwards.

There are 6 towns, one every 23,000 studs, counting the first and the last, each on a dead straight stretch. **Every city has a gas station, a bulk
store and a car shop**, plus houses and shops on side streets. Houses, landmarks and props stand along the open road.

## Kinds of country

There are 15, and every trip draws its own row of them, each 11,000 to 23,000 studs long. Neighbors fit each other in warmth (`Heat`), so
snow never touches desert.

| | |
| --- | --- |
| The first five | Suburbs, Farmland, Desert, Mountains, Coast |
| Newer | Autumn, Redwoods, Canyonlands, Swamp, Savanna, SaltFlats, Volcano, Blossom, FlowerFields, Jungle |

Each has its own ground, plants, hills, air, light, town names, road surfaces and roadside places. Some have something in the air (`Falling`):
snow, leaves, petals, ash, dust, or fireflies at night. It never falls inside the van, and stops in tunnels.

**Adding one:** copy an entry in `Content.Biomes`, give it a new `Id` and change the values. Nothing else needs to know about it.

## The land

The land beside the road is Roblox Terrain, shaped from the seed: rolling hills, valleys, cliffs, dunes, mesas and shores, different in every country.
`Landform` works out the height anywhere, `LandLoader` writes it in squares around the van and the players, and removes it behind them.
The numbers per country are in `Content.Landforms`.

The road, towns and buildings stand on parts, as before. Terrain meets their edges.

- **Where is the ground?** `Land.HeightAt(plan, distance, side, x, z)`. Never assume it is as high as the road.
- **Something that needs level ground** adds an entry to `plan.Flats` while planning. The land eases into it.

### Trees, rocks and grass

`Nature` places trees and rocks in woods and clearings, `GroundCover` puts grass, ferns and flowers around each player on their own device, fewer on phones.
What grows where is in `Content.Nature`.

**Your own tree or rock:** put a model with the same name in `ReplicatedStorage.Assets.Nature`, for example `Oak`. A MeshPart named `Leaves`, `Trunk` or `Stone`
gets the country's colors.

## Underground roads

Every trip has three long ones: about 3,600, 5,400 and 7,400 studs (up to 1.3 miles). The road goes down, runs through several caves and comes up again. A sign says
how long it is.

| Cave | |
| --- | --- |
| Old Mine | Timber frames, carts, crates |
| Dripstone Cave | Stalactites and columns |
| Great Hall | Very wide and high |
| Crystal Bend | Glowing crystals |
| Salt Hall | Salt pillars and chandeliers |
| Mushroom Grotto | Glowing mushrooms, no lamps |
| Fire Cave | Lava in trenches on both sides |

Side caves lead off to [places to explore](EXPLORING.md). Which caves, how long and how wide is in `Content.Landscape`; what stands in them in `Content.Caves`.

- **Extra lanes** make the cave wider by themselves.
- **Behind the rock** stands a dark shell of parts (`CaveShell`, in `WorldService.Land`). It shows, and holds the van, where the terrain isn't loaded yet.
  Its numbers are `SHELL` in `Content.Landscape`.
- **The sky is black** more than 450 studs from either end (`CAVE` in `Content.World`, the sky is `Assets.CaveSky`), because weak devices don't draw rock
  far ahead.

### No holes, no land on the road

- **The road first:** `LandLoader` writes the land along the road ahead of the van before the land to the sides (`ROAD_AHEAD`, `ROAD_FIRST` in
  `Content.Landforms`).
- **On each device** `Client.World.LandGuard` compares the land around the player with the plan. It fills holes, also in cave walls and ceilings, and
  takes away what is left over.

## Hills, tunnels and rivers

Every drive between two towns has 6 to 9 of these, drawn by chance. What fits the country comes more often:

| Kind | |
| --- | --- |
| Climb | Up in 2 to 4 steps with a dip after each, to the top, then down. 60 studs high in Farmland, up to 320 in the Mountains. About two in three have a tunnel through the top |
| Descent | A short way up, then a long way down |
| Plateau | Up, along the top, and down |
| Terraces | Up in flat steps, and down |
| Coaster | Hump after hump |
| River | A level bridge: red arches, a covered bridge, a steel truss or old stone |
| Lake | A long bridge over wide water: suspension, cable-stayed or a low causeway |
| Tunnel | Through a ridge, 320 to 800 studs long: concrete, a cave, neon, or a gallery that is open on one side |
| TwinTunnels | Two in a row |
| Canyon | Rock walls on both sides, half of them with a natural arch over the road |
| Cliff | A rock wall on one side |
| HighBridge, Viaduct | Up, over a river or a valley on tall legs, and down |
| Hill, Rolling | One small hill, or a few in a row |

Towns, gas stations, stores, houses and selling spots always stand on level ground. Yellow signs warn of steep hills and tunnels.
High stretches have guard rails.

`Relief` decides all of it from the seed, so every server and player has the same hills. `Landform` shapes the slopes, canyons, caves and
rivers, `Land` the short tunnels, `Bridges` the bridges. How many, how high and how steep is in `Content.Landscape`.

**Putting something on the road?** Its height changes now:

- `path:GetCFrame(distance, side)` leans with the hill: for cars. `path:Upright(distance, side)` stands straight: for signs and people.
- `WorldService.IsLevel(from, to)`: no hill, tunnel or bridge there. `WorldService.IsClear(from, to)`: a hill is fine, a tunnel or bridge is not.

A van that lands in a river is put back on the road. Players can swim and climb out.

## Road surfaces

Stretches of the open road are dirt with ruts, old cracked asphalt, concrete slabs, planks, brick, red rock, cobbles, gravel, sand, snow, yellow brick, red carpet,
steel, bubblegum, grass or marble. A sign warns where one begins.
They only look different: the van drives the same on all of them. Which country has which is `Surfaces` in `Content.Biomes`; the looks are
`SURFACES` in `Content.Scenery`.

## Roadside places

`Scenes` in `Content.Biomes` says which country has which. **Big sights come once in a trip**, about nine of them, and no other kind repeats within 11,000 studs.

| | |
| --- | --- |
| Over the road | Tree tunnels, overpasses, cable cars, rock arches, red gates, party lights |
| Across the road | [Crossroads](#the-crossroads), [railroads](#the-train) |
| Beside it | Billboards, orchards, flower fields, solar farms, wind farms, radio towers, picnic stops, rock buttes, ice with snowmen, lava, geysers, scarecrows, giant mushrooms, crystals, ruins, pinwheels, garden gnomes, pumpkins |
| Sights | A giant cow, a giant donut, a dinosaur, a lighthouse, an old mill, a Ferris wheel, a drive-in, a campsite, Car Henge, a water tower with the next town's name, a shipwreck, pyramids, telescopes, igloos |
| In the sky | Hot-air balloons |

**Power lines** (`PowerGrid`): rows of steel pylons cross the land for thousands of studs, wooden poles follow the road, and both meet at a fenced substation
with transformers. Models: `Tower` and `Substation` in `ReplicatedStorage.Assets.PowerGrid`.

### The train

Twice a trip a railroad crosses the road at a slant, between two tunnels. When the van comes near, the horn sounds, the lamps flash, the gates come
down, and a long freight train comes out of the hill ahead. It is timed to reach the crossing just after a van that keeps its speed.

| You | What happens |
| --- | --- |
| Cross just before it | $25 to $90, more for a closer call |
| Wait at the gates | Two or three things fall off the train for you |
| Lose the race | The van is thrown back and loses 14% health. It never ends the trip |
| Stand on the rails | You tumble away |
| Honk | It toots back |

Gates break when something drives through them, and other cars wait. Numbers: `TRAIN` and `RAILS` in `Content.Scenery`. Models:
`ReplicatedStorage.Assets.Train`; each needs the attribute `Length`. Code: `Systems.World.Trains`, `Shared.World.TrainLine`, `Client.World.TrainView`.
To see it: `goto train` ([Admin commands](ADMIN.md)).

### The crossroads

Two roads meet, with curbs, crosswalks, signs, a bus stop, a dumpster and a phone booth. The traffic lights work and other cars stop at red; the times are
`LIGHTS` in `Content.Scenery`.

**Adding a kind:** an entry in `KINDS` of `Content.Scenery` (how long, how far from the road, how far apart), a function with the same name in `DRAW` of
`WorldService.Scenery`, and the name in the `Scenes` of a country. For things that move, use the tags `WorldSpin`, `WorldFloat`, `WorldBlink` and `WorldGeyser`.

## Beside the open road

| What | How often | |
| --- | --- | --- |
| Gas station | 1 near the middle of every leg, sometimes more | The same building and pumps as in town |
| **Trading post** | About 1 leg in 4, at least one on every trip | Its own kind, `RoadStore`: four pallets of the rarest goods, from up to two towns ahead, 20% cheaper |
| Selling spots | 3 on a leg | Green, like in town |

All of them are at least 2,500 studs from a town. A sign beside the trip strip says "Gas 0.4 mi" when one is close, and a road sign stands
2,300 studs before it. How many and how far apart is in `Content.World`.

## Two lanes each way

One or two times on a leg the road gets a second lane on both sides for 2,200 to 5,748 studs (a mile). It stays away from towns, stations,
stores and selling spots, and runs over hills and bridges and through tunnels, which are wider there. Houses beside it stand further back. Each lane starts and ends like a real one:

1. "KEEP RIGHT EXCEPT TO PASS" where it opens. Two yellow lines in the middle, white dashes between the lanes.
2. Yellow signs before it ends: "RIGHT LANE ENDS" 900 studs before, the picture of it 430 studs before.
3. White arrows on the asphalt point to the left lane, and the dashes stop.
4. The outer edge comes in over 520 studs.

Most cars keep right. Before the end they look for a gap and merge one by one, and slow down while there is none. The numbers are `WIDE`
in `Content.World`. `WorldService.GetExtraWidth(distance, side)` says how much wider the road is there: use it for anything you put
beside the road.

## Hitting things

| | Breaks from | What it costs the van |
| --- | --- | --- |
| Road markers, cones | 1 to 2 mph | Next to nothing |
| Bushes, barriers, bales | 4 to 16 mph | Some speed, up to 3 health |
| Road signs | 19 mph | Some speed, 4 health |
| Street lamps | 28 mph | More speed, 7 health |
| Trees | From 30 mph, more for wide ones | Most of the speed, 6 health |
| Rocks | From 39 mph, big ones never | Nearly all the speed, 9 health |

Slower than that and the van stops against it. Losing a lot of speed at once is a crash and costs health on top. What broke stays
broken for the trip. All numbers are in `Content.RoadProps`.

### Gas pumps

A pump that is hit at more than 10 mph blows up. That costs the van a quarter of its health and throws it back. The pump back to
back with it goes too. People on foot nearby are hurt and thrown over, and passers-by run. The pump is back after a minute, once
the van is out of the way. Slower than that, the van just stops against it. Numbers: `PumpBlast` in `Content.Vans`.

The driver's device decides (`Client.Van.PropHits`), the server checks and takes the health (`Systems.World.RoadProps`).

**Your own props** in `ServerStorage.Structures.Prop` count as a tree. Give the model the attribute `RoadProp` with another name from
`Content.RoadProps`, and `Toughness` (studs a second) to choose yourself what breaks it.

## Sidewalks

In a city the sidewalk is a solid curb, 0.75 studs high. It ramps down to the road at side streets, garage doors, gas station
openings and selling spots. Vans can drive over it. The numbers are `ROAD.SIDEWALK_HEIGHT` and `SIDEWALK_RAMP` in `Content.World`.

## Light and air

`Client.World.Environment` blends three looks by the hour: `DAY`, `GOLDEN_LOOK` (low sun) and `NIGHT_LOOK`. All of it is in
`CINEMA` in `Content.World`.

| To change | Edit |
| --- | --- |
| How bright it is | `Exposure` of each look, and `SHADE` for the shadows |
| How strong colors are | `Saturation` |
| Sun rays | `Rays` |
| Haze far away | `Air` and `Haze` |
| Blur far away | `FOCUS`: `Far` is how strong, `Distance` + `Radius` where it starts |
| How dark nights are | `NIGHT.AMBIENT` and `NIGHT.BRIGHTNESS` |

Roblox may leave out rays and blur on low graphics settings.

## Loading

The whole trip is planned at once as plain data. The road is built in chunks ahead of the van and removed behind it, in
small jobs inside a time budget. What must not be forgotten (sold out, already served) goes in `structure.State`, which
lasts the whole trip even when the building unloads.

```lua
-- Runs on: server
Extensions.Add("World.StructureSpawned", function(structure)
	for _, marker in structure.Markers.Door or {} do
		-- structure.Category, structure.CityIndex, structure.State
	end
end)

WorldService.EnsureLoaded(distance)                 -- yields; do this before you move the van far
local cframe = WorldService.GetRoadCFrame(distance)
```

## Traffic

Up to 14 cars drive on the main road around the van, 6 at night with their headlights on. They come and go out of sight.

- They keep their distance and **brake for the van, players and people** on the road. Behind something that stands still they
  wait in their lane and honk.
- **They never dodge.** A car stays in its lane and brakes when the van comes at it. Getting out of the way is up to you.
- **A gentle touch** (under 14 studs a second, `TOUCH_SPEED`) stops the van against the car, and the car stays where it is.
- **On the wrong side of the road** oncoming cars honk at you.
- **Crash into one** and the van loses about half its speed, with the usual crash damage. The car rolls to the side of the
  road with its lights blinking, waits 3 seconds and drives back into its lane. After three bumps it stays where it is.
- **Damage shows**: crumpled metal and a hanging bumper where you hit it, broken lamps, then cracked windows, wobbling
  wheels and smoke (`Client.World.CarDamage`).
- **A near miss** is passing a car with less than 4.5 studs of air, at 38 studs a second or more. Everybody in the van sees
  "NEAR MISS!", and "INSANE MISS!" under 1.6 studs. Another one within 9 seconds counts up. The driver gets a little
  Driver XP.

Cars are solid for players on foot: they bump into them, can stand on them and get pushed. The van
has its own rules, above.

Cars are not moved by physics. The server moves them as numbers along the road (`Traffic`), clients draw them
(`TrafficView`), and the driver's device works out bumps and misses (`CloseCalls`), which the server checks.

**Your own cars**: `ReplicatedStorage.Assets.Traffic` has `Sedan`, `Hatchback`, `Pickup`, `BoxTruck`,
`LuxeryCar` and `Police`. How often each one comes is `KINDS` in `Content.Traffic`. Replace one with a Model of the same name:

- Its `PrimaryPart` is an invisible box around the whole car, front along -Z, bottom at the bottom of the wheels. All other
  parts are welded to it.
- Parts with the attribute `Paint` = true get a random color.
- Damage works by name too: `Bumper`, `Headlight`, `Taillight`, `Cabin`, `Windshield`, `RearWindow`. The crumpled pieces are
  added by the game.
- Parts named `Wheel`, `Rim`, `Headlight`, `Taillight`, `SirenRed` and `SirenBlue` roll and light up.
- A looped Sound in `Assets.Sounds` named after the car plus `Drive` is its own engine sound.
- `SOUNDS` in `Content.Traffic` gives a car a full set, as the `LuxeryCar` has: idle, driving and top speed loops that fade
  into each other, and start sounds for pulling away.

## What must stay in the Workspace

`LooseParts` moves everything lying loose in the Workspace to `ServerStorage.NotInGame` when a server starts. A module that
puts something there while it loads must give it the attribute `KeepInGame`.

## Limits

- `TripState.NextCityDistance` is the distance to the next city's **limits**, not its center.
- Cutting across country to another part of the spiral finds no road there.

## Blowing things up

`Systems.World.Breakables` runs every explosion; the numbers are in `Content.Blasts`.

| Thing | How |
| --- | --- |
| Gas pump | Three punches, two hits with a bat, one shot, or the van at more than 10 mph. The police are called. A new pump comes after a minute |
| Gas can | One shot. A bat has a 30% chance for each hit, a punch 7% |
| Transformer at a substation | Hit it, shoot it twice or ram it. The other one follows, then the breakers, and the lights go out along the lines. Loot flies out |
| Power line | A shot sets the wire, or the top of its pole, on fire. The wire snaps and falls. Standing under it hurts |

An explosion sets off other pumps, cans and transformers near it.

### Blackout

A substation that blows up leaves **the next town without power** for the rest of the trip:

- Street lamps, signs and houses are dark. Only candles stay lit. A town with power glows at night, so the difference shows from far away.
- Gas is pumped by hand, at half the speed.
- People talk about it, and at night they walk around with flashlights.
- Customers wait 15% less long and pay 15% more. Nothing is closed.

Numbers and lines: `Content.Blackout`. Code: `Shared.World.Blackout` (which towns), `Client.World.BlackoutView`, `Client.World.TownLights`.

## The Ferris wheel

The Ferris wheel beside the road can be ridden: `E` on the platform puts you into the next gondola at the bottom, once around takes 48 seconds,
and you get out at the bottom. Two people fit in each. Items can't be used on the ride: its seats have the attribute `NoItems`
(`Shared.Items.BusySeat`), which works on any seat. The model is `ReplicatedStorage.Assets.Landmarks.FerrisWheel`, the numbers are in
`Content.Ferris`.

## The dev stream

A streaming studio on the right side of the main road, just inside the first town after the start, on every trip. The developers' own avatars sit at the desks.

- **Rate that van**: stop on the pad. Each developer gives 1 to 10 points: **looks** (paint, wheels, upgrades, size), **shape** (health) and
  **business** (reputation, goods on the shelves). Chat sends $2 a point, $60 at most.
- **Come back with a better van** and chat pays the difference. The same score pays nothing.
- **Drive off early** and there is no money, but you can try again.
- **They notice things**: horns, near misses, crashes, and whoever walks onto the stage. Chat goes wild and more people watch.

| To change | Where |
| --- | --- |
| Lines, points in dollars, who sits where, which town | `Content.DevStream` |
| How it looks | The model `ServerStorage.Structures.DevStream.DevStudio`. Keep the names of its parts and the `Footprint` |
| What gives points | `points` in `Systems.World.DevStream` |
| Screens, lights, cards | `Client.World.DevStreamView` |

`Planner` gives it a lot before it places the shops, so it never stands on a street.

### Behind the stage

Whoever walks behind the screens is caught by the **Dev Enforcement Agency**. An orange door opens, a chief and two agents step out, and the chief
prunes them: they glow, break up into blocks, and drop out of a second door in front of the stage. Nothing is lost.

- It is a cutscene for those behind the stage only. The rest of the party plays on, and sees it happen.
- Friends who go together are caught together. Whoever was pruned before gets a shorter one.
- It counts as one D.E.A. case. Five on one trip change [the ending](TRIP.md#three-endings).
- With the van parked before the step, the second door opens further along.

| To change | Where |
| --- | --- |
| Lines, shots, names, clothes, how long | `Content.DevAgency` |
| The door | The model `ReplicatedStorage.Assets.DevAgency.TimeDoor` |
| Helmet, vest and stick | `AgencyHelmet`, `AgencyVest`, `PruneStick` in `Assets.Clothes` |
| Who gets caught, and where they come out | `Systems.World.DevAgency` |
| Camera, doors opening, breaking up | `Client.Npc.DevAgencyScene` |
