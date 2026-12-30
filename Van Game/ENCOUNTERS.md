# On the open road

What happens between two towns: robbers in a pickup, animals, flat tires, storms, fog, a broken road, hitchhikers, and 51 smaller courses, skies and
dares.

## At a glance

| | |
| --- | --- |
| Where and how often | `Systems.World.Encounters`, `Content.Encounters` |
| The events | `Systems.World.RoadEvents` and `Client.World.RoadEvents`, one child module each |
| Tuning | `Content.RoadEvents`; `Content.RoadExtras` for courses, skies and dares |
| Hitchhikers | [Their own page](HITCHHIKERS.md) |

## Places, not a timer

The whole trip is laid out from its seed when it starts. Every encounter has **a place along the road** and starts when the van gets there, so standing still never
brings one. None is within 1,700 studs of a town's limits or 500 studs of a gas station or trading post. They are 1,900 to 4,200 studs apart: about 20 to 50 seconds of
driving. On a [hard trip](GOALS.md#hard-trips) they are 30% closer.

**One big thing at a time.** While one is going on, or during a raid or a police chase, the next is put off a little further down the road.

## The events

| Event | What happens | What the party does |
| --- | --- | --- |
| Robber chase | A pickup catches up and robbers jump on the back of the van to grab goods. From the second leg | Hit them, swerve, brake hard, or ram the pickup |
| Animals | Cows, ducks or a goat on the road | Honk and steer around. A hit costs 4% of the van's health; the animal is fine |
| Flat tire | The van pulls to one side and does 45 studs/s at most | Stop and hold `E` at the wheel, or limp to town, where it is fixed |
| Storm | Rain, less grip, and gusts that push after a warning | Slow down and hold on |
| Fog | You only see the next bit of road, and it gets thicker and thinner. Numbers: `Fog` in `Content.RoadEvents` | Slow down and watch the road |
| Broken road | A hole with a ramp in front of it | Jump at 40 MPH for a tip, or go around on the grass |
| Police chase | Only with the gnome bandit aboard. A police car catches up and shoots | See below |

### Courses, skies and dares

Every row of `Content.RoadExtras` is an event of its own. Three modules run all of them: `Course`, `Sky` and `Dare` in `Systems.World.RoadEvents`.

| Kind | What it is | Which |
| --- | --- | --- |
| **Course**, to collect | Drive through things for cash, fuel, repairs or speed | Money trail, fuel cans, lost tools, boost pads, the sleigh, money plane, candy blimp, supply drop, visitors |
| **Course**, to dodge | A hit costs speed, grip or some health | Potholes, oil, glue, bananas, cones, barrels, logs, rockfall, hay bales, tumbleweeds, tires, giant snowballs |
| **Course**, for fun | Bump them or let them pass | Melons, pumpkins, bowling night, beach balls, soccer balls, rubber ducks, gnomes, chickens, frogs, crabs |
| **Sky** | Weather or a sight over a stretch of road | Sandstorm, blizzard, heat wave, leaf storm, meteor shower, northern lights, rainbow, eclipse, cotton candy clouds, fireworks |
| **Dare** | A rule for the driver for a while, for a little cash | Speed cameras, sleeping babies, egg run, rush order, honk-off, stunt driver, minimum speed, driving test, cruise control, the snail mile |

One course can take 14 of the van's 100 health at most. In a heat wave, driving flat out for long makes the van crawl for a few seconds. A town ends a sky or a dare.

### The police chase

It starts 45% to 55% of the way to the bandit's stop. One police car comes from behind, two for a party of three or on a hard trip. How they shoot is on the
[Police](POLICE.md#shooting-at-the-van) page. Ways out:

- **Swerve**, so they miss, or **brake**, so they run into you.
- **Shoot back** out of the open back doors. They stay open during the chase.
- **The turbo.** A chasing car keeps up with any van without it.
- **Throw the bandit out**, or keep going: they give up after 4,200 studs.
- **Stop** for 4 seconds and you are busted. They take the bandit and a fine: $60, and $30 more for each leg.

Getting away earns a tip from the bandit.

## Add an encounter

```lua
-- Runs on: server
Encounters.Register("Parade", function(encounter)   -- in Init, with a row "Parade" in Content.Encounters
	-- encounter.Distance is its place along the road, encounter.Random its own dice
	-- call encounter.Finish() once when it is over
	return true   -- false: it can't happen now
end)
```

Something that starts by itself asks for the road first: `Encounters.Take("Alien")`, and later `Encounters.Release("Alien")`.

**A course, sky or dare needs no code**: add a row to `Content.RoadExtras` and one with the same `Id` to `Events` in `Content.Collection`. The fields are
explained at the top of `Content.RoadExtras`.

## Test it

The admin command `event <name>`, such as `event BowlingNight`, brings one on the road ahead.


Workspace attributes, in Studio only:

- `ForceEncounter` = `"Animals"` or another kind starts it right ahead of the van. `"None"` keeps the road quiet.
- `ForceHerd` = `"Cows"`, `"Ducks"` or `"Goat"`.

## Stand-ins to replace

`Assets.Animals` (`Cow`, `Goat`, `Duck`, `Duckling`) and `Assets.RoadEvents` (`JumpRamp`, `BrokenHole`, `TrafficCone`, `Barrier`, `WarningSign`, `Box`, `Umbrella`, `FlatTire`). Keep the
animals' `Root` and the parts named `LegA`, `LegB`, `WingA` and `WingB`, and the ramp's solid `Slope` parts.

The things on the road are the models in `Assets.RoadThings` (34, from `Cash` to `Ufo`). Replace any of them with your own of the same name; keep the pivot on the ground,
or in the middle for those that roll.

## Limits

- All 51 courses, skies and dares were started once in Studio with one player. Not every one was watched to its end, and none was tried on a phone.

- Tested with one player on a PC. Two or more players, phones, and hitting robbers from inside the moving van still have to be tried.
