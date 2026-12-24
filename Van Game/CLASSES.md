# Classes and recycling

Six classes, each with four levels, and the team shop that the Recycler feeds.

## At a glance

| | |
| --- | --- |
| Server | `Systems.Trip.Classes` (owning, choosing, levels), `ClassEffects` (walk speed, vest, arrests), `Recycling` |
| Client | `Client.UI.Menus.ClassPage`, `RecyclePage`, `Client.Fun.EatView` |
| Content | `Content.Classes`, `Content.Recycling` |
| Saved in | `Classes`, `Class` and `ClassLevels` in `Content.Progress`. Recycling points and team upgrades are never saved |

Buy a class with Hearts, pick it in the lobby, and level it up with more Hearts. It is locked during a trip. Every number is in
`Content.Classes`.

## The classes

| Class | Price | Levels 2 / 3 / MAX | Starts with |
| --- | --- | --- | --- |
| Bargainer | 20 | 40 / 90 / 180 | |
| Bodybuilder | 20 | 40 / 90 / 180 | Baseball bat |
| Stocker | 30 | 50 / 100 / 200 | |
| Driver | 40 | 60 / 120 / 240 | |
| Recycler | 50 | 70 / 140 / 260 | |
| Police | 60 | 80 / 160 / 300 | Taser and a vest (25% less damage) |

| Class | Perk | LVL 1 | LVL 2 | LVL 3 | MAX |
| --- | --- | --- | --- | --- | --- |
| Bargainer | Selling price | +10% | +15% | +20% | +25% |
| | Buying price | -5% | -10% | -20% | -25% |
| Bodybuilder | Walk speed | +2 | +3 | +3 | +4 |
| | Knockback | +15% | +20% | +25% | +35% |
| | Damage | +15% | +35% | +55% | +75% |
| | Health | +5% | +10% | +15% | +25% |
| Stocker | Pocket slots | +1 | +1 | +2 | +3 |
| | Boxes carried at once | 2 | 2 | 2 | 2 |
| | Walk speed | +0 | +3 | +4 | +6 |
| Driver | Fuel use | -10% | -15% | -25% | -40% |
| | Repairs | -15% | -35% | -35% | -35% |
| | Refueling speed | +25% | +35% | +40% | +70% |
| | Top speed, MPH | +5 | +10 | +15 | +30 |
| | Acceleration | +0.25 | +0.5 | +1 | +2 |
| Police | For each arrest | $50 | $75 | $100 | $175 |
| Recycler | Gas for each item | 5% | 7% | 10% | 15% |
| | Points for each item | 1 | 2 | 3 | 4 |
| | Seconds between bites | 10 | 8 | 6 | 4 |

- **Driver**: fuel use, top speed and acceleration count while they drive. Repairs and refueling are only cheaper and faster when they do it.
- **Stocker**: hold a box, look at another one and press `G`. Dropping drops both. When the lower box is empty the top one is in your hands.
- **Police**: a robber they beat is arrested, and the party gets the reward. With one of them aboard nobody is fined, for anything.
- **Taser**: reaches 24 studs and holds whoever it hits still for 2.2 seconds.

## The Recycler

Hold or look at goods or rubbish and press `X` (Select on a gamepad) to eat it. `Z` switches between the two modes:

- **Gas**: fills the tank a little.
- **Points**: gives recycling points to the whole party.

While a Recycler is on the trip, five pieces of rubbish lie around the van wherever it stops.

**Team upgrades** are on the Recycle page of the menu. Anybody can spend the points, everybody has the upgrade, and both are gone after the trip.

| Upgrade | Points | |
| --- | --- | --- |
| Reinforced Vehicle | 20 | +25% van health |
| Expanded Fuel Tank | 25 | +25% room for gas |
| Lightweight Shoes | 30 | +2 walk speed |
| Extra Pockets | 35 | +1 pocket slot |
| Reinforced Clothing | 40 | 15% less damage |
| Golden Business | 50 | +10% selling price |

## Add a class or a perk

A class is a row in `Content.Classes` with four tables in `Levels`. Ask for a perk where it matters:

```lua
-- Runs on: server
local Classes = require("@Systems/Trip/Classes")
local Skills = require("@Systems/Trip/Skills")

price *= Skills.GetPerk(player, "BuyPrice")       -- a multiplier, 1 without it. Includes their skills
slots += Classes.GetBonus(player, "Slots")        -- something added, 0 without it
```

A new perk also needs its text in `PERKS`. A team upgrade is a row in `Content.Recycling`; ask with `Recycling.Has("Shoes")`.

## Test it

`hearts . 3000` in the [admin bar](ADMIN.md) pays for everything, and `points 200` for all team upgrades. In Studio, `StudioLobby = true` on the
workspace opens the lobby, where a class can be picked.

## Limits

- Tested with one player. A friend's boxes, vest and bites on your screen still have to be seen.
- Prices in Hearts are a first guess.
