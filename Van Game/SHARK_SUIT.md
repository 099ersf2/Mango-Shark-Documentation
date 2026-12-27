# The Mango Shark suit

An armoured suit with a shark's helmet, for admins only. The command `suit` calls it, and nothing in the game sells or drops it.

## At a glance

| | |
| --- | --- |
| Command | `suit` (also `sharksuit`, `mangoshark`), `suit gone` to remove it |
| Server | `Systems.Npc.SharkSuit` |
| Client | `Client.Suit.SuitView`, `SuitControl`, `SuitHud`, `SuitScene`, `SuitImpact`, `SuitBodyCam`, `SuitScan` |
| Tuning | `Content.SharkSuit` |
| Packets | `Shared.Packets.Suit` |
| Models | `Assets.SharkSuit` (pieces, `Ring`, the song `CallSong`) |
| Sounds | `Assets.IronSuit` |
| Screens | `StarterGui.SuitHud`, `SuitMask`, `SuitBars`, `StarterGui.Scene.BodyCam` |

## Keys

| Key | What it does |
| --- | --- |
| Left mouse | Punch. The third in a row is a smash that hits everybody in front |
| Right mouse | Tap: blast out of the palm. Hold for 0.9 seconds: the high beams, every 6 seconds |
| `F` | Fly, and land. From 22 studs up or more it is a slam. Flying steeply down to the ground lands too |
| `Space` | Up, while flying |
| Sprint | Boost, while flying forward. One tap is enough: it lasts until forward is let go |
| A side, twice | Barrel roll, while flying |
| `G` | Bodycam off, the finisher. Every 18 seconds, standing on the ground. In the air it is a slam |
| `H` | Mask up or down |
| `T` | Take the suit off |

Phones have buttons for all of them.

## Flying

| | Speed |
| --- | --- |
| Normal | 75 mph |
| Boost | 250 mph |
| Sonic, after 1.1 seconds of boost | 500 mph |

- The flight sound plays as long as the suit moves. The fast one plays without a gap for as long as the boost lasts.
- Low over the ground, the suit follows hills and roads by itself, so looking slightly down doesn't land it.
- The world loads ahead of whoever flies, so nobody has to stay near the van.
- A blast close to somebody hostile goes to them, and the display marks them.

All the numbers are in `FLY` in `Content.SharkSuit`.

## Putting it on

Calling the suit is a scene of 13 seconds, with rock music. The wearer can't move or be hurt until it ends. Other players see the pieces
and hear the song from where the wearer stands, but keep their own view.

1. A fist goes up. All the pieces come out of the sky with tails of light and circle overhead.
2. They dive down one by one, on the beat of the song. The hands come first, and the forearms grow out of them. The chest starts smallest.
3. Hats and hair under a piece disappear, all of them under the helmet.
4. A punch into the ground, as the lead guitar comes in.
5. The view goes into the mask. Two dark jaws shut over the screen, a band of light opens, and the blue display fades in.

| To change | Where |
| --- | --- |
| Order and times of the pieces | `STEPS` in `Content.SharkSuit` |
| How they fly in | `COME_AT`, `COME`, `CIRCLE_…`, `FLY_IN` |
| The song's start, its volume, the punch | `CALL` |
| The camera shots | `SHOTS` in `Client.Suit.SuitScene` |
| The song | The sound `Assets.SharkSuit.CallSong`. Now "Lightning Strike A" by APM Music, from the Creator Store |

!!! note
    The times follow a song of 126 beats a minute. With another song, change `SONG_AT` first, then `STEPS` and the shots if it is off the beat.

## Taking it off

The mask goes up and the arms rise. The pieces open a little, which shows the metal inside, and slide back. An empty suit with a hollow helmet
stays standing.

**Calling it back:** press `J`, or the button **Call suit** on touch, from 2 seconds after taking it off (`RECALL_AFTER` in `Content.SharkSuit`). It works
on foot, and calls that same suit from wherever it stands. The command `suit` does the same. A controller has no button for it yet.

## Fighting

- **Third punch**: a smash into the ground. It throws up to five foes, with pieces of the ground.
- **Closing in**: a punch at somebody hostile 6 to 18 studs away jumps to them first.
- **Every hit** stops the picture for a moment, shakes it and kicks the view. Stronger attacks do it more.
- **The last foe standing** goes down in slow motion, with black bars and dull sound.
- **Charging the high beams** darkens the world.

| To change | Where in `Content.SharkSuit` |
| --- | --- |
| Damage, reach and speed of each attack | `PUNCH`, `SMASH`, `BLAST`, `BEAM`, `SLAM`, `BODYCAM` |
| How hard a hit feels | `IMPACT` |
| The slow motion | `FINISH` |

## Cars and props

Everything the suit does damages vehicles, except the finisher. A dent shows where the blow came from, and a car without any health left smokes and stays where it is.

- **Smash, slam and high beams** also knock a car off the road, as hitting it with the van does.
- **The party's van** and cars from the admin commands lose health too. Only the suit does that to the van: fists, bats and guns just clank. Nobody hits the van from inside it.
- **Signs, lamps, trees and rocks** fly off as if a vehicle had hit them:

| Attack | Knocks over |
| --- | --- |
| Punch | Posts, cones, bushes, barriers, bales, signs, lamps |
| Blast | Also most trees |
| Smash, slam | Also small rocks |
| High beams | Nearly everything, big rocks too |

Fists, bats and guns damage cars and knock props over as well, without the suit ([Weapons](ROBBERS.md#weapons)). They can't hurt the van.

| To change | Where |
| --- | --- |
| How strong each attack is against props | `KNOCK` in `Content.SharkSuit` |
| How much a car takes, and when it gets a dent | `HEALTH`, `DENT_FROM`, `SHOVE_FROM` in `Content.Traffic` |
| How much the van takes from the suit | `VAN_SHARE` in `Content.Traffic` |

## Bodycam off

The finisher, a scene of about 7 seconds. The wearer can't be hurt meanwhile.

1. The suit cracks its knuckles.
2. The view goes to its body camera, and a hand covers the lens.
3. "BODYCAM OFF": a black screen, a lot of noise, and a few short flickers of what goes on.
4. The picture comes back. The foes rain from the sky, the suit shrugs, and an incident report says something like "They tripped."

It beats robbers and other attackers within 48 studs. It never hits customers, families, children or grandparents.

## The scan

Looking at somebody shows a small card next to them: a status, a name, their mood, what they are doing, and a bar with their health.

| Status | Who |
| --- | --- |
| INNOCENT, green | Customers and people in the street |
| AGGRESSIVE or UNVERIFIED, yellow | Angry customers, hitchhikers |
| HOSTILE, THIEF or NOT HUMAN, red | Robbers and other attackers |
| POLICE, blue | Officers |

A hitchhiker who is secretly a bandit is not given away.

Looking at a vehicle shows what it is, how fast it goes, and what is left of its hull. The party's van also shows its gas.

| Status | Which |
| --- | --- |
| CIVILIAN, green | Cars on the road |
| YOUR VAN or FRIENDLY, green | The party's van, cars from the admin commands |
| DAMAGED, yellow | One of those with less than half its hull |
| POLICE, blue | Patrol cars |
| HOSTILE, red | The robbers' car |
| WRECKED, red | Any car without hull |

## Good to know

- The suit lowers damage taken to about a third (`DAMAGE_TAKEN`).
- It can't fly more than 520 studs above the van (`FLY.CEILING`).
- The voice says one thing at a time: a fight, somebody hostile near, little health, a gas station near.
- Everybody sees the suit. Its pieces are made on each player's own device and cost nothing once they are on.
- **To change its look**, edit the models in `Assets.SharkSuit.Pieces`. Keep the invisible part `Fit`: it is the size of the body part under it.
