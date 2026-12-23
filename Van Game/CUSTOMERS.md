# Customers

Who buys from the van, what they pay, and what happens when you punch them.

## At a glance

| | |
| --- | --- |
| Server | `Systems.Npc.CustomerService`, `ShopService` (open or closed, the spot), `Homes` (who is home), `AngryCustomers`, `Goods` (what a player can hand over), `NpcService` (bodies), `Systems.Trip.Reputation` |
| Client | `Client.Npc.NpcView`, `NpcRig`, `Faces`, `OrderBoard`, `Speech`, `Client.UI.Hud.ShopStatus` |
| Tuning | `Content.Customers`, `Content.Shop`, `Content.Reputation`, `Content.Faces` |

## Two ways to sell

- **The queue.** Open the shop with goods on the shelves, and people line up. How soon and how many depends on the spot.
- **The bell.** Ring a `Door`. Somebody comes out, to the van if it is parked near. The van must be within 150 studs.

Customers stand outside and never get in.

## Opening the shop

**You choose when to sell.** Press `C` within 60 studs of the van (`Content.Shop.REACH`), in it or around it. On a
gamepad click the right stick, on a phone tap the OPEN / CLOSED tag at the top left. The van has to be parked.

Opening the shop opens the back doors too. Shutting the doors or driving off closes it. Open doors alone bring nobody, so a
party can load in peace. With empty shelves the shop opens, but nobody comes, and the party is told so.

The key is the input action `General.ToggleShop`. The server (`ShopService`) checks the distance and says why it can't open.

## Where to park

The HUD names the spot while the van stands or rolls slowly.

| Spot | Next customer after about | Line up to | For example |
| --- | --- | --- | --- |
| Great | 4 s | 8 | In front of a house or the bulk store |
| Good | 9 s | 6 | On a city street with shops close by |
| Quiet | 20 s | 3 | The edge of a city |
| Bad | 45 s | 2 | The open road |

Every wait is up to 25% shorter or longer, 25% quicker for each extra player, and changes with your
[reputation](#reputation).

The score is the best building near the van, plus 30% of all the others, plus a little inside a city. Scores and ranges are
in `Content.Shop.TRAFFIC`.

- **Houses** have two or three people each, who walk over from their own door. After that the house is empty for 10
  minutes and worth little, so move on to the next one. The bell uses the same people.
- **A city's streets** have 16 more customers, 5 more per extra player, then one more every 40 s.
- **On the open road** somebody passes by now and then.

## Reputation

What people think of the party this trip, 0 to 5 stars, starting at 3. It is `TripState.Reputation`, 0 to 100.

| What | Stars |
| --- | --- |
| An order finished | +0.1 |
| Somebody waited too long and left | −0.1 |
| A customer punched | −0.6 |
| Each customer who saw it and ran | −0.05 |

At 0 stars the wait between customers is 2.2 times as long and tips are 60% lower. At 5 stars the wait is 30% shorter and
tips are 40% higher.

## Punching a customer

With empty hands, look right at a customer and click. The key list says **Punch** and their name. They turn red, steam and
stamp their feet, and then one of two things happens:

- **They fight** (55%). They come after you with their fists, 9 damage a blow. After two hits or 9 seconds they go to the
  van, take up to three things (at most 12% of the stock, or one thing worth $12) and run. With the doors shut or the
  shelves empty they take up to $20. **Hit a thief and everything drops.** Three more punches and a fighter gives up.
- **They run** and shout. Grandparents and anybody with family always run.

Their order is gone, the row of orders starts over, and everybody else in line may run too (40% each). The rest keep their
distance for a moment.

Only fists reach a peaceful customer. Once they fight back, the bat and the pistol work as well.

## An order

One to three kinds of goods, mostly what you really have. Take them from the shelves and press `E` at the customer, or just
hold the thing out to them. Everything they asked for is handed over one by one.

| Part of the pay | How much |
| --- | --- |
| Price | `Sell` in `Content.Items`, 25% more for the item this city wants |
| Speed tip | Up to 20%, all of it within 8 s |
| Row of finished orders | 5% each, up to 25% |

A customer who waits too long (45 s) goes home, the row starts over and your reputation drops a little.

`TripState.WantedItem` is what this city pays extra for, and `NextWantedItem` what the next one wants. Both are on the
HUD, so a party can buy for the next town.

## Faces

**Every customer and robber has a Roblox dynamic head.** There are no painted faces. The face follows what they do: a
smile while they wait, a big grin when served, eyes shut when hit, shouting when they rage, wide eyes when they run, a
smirk with your goods. They blink, look where they turn, and move their mouth when they say something. Anger and fear
also tint the skin.

- **Expressions** are lists of [FaceControls](https://create.roblox.com/docs/reference/engine/classes/FaceControls) values
  in `Content.Faces`, together with which pose shows which expression.
- **Heads** are in `ReplicatedStorage.Assets.Heads`: ten heads made by Roblox, all with eyebrows, because anger needs them.
- **Who gets which head** is the `Faces` list of each look in `Content.Customers` and `Content.Robbers`.

To add a head, put its MeshPart with its FaceControls in `Assets.Heads`. Heads from the catalog have a `TextureID` that hides
the skin color: move it to the `ColorMap` of a SurfaceAppearance with `AlphaMode` Overlay. Do that a few heads at a time.
Studio uploads a texture for each, and says so in the Output when it hits Roblox's limit; set the `ColorMap` again after a
minute.

Faces further than 80 studs from the camera hold still.

## How they move

A customer or robber is one invisible anchored part on the server, with no Humanoid and no physics. A walk is written once
as attributes, and `Shared.Npc.Motion` works out the same position on every device. Clients draw the body. Thirteen walking
people cost about 0.015 ms of server time a frame.

## How to verify

1. Stock a shelf and leave the doors open: nobody comes. Press `C`: the first customer comes within a few seconds in a city.
2. Serve an order and compare the cash: price, plus the tip shown.
3. Press `C` facing a shelf, from the driver's seat, 90 studs away and while driving. The last two say why not.
4. Punch somebody: the stars drop from 3.0 to 2.4. Set `Anger.FIGHT_CHANCE` to 1 to see the fight every time.
5. Park in front of a house and open. Its people come out one after the other, and the spot gets worse after the last.

Measured with one player: first customer after 5 s and then one every 8 to 11 s at a Good spot, 21 s with 0.4 stars, and
one customer in 80 s on the open road.

## Limits

- Faces were checked in Studio, not yet in a published game.
- Not tested with two or more players.
- The shouts and grunts were chosen by their descriptions. Listen to them (`Content.Effects.Registry.Npc`: `NpcOuch`,
  `NpcAngry`, `NpcScared`).
