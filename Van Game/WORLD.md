# World

The road, the cities and everything beside it, made from a seed.

## At a glance

| | |
| --- | --- |
| Server | `Systems.World.WorldService` (`Planner`, `Builder`), `Traffic` |
| Shared | `Shared.World.RoadPath`, `Cities`, `Biomes`: the same answers on server and client from the same seed |
| Client | `Client.World.Environment`: ground color, air, night, hills. `TrafficView`, `Client.Van.CloseCalls` |
| Tuning | `Content.World`, `Content.Trip`, `Content.Traffic` |

## The road

The road is 150,000 studs long but folded into a wide spiral, so nothing is further than about 12,000 studs from the
middle. Physics and cameras stay steady that way. No bend is tighter than a 1,000-stud radius, and two stretches of road
are never closer than about 1,800 studs, so there are no shortcuts.

There are 13 cities, one every 12,500 studs, each on a dead straight stretch. **Every city has a gas station, a bulk
store and a car shop**, plus houses and shops on side streets. Houses, landmarks and props stand along the open road.

Five kinds of country follow each other: Suburbs, Farmland, Desert, Mountains, Coast.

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

Cars are not physical things. The server moves them as numbers along the road (`Traffic`), clients draw them
(`TrafficView`), and the driver's device works out bumps and misses (`CloseCalls`), which the server checks.

**Your own cars**: `ReplicatedStorage.Assets.Traffic` has `Sedan`, `Hatchback`, `Pickup`, `BoxTruck`,
`LuxeryCar` and `Police`. How often each one comes is `KINDS` in `Content.Traffic`. Replace one with a Model of the same name:

- Its `PrimaryPart` is an invisible box around the whole car, front along -Z, bottom at the bottom of the wheels. All other
  parts are welded to it.
- Parts with the attribute `Paint` = true get a random color.
- Damage works by name too: `Bumper`, `Headlight`, `Taillight`, `Cabin`, `Windshield`, `RearWindow`. The crumpled pieces are
  added by the game.
- Parts named `Wheel`, `Rim`, `Headlight`, `Taillight`, `SirenRed` and `SirenBlue` roll and light up.
- A looped Sound in `Assets.Sounds` named after the car plus `Drive` (`LuxeryCarDrive`) is its own engine sound.

## What must stay in the Workspace

`LooseParts` moves everything lying loose in the Workspace to `ServerStorage.NotInGame` when a server starts. A module that
puts something there while it loads must give it the attribute `KeepInGame`.

## Limits

- `TripState.NextCityDistance` is the distance to the next city's **limits**, not its center.
- Cutting across country to another part of the spiral finds no road there.
