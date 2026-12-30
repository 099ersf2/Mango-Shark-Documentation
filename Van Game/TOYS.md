# Toys, awards and the group photo

Silly things that make friends laugh. Nothing here hurts anybody or costs the party its trip.

## At a glance

| | |
| --- | --- |
| Server | `Systems.Fun` |
| Client | `Client.Fun`, `Client.UI.Menus.GroupPhoto` |
| Tuning | `Content.Surprises`, `Content.Toys`, `Content.Awards` |
| Packets | `Shared.Packets.Toys` |

## Mystery boxes

Open one and **something random happens to everybody near it**, after 3 seconds of shaking. $25 in stores; some lie beside the open road, and a happy
customer sometimes gives one.

Giant heads, tiny heads, moon hops, balloons, everybody swaps places, chickens, a rain of bananas, a disco van, confetti, bouncing goods, bubbles, a hat for the
van, a rain of cash, a boxing glove, a box in a box, and the rare Grand Finale. Also raining ducks, planets around your head, crowns, hearts, a snow cloud, air guitar,
and a tiny pit crew that repairs and fuels the van.

**A new surprise** is a row in `Content.Surprises`, plus a module of the same name in `Systems.Fun.Surprises` (what the server does), in
`Client.Fun.SurpriseView` (what people see), or both. What starts must always be undone by `Stop`.

To see one, set the workspace attribute `ForceSurprise` to its `Id` in Studio and open any box.

## Things to throw and light

| Thing | Price | What it does |
| --- | --- | --- |
| Cream pie | $8 | Covers a friend's screen for 2 seconds. A driver always sees the middle |
| Banana peel | $6 | Whoever steps on it slips: friends, customers, robbers, police. Not in a moving van |
| Firework | $18 | Light it and run. About one in four flies off crooked after somebody |

Hold the throw button for a stronger throw.

## Radio and horns

- **Radio**: `N`, or the button on a phone. Everybody in the van hears it and can change it. Five stations and one of nothing but kazoos.
- **Horns**: chosen under the paints. The driver's own horn sounds. Two are free, the others cost Tix.

## Awards and the photo

`TripStats` counts what everybody did. At the end each player gets one award for what they did most compared to the others: Worst Driver, Banana Victim, Alien
Food. The list is `Content.Awards`. Then the party poses in front of the van for a **group photo**.

## Limits

- Tested with one player: pies between friends, swapping places and riding in the back still have to be tried.
- The items are simple models in `Assets.Items`, there to be [improved](ITEMS.md#edit-an-item-or-its-box): `MysteryBox`, `CreamPie`, `BananaPeel`, `Firework`.
