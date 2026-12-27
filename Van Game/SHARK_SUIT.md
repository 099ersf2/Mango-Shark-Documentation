# The Mango Shark suit

An armoured suit with a shark's helmet, for admins only. The command `suit` calls it, and nothing in the game sells or drops it.

## At a glance

| | |
| --- | --- |
| Command | `suit` (also `sharksuit`, `mangoshark`), `suit gone` to remove it |
| Server | `Systems.Npc.SharkSuit` |
| Client | `Client.Suit.SuitView`, `SuitControl`, `SuitHud` |
| Tuning | `Content.SharkSuit` |
| Packets | `Shared.Packets.Suit` |
| Models | `Assets.SharkSuit` (pieces, boxing glove, spring, "BONK!") |
| Sounds | `Assets.IronSuit` |
| Screens | `StarterGui.SuitHud`, `StarterGui.SuitMask` |

## Keys

| Key | What it does |
| --- | --- |
| Left mouse | Punch |
| Right mouse | Blast out of the palm |
| `F` | Fly, and land. Flying down to the ground lands too |
| `Space` | Up, while flying |
| Sprint | Fast, while flying forward |
| `G` | BONK, the finisher. Every 14 seconds, standing on the ground |
| `H` | Mask up or down |
| `T` | Take the suit off |

Phones have buttons for all of them.

## Putting it on

1. The pieces fly in one by one, small. The hands come first, and the forearms grow out of them. The chest starts smallest.
2. Each piece clicks on, grows, and makes the body react. Hats and hair under a piece disappear, all of them under the helmet.
3. The mask shuts two dark jaws over the screen. A band of light opens, and the blue display fades in.

It takes about six seconds. The order and times are `STEPS` in `Content.SharkSuit`.

## Taking it off

The mask goes up and the arms rise. The pieces open a little, which shows the metal inside, and slide back. An empty suit with a hollow helmet
stays standing. `suit` then calls that same suit back, from wherever it stands.

## BONK

A windmill of the arms, then a giant boxing glove on a spring shoots out of the chest. Robbers and other attackers in front fly into the sky, twinkle, and
fall back down. It never hits customers, families, children or grandparents.

## Good to know

- The suit lowers damage taken to about a third (`DAMAGE_TAKEN`).
- It can't fly far from the van, because the world is only there around it (`FLY.FROM_VAN`, `FLY.CEILING`).
- The voice says one thing at a time: a fight, somebody hostile near, little health, a gas station near.
- Everybody sees the suit. Its pieces are made on each player's own device and cost nothing once they are on.
- **To change its look**, edit the models in `Assets.SharkSuit.Pieces`. Keep the invisible part `Fit`: it is the size of the body part under it.
