# World

The road, the cities and everything beside it, made from a seed.

## At a glance

| | |
| --- | --- |
| Server | `Systems.World.WorldService` (`Planner`, `Builder`) |
| Shared | `Shared.World.RoadPath`, `Cities`, `Biomes`: the same answers on server and client from the same seed |
| Client | `Client.World.Environment`: ground color, air, night, hills |
| Tuning | `Content.World`, `Content.Trip` |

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

## What must stay in the Workspace

`LooseParts` moves everything lying loose in the Workspace to `ServerStorage.NotInGame` when a server starts. A module that
puts something there while it loads must give it the attribute `KeepInGame`.

## Limits

- `TripState.NextCityDistance` is the distance to the next city's **limits**, not its center.
- Cutting across country to another part of the spiral finds no road there.
