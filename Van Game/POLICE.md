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

## When they leave

After a paid fine, an arrest or a call-off, the officers walk back to their car and drive off. Until they are out of sight:

- Hit one of them, and they all turn around. The fine starts again, plus the extra for hitting an officer.
- When somebody else is hit and the police get called, the same officers come back. No new car is sent.

## Backup

**One minute after the first car gets to you, the police call for backup.** An officer says it into the radio, everybody gets
a message, and another car with two more officers comes from the other side. A minute later a third one comes. There are
never more than three cars and six officers.

- The clock starts when the first car reaches you, not when it sets off, and it keeps running while you drive.
- Backup doesn't change the fine. Paying it or leaving the city sends all of them away.
- The siren shows how far away the nearest car is.
- In `Content.Police`: `BACKUP_SECONDS`, `CARS_MAX` and `PLACES` (where each car keeps behind the van). A fourth car
  needs one more entry in `PLACES`.

## How they move

**Side by side, not in a line.** Every officer has a lane, 5 studs from the next, and runs a little ahead of or behind the
others. Close to you they spread out in an arc around you. With everybody in the van they take places around it.

- They walk around the van, and never fire a taser through it.
- They get back in at the door of their own car.
- In `Content.Police`: `LANE`, `LAG`, `FAN_FROM`, `FAN_DEGREES` and `RING`.

## Shooting at the van

While the van drives faster than 11 mph, an officer leans out of the car window and shoots at it. The same happens in a
[police chase](ENCOUNTERS.md#the-police-chase) on the open road.

- They aim for a second or more, fire four shots and duck to reload. **Swerving** makes them miss.
- A hit costs the van 2 health, 3 on a hard trip. With the back doors open, some hits go to a player standing in the back.
- **Open the back doors and shoot back.** Three pistol shots and the officer ducks away for 9 seconds. Eleven at the front of the car and it is
  wrecked; in town it drives again after 12 seconds.

`Systems.Npc.PoliceGuns` runs it, `GUN` in `Content.Police` has the numbers.

## Fines and the FBI

`Systems.Trip.Fines` counts every fine. Ten on one trip change [the ending](TRIP.md#three-endings): the FBI is waiting at the last city. With a [Police player](CLASSES.md) aboard nobody is fined.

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

The fine is $60, $48 more for every city you have passed, and $30 more for each further call while they are after you. It
is never more than $500.

## Test it

1. In a city, punch somebody on the sidewalk. The siren shows after about 4 seconds, the red tag after 7.
2. Stay parked: the car stops behind the van, two officers run at you and one aims a taser.
3. Punch both until they see stars, then drive off. The car follows once they are back in it.
4. Keep away from them for a minute: an officer calls for backup and a second car comes.
5. Press `P` with enough cash: they all drive away.
