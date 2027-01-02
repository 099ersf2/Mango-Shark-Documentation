# Racing a friend

Two drivers race on any circuit, for 1, 3 or 5 laps.

1. While driving, press Race (J, Select on a gamepad, or the trophy button). Pick a track, the laps and who to race.
2. They get a card with RACE and NO. J or Select accepts too. Both have to be at the wheel.
3. Both cars go to the start line and wait for the lights.
4. Under the lap clock: your place, the lap, and the seconds to the other driver (green when you lead).
5. The result card shows both times, with a rematch.

INVITE FRIENDS opens Roblox's own invite window.

## Rules

- The server follows both cars and decides the winner. A car that cuts across the infield has to come back to where it left the road.
- Getting out, leaving the game, pressing Race and GIVE UP, or 12 seconds away from the road is giving up. The other driver wins.
- After the winner, the other driver has 60 seconds to finish.

## Where

| What | Where |
| --- | --- |
| Invites, the grid, who is ahead, the result | `Systems.Vehicles.Races`; times and limits are at its top |
| The menu, card, lights and place | `Client.Vehicles.RaceScreen` |
| Number of laps to pick from | `LAPS` in **both** modules |

## Test it in Studio

Test tab, **Clients and Servers**, 2 players, Start. One player alone can't race.
