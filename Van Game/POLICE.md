# Police

What happens when a player hits a customer or somebody in the street.

## At a glance

| | |
| --- | --- |
| Server | `Systems.Npc.Police`; `Systems.Npc.Pedestrians` calls them |
| Client | `Client.UI.Hud.PoliceAlert` (the siren), `FineTag`, `Client.Npc.TaserView`, `Client.World.TrafficView` (the car) |
| Tuning | `Content.Police`, `Content.Pedestrians` |

## How it goes

1. **Hit somebody in a city**: a customer or a passer-by, with fists, a bat or a pistol. People near them run.
   [Families, children and grandparents](CUSTOMERS.md#who-cant-be-hurt) can't be hit.
2. After about 4 seconds the person you hit **picks up the phone**. For a customer, whoever is nearest does it. Hit the
   caller before they are done (3 seconds) and the call is cut off.
3. **Everybody sees a siren** beside the trip bar: "Cops called", then how far away the car is, then "Cops!".
4. **A police car** follows the van, or whoever did it while they are on foot.
5. **When the van stops**, two officers get out and run after the nearest player. If they stay next to somebody for 2
   seconds, the party is busted: the fine comes out of your cash, as much of it as there is.

On the open road nobody calls: there is no police outside a city.

## Tasers

An officer within 24 studs shouts, aims for about a second and fires. The aim stops following you just before the shot, so
**run sideways** and it misses. A hit costs 6 health, makes you drop what you hold and holds you still for 1.7 seconds. Only one
officer at a time aims at you, and nobody is stunned twice within 6 seconds.

## Fighting back

- **Hit the officers.** Five punches, three swings of a bat or four shots and one is out for 14 seconds. A hit also spoils
  their aim. The car waits for them, so this is the moment to drive off.
- **Ram their car** at 16 studs a second or more and it stands still for 4.5 seconds.

Both add to the fine: $20 for each officer you hit, $20 for each time you ram the car.

## Getting rid of them

- **Leave the city.** They give up at the city limits.
- **Pay the fine.** Press `P`, right on a gamepad's D-pad, or tap the red tag under the money.

The fine is $60, $20 more for every city you have passed, and $30 more for each further call while they are after you. It
is never more than $500.

## Test it

1. In a city, punch somebody on the sidewalk. The siren shows after about 4 seconds, the red tag after 7.
2. Stay parked: the car stops behind the van, two officers run at you and one aims a taser.
3. Punch both until they see stars, then drive off. The car follows once they are back in it.
4. Press `P` with enough cash: they drive away.
