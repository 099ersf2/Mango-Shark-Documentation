# Racing line and lap times

Both work on every circuit: the test circuit, Speedway, Hill Climb and Street Circuit. The highway isn't one.

## The racing line

Arrows on the road show the fastest way round. Their color tells the driver what to do:

| Color | Meaning |
| --- | --- |
| Green | Full gas |
| Yellow | Ease off |
| Red | Brake: too fast for what comes next |

The color compares your speed with the most **your** car can carry at each place, so better tires, brakes and wings turn the arrows
red later. Only the driver sees them, and only going the right way. Players can turn them off: Settings, "Racing line".

## Lap times

The clock starts at the painted start line. The colored box compares you with your best lap, 24 times a lap: green is faster, red is
slower, purple is a new best. Last and best laps are under it.

- A lap doesn't count if the car goes more than 12 studs past the edge of the road, or respawns.
- The best lap on each circuit is saved (`Vehicles.Laps.<Circuit>`), for all cars together.
- The player's device times the lap. The server follows the car by itself and only saves a lap it saw being driven.

## Change it

| To change | Where |
| --- | --- |
| How brave the line is | `CORNER_SHARE` and `BRAKE_SHARE` in `Shared.Vehicles.Circuits`. Higher is faster and harder to follow |
| How far the line stays from the edge | `EDGE` in the same module |
| Arrow colors, size and number | The top of `Client.Vehicles.RacingLine` |
| How far off the road spoils a lap | `OFF` in `Client.Vehicles.LapTimer` |

A new circuit gets both by itself: add it to `Content.Vehicles.Tracks`. Never rename an `Id`, or its saved times are lost.
