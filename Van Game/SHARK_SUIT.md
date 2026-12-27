# The Mango Shark suit

An armoured suit with a shark's helmet, for admins only. The command `suit` calls it, and nothing in the game sells or drops it.

## At a glance

| | |
| --- | --- |
| Command | `suit` (also `sharksuit`, `mangoshark`), `suit gone` to remove it |
| Server | `Systems.Npc.SharkSuit` |
| Client | `Client.Suit.SuitView`, `SuitControl`, `SuitHud`, `SuitScene` |
| Tuning | `Content.SharkSuit` |
| Packets | `Shared.Packets.Suit` |
| Models | `Assets.SharkSuit` (pieces, boxing glove, spring, "BONK!", `Ring`, the song `CallSong`) |
| Sounds | `Assets.IronSuit` |
| Screens | `StarterGui.SuitHud`, `StarterGui.SuitMask` |

## Keys

| Key | What it does |
| --- | --- |
| Left mouse | Punch |
| Right mouse | Tap: blast out of the palm. Hold for 0.9 seconds: the high beams, every 6 seconds |
| `F` | Fly, and land. From 22 studs up or more it is a slam. Flying steeply down to the ground lands too |
| `Space` | Up, while flying |
| Sprint | Boost, while flying forward. One tap is enough: it lasts until forward is let go |
| A side, twice | Barrel roll, while flying |
| `G` | BONK, the finisher. Every 14 seconds, standing on the ground. In the air it is a slam |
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
stays standing. `suit` then calls that same suit back, from wherever it stands.

## BONK

A windmill of the arms, then a giant boxing glove on a spring shoots out of the chest. Robbers and other attackers in front fly into the sky, twinkle, and
fall back down. It never hits customers, families, children or grandparents.

## Good to know

- The suit lowers damage taken to about a third (`DAMAGE_TAKEN`).
- It can't fly more than 520 studs above the van (`FLY.CEILING`).
- The voice says one thing at a time: a fight, somebody hostile near, little health, a gas station near.
- Everybody sees the suit. Its pieces are made on each player's own device and cost nothing once they are on.
- **To change its look**, edit the models in `Assets.SharkSuit.Pieces`. Keep the invisible part `Fit`: it is the size of the body part under it.
