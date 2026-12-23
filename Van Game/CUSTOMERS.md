# Customers

Who buys from the van, and what they pay.

## At a glance

| | |
| --- | --- |
| Server | `Systems.Npc.CustomerService`, `Goods` (what a player can hand over), `NpcService` (bodies) |
| Client | `Client.Npc.NpcView`, `NpcRig`, `OrderBoard` |
| Tuning | `Content.Customers` |

## Two ways to sell

- **The queue.** Park in a city, or near houses, with the back doors open and goods on the shelves. People line up. A city
  has 16 customers, 5 more per extra player, then one more every 40 s.
- **The bell.** Ring a `Door`. Somebody comes out, to the van if it is parked near. The van must be within 150 studs. Each
  house buys once every 10 minutes.

Customers stand outside and never get in.

## An order

One to three kinds of goods, mostly what you really have. Take them from the shelves and press `E` at the customer, or just
hold the thing out to them. Everything they asked for is handed over one by one.

| Part of the pay | How much |
| --- | --- |
| Price | `Sell` in `Content.Items`, 25% more for the item this city wants |
| Speed tip | Up to 20%, all of it within 8 s |
| Row of finished orders | 5% each, up to 25% |

A customer who waits too long (45 s) goes home and the row starts over. Nothing is taken away.

`TripState.WantedItem` is what this city pays extra for, and `NextWantedItem` what the next one wants. Both are on the
HUD, so a party can buy for the next town.

## How they move

A customer or robber is one invisible anchored part on the server, with no Humanoid and no physics. A walk is written once
as attributes, and `Shared.Npc.Motion` works out the same position on every device. Clients draw the body. Thirteen walking
people cost about 0.015 ms of server time a frame.

## How to verify

1. Stock a shelf, open the back doors in a city and wait two seconds.
2. Serve an order and compare the cash: price, plus the tip shown.
