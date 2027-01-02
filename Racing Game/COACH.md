# Driving coach

It records every lap, compares it with how your car could be driven, and shows which turns cost you time and why. It is written
rules and physics, not a chatbot, so its numbers come from your real lap.

1. Drive one full lap of any circuit, from the start line.
2. Under the lap clock: the turn that cost the most, what to do there, and the seconds it cost.
3. Next lap, the same strip warns you before each of your three worst turns. A red band on the road shows where to brake.
4. Do a turn better and it shows BETTER with the time you gained.
5. Coach (K, or COACH in the Race menu on a phone or gamepad) opens the map: every turn, the time lost, the mistake, and your speed
   next to the coach's.

It remembers your usual mistake in each turn after you leave. Settings, "Driving coach", turns the strip and the band off.

## The mistakes it finds

| It says | Because |
| --- | --- |
| BRAKE LATER | You braked while there was still room |
| BRAKE SOONER | You were faster than the turn allows |
| CARRY MORE SPEED | You were slower in the middle than the tires need |
| GET CLOSER IN, STAY WIDER | You were away from the best line in the middle |
| GAS SOONER | You waited with the gas on the way out |
| DON'T COAST | Neither pedal was down |
| STAY ON THE ROAD | You left it |

A turn lasts until you brake for the next one, so a slow exit counts all the way down the straight. Each bit of lost time goes to
one mistake only.

"Your best turns" is your best time in each turn added up. "Coach" is the target for the car you are in, with its parts.

## Where

| What | Where |
| --- | --- |
| Finding mistakes, and what counts as one | `Shared.Vehicles.LapStudy`, numbers at its top |
| Recording, the strip, the band, the screen, the words | `Client.Vehicles.Coach` |
| Saving | `Systems.Vehicles.LapTimes`, in `Vehicles.Laps.<Circuit>.Coach` |

A new circuit works by itself: its turns are found from the road.
