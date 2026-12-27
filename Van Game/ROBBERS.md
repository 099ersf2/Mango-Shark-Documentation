# Robbers, weapons and health

Raids on a parked van, and how to stop them.

## At a glance

| | |
| --- | --- |
| Server | `Systems.Npc.RobberService`, `WeaponService`, `HealthService`, `Targets`, `Loot` (what a thief carries), `Brawl` (how NPCs hit) |
| Client | `Client.Npc.WeaponController`, `WeaponView`, `CombatFeedback` |
| Tuning | `Content.Robbers`, `Content.Weapons` |

## A raid

Robbers come only when the van has been **parked for 8 s**, never before the second leg, and more often at night. A whistle
gives 4 s of warning. There is one more robber than there are players, up to five.

They run to the back doors, force them if they are shut, and need 3 s to fill a sack. **A whole raid takes at most 10%** of
the goods and of the cash. Beat a robber who has a sack and it drops. A beaten robber sees stars, runs home and leaves a
small reward.

They give up after 80 s, or when the van drives off.

## Weapons

| Weapon | Damage | Notes |
| --- | --- | --- |
| Punch | 20 | Empty hands, left and right in turn. Hitting a [customer](CUSTOMERS.md#punching-a-customer) or passer-by gets the [police](POLICE.md) called, with any weapon |
| Baseball bat | 34 | $40. Hits two at once |
| Taser | 45 | Only for the [Police class](CLASSES.md). Reaches 24 studs and holds still |
| Pistol | 25 | $350. 8 rounds; needs Ammo |

The swing or shot shows at once on your screen. The server checks the weapon, the pace, the distance, the direction and
walls before it hurts anybody. Teammates and the party's van can't be hurt.

### Signs, lamps, trees and rocks

A weapon also hits what stands beside the road. Blows add up until it falls: `Force` in `Content.Weapons` for each blow, against the thing's toughness
in `Content.RoadProps`.

| | Post | Lamp | Tree |
| --- | --- | --- | --- |
| Punch (18) | 1 | 3 | 3 to 4 |
| Bat (34) | 1 | 2 | 2 |
| Pistol (20) | 1 | 3 | 3 |

The taser does nothing to them.

## Knocked out

Nobody dies. At zero health you are out for 8 s and wake up beside the van. A teammate can hold `E` for 3 s to help you up
sooner, for free. Health does not come back by itself: a bandage gives 50.

## Limits

- Not tested: helping up a teammate, and raids with two or more players.
- Raids were started by hand in tests, so how often they really come still has to be felt out in play.
