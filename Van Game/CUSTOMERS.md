# Customers

Who buys from the van, what they pay, and what happens when you punch them.

## At a glance

| | |
| --- | --- |
| Server | `Systems.Npc.CustomerService`, `Pedestrians` (who walks the city), `Exits` (how people come and go), `ShopService` (open or closed, the spot), `Homes` (who is home), `AngryCustomers`, `Goods` (what a player can hand over), `NpcService` (bodies), `Systems.Trip.Reputation` |
| Client | `Client.Npc.NpcView`, `NpcRig`, `Faces`, `OrderBoard`, `Speech`, `Client.UI.Hud.ShopStatus` |
| Tuning | `Content.Customers`, `Content.Pedestrians`, `Content.Shop`, `SELLING` in `Content.World`, `Content.Reputation`, `Content.Faces` |

## Two ways to sell

- **The queue.** Open the shop with goods on the shelves, and people line up. How soon and how many depends on the spot.
- **The bell.** Ring a `Door`. Somebody comes out, to the van if it is parked near. The van must be within 150 studs.

Customers stand outside and never get in.

## Hair and beards

Meshes in `ReplicatedStorage.Assets.Hair`, in the folders Short, Long, Bun, Curly and Beard. A look in `Content.Customers` names a folder (`Hair = "Long"`),
and each person gets one of its meshes in their own color. `Beard` is `true`, or the chance of one.

To add one, put a mesh without texture in a folder. Its attribute `At` is where it sits on the head, `UnderHat` (true) says it fits under a hat.

They come from these free models: Hair Pack - Males (553028519), SillySmori's Hair Pack (126787706289599), Beard Set by UndoneBuilder (1047751013),
and a moustache (1027528983).

## Clothes

Garments are models in `ReplicatedStorage.Assets.Clothes`, 26 of them. A look in `Content.Customers`, `Robbers`, `Police` or
`Streamer` names what it wears:

| Field | What |
| --- | --- |
| `Top`, `Bottom`, `Shoes` | One garment, or a list to pick from: `Top = { "Jacket", "Tee" }` |
| `Shirt`, `Pants`, `ShoeColor` | Their colors |
| `Main`, `Trim` | The top's second color, and what is under an open jacket |
| `Wear` | More garments with a color: `{ Apron = green, Tie = red }` |

**Your own garment:** add a Model whose pieces have these attributes. `Client.Npc.NpcRig` puts it on.

| Attribute | What |
| --- | --- |
| `Limb` | `Torso`, `Head`, `Arm` or `Leg`. Arms and legs are made for the right side, the left is mirrored |
| `At` | CFrame from the middle of that limb |
| `Paint` | Which color it takes: `Skin`, `Shirt`, `Pants`, `Shoes`, `Main`, `Trim`, or `Own` for the garment's |
| `Shade` | Lighter (up to 1) or darker (down to -1) |
| `Tucked` | True for a belt: hidden under a top that hangs over it |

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
| **Selling spot** | 3 s | 8 | Parked in a green box |
| Great | 7 s | 6 | In front of a house or the bulk store |
| Good | 12 s | 5 | On a city street with shops close by |
| Sketchy | 8 s | 5 | At a gas station, off the road. See [Sketchy customers](#sketchy-customers) |
| Side of the road | 17 s | 4 | Pulled over beside the main road |
| Quiet | 24 s | 3 | Far from the road and from any building |
| Bad | 45 s | 2 | **On** the asphalt of the main road, wherever that is |

A green box beats everything. After that the asphalt is always Bad, a gas station is always Sketchy, and beside the road is never worse than
"Side of the road". `ShopService.GetSpot` decides, `Content.Shop` has the numbers.

Every wait is up to 25% shorter or longer, 25% quicker for each extra player, and changes with your
[reputation](#reputation).

**Green boxes** on the ground, as big as the van, mark the selling spots. Every city has four at random places beside the
streets, at least two of them on the main road. The guide points at the nearest one. `Planner` chooses the places and
`Systems.World.SellingSpots` knows whether the van is parked in one.

`Client.World.SpotView` shows them to players:

- **On the ground**, "SELL HERE" in the box, whose edge glows.
- **Within 10 ft** of the box, counted from the van's nose or from a player on foot, a sign: "Sell here", that the most customers come
  there, and what to do. In the box it says "Stop here!" until the van has stopped.
- **When the van stops there**: walls of light, confetti, coins, fireworks, a cheer, and a sign that says to open the shop, or to fill
  the shelves first when they are empty. The same spot waits 25 seconds before it does this again. With reduced motion only a ring shows.

The distance is `SIGN_RANGE` in `Content.World.SELLING`, the sign is `StarterGui.Templates.SpotBoard`.

Everywhere else the score counts: the best building near the van, plus 30% of all the others, plus a little inside a city. Scores and ranges are
in `Content.Shop.TRAFFIC`.

- **Houses** have two or three people each, who walk over from their own door. After that the house is empty for 10
  minutes and worth little, so move on to the next one. The bell uses the same people.
- **People walking in the street** come over when they are close enough: up to 420 studs from a selling spot, 120 to 240
  elsewhere. Whoever bought something walks on, and may come back after 7 minutes.
- **On the open road** they come by car. It pulls over behind the van's line or ahead of the van, somebody gets out on the side
  away from the road and lines up. Afterwards they walk back and drive off. Without room to park, or with the van further than 95
  studs from the road, somebody comes walking instead. `VISIT_` numbers in `Content.Traffic`.

## The people of a city

A city has 26 people, 4 more for every extra player. By day 20 of them walk the sidewalks; at night 4 do. They come out
between 6 and 8 in the morning and go home between 19 and 21.

**Nobody appears or disappears where a player can see it.** People come and go out of sight (430 studs from every player,
where they are not drawn) or through a door. A flat pad that still waits for its building doesn't count as a door,
except at a house on the open road and when you ring its bell.

They jump out of the way of the van with a shout. Hitting one has consequences, see [Police](POLICE.md).

### Around the van

Customers, passers-by, robbers and police go **around a parked van**, open doors included. When the van parks across
somebody's way they look for a new one. `Systems.Npc.VanAround` works out the corners, and `NpcService.WalkTo` uses it, so
everything that walks with `WalkTo` does this by itself.

### Finding the way

`Pedestrians` makes a net of corners from the city's streets (`WorldService.GetTown`), and
everybody walks from corner to corner, turning at random.

## Reputation

What people think of the party this trip, 0 to 5 stars, starting at 3. It is `TripState.Reputation`, 0 to 100.

| What | Stars |
| --- | --- |
| An order finished | +0.1 |
| Somebody waited too long and left | −0.1 |
| Somebody punched | −0.6 |
| Somebody shot, or hit with a bat | −0.75 |
| Each customer who saw it and ran | −0.05 |

At 0 stars the wait between customers is 2.2 times as long and tips are 60% lower. At 5 stars the wait is 30% shorter and
tips are 40% higher.

## Punching a customer

With empty hands, look right at a customer and click. The key list says **Punch** and their name. They turn red, steam and
stamp their feet, and then one of two things happens:

- **They fight** (55%). They come after you with their fists, 9 damage a blow. After two hits or 9 seconds they go to the
  van, take up to three things (at most 12% of the stock, or one thing worth $12) and run. With the doors shut or the
  shelves empty they take up to $20. **Hit a thief and everything drops.** Three more punches and a fighter gives up.
- **They run** and shout.

Their order is gone, the row of orders starts over, and everybody else in line may run too (40% each). The rest keep their
distance for a moment.

In a city **somebody calls the [police](POLICE.md)**, whatever you hit them with. A bat or a pistol costs more reputation, and
nobody fights back against those: they always run.

### Who can't be hurt

**Families, children and grandparents.** Attack one and nothing leaves your hands:

| In your hands | What happens |
| --- | --- |
| Nothing | Both fists go up in a guard |
| Bat | It goes up across your body |
| Pistol | It clicks and points down. No round is used |

A message says why: "You can't hurt families and children!" or "You can't hurt grandparents!". No police, no lost
reputation. A robber or an angry customer next to them can still be hit.

- A look in `Content.Customers` is safe when it has `Protected = "Family"` or `"Grandparent"`. **Give it to every new look
  with a child or an old face.** The messages are in `PROTECTED_TEXT`.
- The server never makes them a target (`Systems.Npc.Targets`), so a cheating client can't hurt them either. The click, the
  guard and the message are the client's (`Client.Npc.WeaponController`).

## An order

**A bubble over every customer's head shows what they want**: picture, number and name. People still waiting in line have a smaller
one without the bar of patience. Walls and the van hide the bubbles. Sizes are in `Content.Customers`, `Bubble`.

One to three kinds of goods, mostly what you really have. Take them from the shelves and press `E` at the customer, or just
hold the thing out to them. Everything they asked for that you carry is handed over at
once and **paid in the same moment**, also when it is only part of the order. If the shop closes after that, the money is already yours.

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

## Special customers

A few townspeople have a title in front of their name. In `Looks` of `Content.Customers`:

- `Title`: the word before the name, such as "Big" or "Doctor".
- `Tips`: times the normal tip. The cowboy tips 2.2 times as much, the critic only 0.6.
- `Fame`: extra reputation for a finished order. The critic brings 6, the star 4.

**Collectors** come only while there is [treasure](EXPLORING.md) on the shelves. They want that one thing and pay 1.5 times its price. `Collector` in
`Looks` says which kind they are after.

New looks go at the end of the list, because hitchhikers name them by number.

## Sketchy customers

Three in four customers at a gas station are odd ones (`SKETCHY_SHARE`). They come nowhere else.

| Who | What they do |
| --- | --- |
| Tinfoil, Bathrobe, Mister | Strange but harmless. Two of them tip well |
| Mad, Shady | Violent. They may start a fight 3 to 7 seconds after their order, and always do when they wait too long. Serve them fast |
| Zombie | Slow, arms out in front. Sometimes violent |
| Skeleton | Tips 2.5 times as much. Rarely violent |

One who snaps goes for the nearest player, hits, and runs off with goods or cash, like an angry customer. Hitting back costs no reputation.
Zombies and skeletons can be hit at any time without police or a bad name.

In `Looks` of `Content.Customers`: `Sketchy` (how often), `Violent` (0 to 1), `Undead`, `Lines`, `Skin`, `Walk`, `Pace`. The rules of a
fight are in `Snap`. The bones and rags are garments in `ReplicatedStorage.Assets.Clothes` (`Bones`, `ZombieRags`) and can be edited there.
To see one, set the workspace attribute `ForceSketchy` to the number of a look in Studio.

## Limits

- Faces were checked in Studio, not yet in a published game.
- Not tested with two or more players.
- The shouts and grunts were chosen by their descriptions. Listen to them (`Content.Effects.Registry.Npc`: `NpcOuch`,
  `NpcAngry`, `NpcScared`).
