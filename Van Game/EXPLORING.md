# Exploring and treasure

Reasons to stop the van: places away from the road, each with something to do and a treasure no store sells.

## At a glance

| | |
| --- | --- |
| Server | `Systems.World.Explore` (prompts, moving parts, the find), `WorldService.Sites` (builds the places), `Planner` (chooses where) |
| Client | `Client.World.ExploreView` (signs, moving parts, the find), `WorkView` (the bar, tools and hands) |
| Tuning | `Content.Explore` (places), `Content.Treasures` (finds), `COLLECTOR_CHANCE` and `COLLECTOR_PAY` in `Content.Customers` |
| Models | `ReplicatedStorage.Assets.ExploreSites` (places), `ReplicatedStorage.Assets.Items` (finds) |

## How it plays

1. A wooden arrow sign beside the road points down a dirt trail.
2. The trail ends at a place: a crashed plane, a leaning farmhouse, a tiny chapel, a lookout tower.
3. Do what there is to do: pry a door, dig, crank a winch, light torches, ring bells in the right order. See [Working on something](#working-on-something).
4. A treasure appears, often with a little cash.
5. Carry it to the van, put it on a shelf and sell it.

A trip has about 20 places: 3 or 4 on every leg, and 4 in side caves of the [underground roads](WORLD.md#underground-roads). None repeats within a trip.
What was opened stays open for the whole trip and never pays twice.

## Seeing where something is

- **A yellow chest pin** hangs over places with loot, from 380 studs. Close up, the nearest one says what to do, such as "Rob it, or blow it up: the next
  town goes dark". It goes when the place is empty. At most three show, and no words while driving fast.
- **Signs** at the road have a yellow LOOT plate.
- **Small loot**: some scarecrows, suitcases, dumpsters and so on can be searched once a trip. What is in them is `Content.RoadLoot`; `Shared.World.RoadLoot`
  marks a model as one.

Code: `Client.World.PlaceMarks`. Look: `StarterGui.Templates.PlaceMark`.

## Working on something

Tap `E` at the prompt to start. A mark runs along a bar: press again in the yellow part for a strong beat, in its middle for a perfect one.
The tool comes out, the arms follow it, and boards crack a little more with every beat. Walking away, jumping or being hit ends it.
Beats and speeds are in `WORK` and `VERBS` of `Content.Explore`.

## The bunker

Turn both wheels within six seconds and the door swings open. Inside are a crate, a locker and a footlocker, each with loot of its own.
The treasure comes when all three are searched. The control hut of a [substation](WORLD.md#blowing-things-up) works the same way.

## Treasure

32 finds: paintings, trophies, artifacts, jewels and curiosities.

| Tier | Chance |
| --- | --- |
| Curiosity | 55% |
| Antique | 28% |
| Rare | 13%, and at least one by the third place opened |
| Legendary | 4%, at most one in a trip |

Any customer may buy one. **Collectors** come only when there is treasure on the shelves, ask for that exact thing and pay 1.5 times its price.
Finds and places each have a page in the [collection book](GOALS.md#collection-book).

## Adding a treasure

1. Add a row to `FINDS` in `Content.Treasures`. It becomes an item and a page of the book by itself.
2. Put a model with the same name in `ReplicatedStorage.Assets.Items`, with an invisible part `Hitbox` around it.

## Changing or adding a place

Every place is a normal model in `ReplicatedStorage.Assets.ExploreSites`. Change it freely, but keep these parts:

| Part | What it is |
| --- | --- |
| `Root` | The PrimaryPart: invisible, on the ground in the middle, its front to the road |
| `Task1`, `Task2` ... | Invisible parts where the prompts are |
| `Treasure` | Invisible part where the find appears. Nothing solid may be inside it, also after a door has opened |
| `Act1` ..., `ActDone` | Optional. What moves when a task, or everything, is done. Attributes: `Move`, `Turn`, `Seconds`, `Fade` |
| `Floor` | Optional. Floors on the ground: no grass grows under them |

A new place also needs a row in `KINDS` of `Content.Explore`. When a door has the next step behind it, give the step before it `Opens = true`,
or nobody gets in. The comment at the top of that module explains every field.

## Limits

- Tested with one player in Studio. The place with two wheels is meant for two people, and that is untested.
- On a real phone nothing here has been tried.
- Robbers and the recycler can take treasure, like other goods.
