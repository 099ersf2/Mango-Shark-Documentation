# Hitchhikers and aliens

Strangers beside the open road who want a ride. Most are only odd. Some are aliens.

## At a glance

| | |
| --- | --- |
| Server | `Systems.Npc.Hitchhikers` and its child `Aliens` |
| Client | `Client.Npc.HitchhikerView`, `Client.UI.Hud.Hitchhikers` |
| Tuning | `Content.Hitchhikers`; how often is `Hitchhiker` in `Content.Encounters` |
| Packets | `Shared.Packets.Hitchhikers` |
| Stand-ins to replace | `Assets.Hitchhikers`: `Sign`, `DropSpot`, `Saucer`, `Beam`, `AlienFace`, `FreezeRay` |

## A ride

1. An adult stands beside the road with a sign. **Stop and hold `E`, or honk.** Driving past costs nothing.
2. They take the free passenger seat, or stand in the back. Take that seat and they move to the back.
3. A card on the HUD shows where they want to get out. **Slow down under 5 mph near the glowing spot** (75 studs along the road) and they get out and pay.
4. Miss it and they complain, get out in the next town and pay less.

What they say shows in a speech bubble over their head, for everybody in the van.

One rider at a time. Each personality has its own lines, fare and habits: a snack thief takes things off the shelves, a sleepy one
has to be woken with the horn.

**Throw somebody out**: hold `Z` (left bumper on a gamepad) with the van nearly standing still. An innocent rider costs reputation.
Somebody with a bounty, or an alien, pays.

**The gnome bandit** is wanted: about halfway to their stop the [police come after the van](ENCOUNTERS.md#the-police-chase).

## Aliens

About 3 in 10 hitchhikers are shapeshifters, 45% on a [hard trip](GOALS.md#hard-trips). There are clues: strange lines, a flash of green in the
eyes, a face that glitches.

Close to their stop they show what they are:

1. The **freeze ray** stops the van, wherever the alien sat.
2. It **drags one player** out and off to a beam beside the road.
3. **Friends hit it** three times and it lets go. It flees and leaves a reward.
4. **The player struggles** by tapping `Space`, `A` or the screen. That works alone too.
5. If it wins, the player goes up the beam and falls back beside the van a few seconds later, a bit green. The party loses 5% of its cash, $150 at
   most.

The van always thaws, also after a tow or when somebody leaves.

## Add a personality

Add a row to `Personalities` in `Content.Hitchhikers`, and the same `Id` to `Hitchhikers` in `Content.Collection`. Use adult looks only.

## Test it

In Studio set the workspace attributes `ForceEncounter = "Hitchhiker"` and `ForceHitchhiker` = an `Id` or `"Alien"`, then drive out of town.

## Limits

- Tested with one player: friends saving each other, and touch and gamepad controls, still have to be tried.
