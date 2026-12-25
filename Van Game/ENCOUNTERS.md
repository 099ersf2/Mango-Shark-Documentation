# On the open road

What happens between two towns: robbers in a pickup, animals, flat tires, storms, fog, a broken road and hitchhikers.

## At a glance

| | |
| --- | --- |
| Where and how often | `Systems.World.Encounters`, `Content.Encounters` |
| The events | `Systems.World.RoadEvents` and `Client.World.RoadEvents`, one child module each |
| Tuning | `Content.RoadEvents` |
| Hitchhikers | [Their own page](HITCHHIKERS.md) |

## Places, not a timer

The whole trip is laid out from its seed when it starts. Every encounter has **a place along the road** and starts when the van gets there, so standing still never
brings one. None is within 1,700 studs of a town's limits or 500 studs of a gas station or trading post. They are 2,600 to 5,600 studs apart: 30 to 65 seconds of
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

## Test it

Workspace attributes, in Studio only:

- `ForceEncounter` = `"Animals"` or another kind starts it right ahead of the van. `"None"` keeps the road quiet.
- `ForceHerd` = `"Cows"`, `"Ducks"` or `"Goat"`.

## Stand-ins to replace

`Assets.Animals` (`Cow`, `Goat`, `Duck`, `Duckling`) and `Assets.RoadEvents` (`JumpRamp`, `BrokenHole`, `TrafficCone`, `Barrier`, `WarningSign`, `Box`, `Umbrella`, `FlatTire`). Keep the
animals' `Root` and the parts named `LegA`, `LegB`, `WingA` and `WingB`, and the ramp's solid `Slope` parts.

## Limits

- Tested with one player on a PC. Two or more players, phones, and hitting robbers from inside the moving van still have to be tried.
