# Adding content

Step-by-step recipes for the things most often added. Most are data only.

## A tree species

1. Build its models in `ReplicatedStorage.Assets.Models`: `Trees.SFirTree`, `MFirTree`, `LFirTree` and
   `TreeBundles.Fir.SFirBundle`, `MFirBundle`, `LFirBundle` (the shape name is up to you).
2. Add it to `Content.TreeLot.Trees.Species`:

```lua
{
	Id = "Fir", Name = "Fraser Fir", Rarity = "Uncommon", Hq = 2, Shape = "Fir",
	Wholesale = { Small = 26, Medium = 34, Large = 50 },
	Supply = { 10, 18 },
	Color = nil, -- keep the model's colours
	Images = { Small = "", Medium = "", Large = "" }, -- optional pictures for cards
},
```

Old saves get its fair price automatically. Never rename an `Id`.

## A land, parking or HQ level

Add an entry to `Land.Expansions`, `Land.Parking` or `Land.Hq` with the same fields as its neighbours, and build its
parts in every plot with the names it lists. Give expansions and parking tiers an `Hq`. See
[Plot and upgrades](PLOT.md#upgrades).

## An extra upgrade

One line in `Land.Extras`, then tag what it adds `ShowWhen = "<Id>"` in every plot.
See [Extra upgrades](PLOT.md#extra-upgrades).

## Something that appears or goes with an upgrade

Give it a `ShowWhen` or `HideWhen` attribute. See
[Changing the plot for upgrades](PLOT.md#changing-the-plot-for-upgrades).

## A decoration

1. Put its model in `ReplicatedStorage.Assets.TreeLot.Decor` named by its id.
2. Add `{ Id = "Reindeer", Name = "Reindeer", Category = "Christmas", Cost = 250, Appeal = 6 }` to
   `Content.TreeLot.Decor`.

## A quest kind

See [Adding a quest kind](QUESTS.md#adding-a-quest-kind).

## A customer type

Customer behaviour lives in `Systems.TreeLot.Customers`. Rich customers and families are good patterns to copy: a
chance in `Content.TreeLot.Customers`, a flag set in `spawnCustomer`, and checks where it matters (`budgetFor`,
`chooseTree`, `Checkout`). Put a character attribute on them for the card (`Client.TreeLot.CustomerTags`).

## A sound

See [Adding a sound](SOUND.md#adding-a-sound).

## A player action

Register it on the server with `LotService.Action(name, fn)` (check every argument), call it from the client with
`State.Action(name, args)`, and add it to [Packets and actions](api/packets.md).
