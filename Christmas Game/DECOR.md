# Decor

Decorations players buy in the Catalog and place on their lot. Placed decor adds appeal, which raises what customers
will pay.

!!! info "Status"

    Current. Last verified: 2026-11-29 in Studio (ordering, the crate, unpacking, placing).

## At a glance

| Concern | Details |
| --- | --- |
| Runtime | Server: `Systems.TreeLot.DecorService` (and `Supply` for orders, `Display` for crates). Client: Catalog tab, `Client.TreeLot.Decorate` |
| Tuning | `Content.TreeLot.Decor`: items, `APPEAL_FULL` (60), `MAX_PLACED` (80), `ABILITIES` ([abilities](#abilities)) |
| Models | `ReplicatedStorage.Assets.TreeLot.Decor.<Id>` |
| Actions | `PlaceDecor { Id, X, Z, R }`, `PickUpDecor { Index }` (ordering is the supplier's `Order`) |
| Saved | `save.Decor = { Stored = { [id] = count }, Placed = { { Id, X, Z, R } } }` (positions relative to the plot) |

## Flow

1. Add items to the order in the Catalog tab; they come on the next truck as **one crate** in a bay of its own.
2. The crate's prompt "Unpack decor" moves everything into decor storage.
3. DECORATE (B, D-pad left, or the button) opens decorate mode: pick an item, a see-through copy follows the aim.

| Action | Keyboard / mouse | Gamepad |
| --- | --- | --- |
| Place | click | R2 |
| Rotate (45°) | R | Y |
| Pick up mode | X | X |
| Done | B | B |

While decorating, trees can't be picked up: their **Move tree** and **Carry to car** prompts are off on that
player's screen (`Client.TreeLot.Decorate` sets their `MaxActivationDistance` to 0 locally) until DONE.

### Where decor can go

Decor follows **the same rules as planting trees**, and on top of that it **can't overlap anything standing on
the plot**. All of it is checked by `Shared.TreeLot.DecorFit.Check`, in this order:

| Rule | Same as trees | Message |
| --- | --- | --- |
| On the lot's own land (starting land and bought expansions) | `Plot.OnLand` | Decor has to go on your own land. |
| `Land.KEEP_CLEAR` away from the HQ, the bays and the computer (the no-go boxes) | `Plot.Blocked` | Keep decor clear of the HQ, the bays and the computer. |
| Off the walkways (`Land.WALKWAY_WIDTH`; the side walk too once the side gate is open) | `Plot.Blocked` | Decor can't go on a walkway. |
| As far from a tree as a tree would be: (its radius + the tree's) × `Land.TREE_GAP` | `Display.Room` | Too close to a tree. Leave the same room a tree would need. |
| Not overlapping the house, fences and posts, bays, the campfire, the bus stop or other decor | (decor only) | That would overlap the fence. Find a clear spot. |

The land, no-go and walkway rules are checked at the decoration's middle **and the four corners of its footprint**,
so a big item can't hang over a walkway. Its radius for the tree gap is half its footprint's longer side.

- **While aiming:** the see-through copy is **green** where it fits and **red** where it doesn't, the same colors
  as the tree ghost. Each part's own color is tinted 65% toward green or red, with a faint outline of the same
  color. Textures are left off the copy so they don't hide the tint. The copy is in the workspace, not the camera,
  because a Highlight doesn't draw on a model inside the camera. PLACE on red says why (the message above) and
  doesn't place it.
- **Item chips:** 110 × 100, with the picture, name and count all inside. The list has 5 px of padding, so the
  selected chip's red outline isn't clipped.
- **On the server:** `DecorService` checks the same spot again, with the position and turn it will save, using
  `lot.BlockedInfo` and `lot.Trees`, and refuses it with the same message. The client uses the same no-go zones
  from `snapshot.Plot.Blocked` and the trees in `Runtime.Trees`.
- **How overlaps are checked** (`DecorFit.Blocked`): a box query of the decoration's bounding box, only
  inside the plot's folder.
  - The box starts `LIFT` (0.5) studs above the ground, so floors never count; every floor part is within 0.4 studs.
  - It's `SHRINK` (85%) as wide, so things that only touch are fine.
  - Invisible parts (hidden upgrades, markers) and characters don't block.
  - Models standing straight in the plot folder (the house) count as solid boxes of their visible parts, so the
    empty room inside the house is blocked too.
- **Same turn as the server:** the copy is turned relative to the plot (`DecorFit.Origin`, `DecorFit.Pivot`), the
  same way the server places it. Before, it turned by world angles, so on a plot facing the other way the placed
  item could face differently from its copy.

## Items

| Category | Items |
| --- | --- |
| Rustic | HayBale $40, WoodenCrate $60, Firewood $60, Barrel $75, Bench $120 |
| Lights | LightPole $90, LampPost $150 |
| Christmas | GiftPile $70, CandyCane $80, Snowman $160, DecoratedTree $200, WreathPost $220 |
| Fences | RailFence $35 |

Each has an `Appeal`; the lot's decor appeal is their total (`snapshot.DecorAppeal`), plus extra upgrades'
([Plot and upgrades](PLOT.md#extra-upgrades)).

## Abilities

*Added 2026-12-03.* Some decor also buffs one thing (an item's `Ability = { Kind, Amount }` in `Content.TreeLot.Decor`).
Every placed item adds its amount to its kind, up to the kind's cap (`Decor.ABILITIES`). `DecorService` keeps the
totals in `lot.DecorAbilities` (`Decor.Abilities(placed)`); `Systems.TreeLot.Customers` reads them.

| Ability | Kind | Cap | What it does | Items |
| --- | --- | --- | --- | --- |
| Generous Tippers | `Tips` | +15% | Added to the chance a customer tips at checkout | GiftPile +1.5%, CandyCane +1%, LightedEvergreen +2%, Snowman +2%, DecoratedTree +3% |
| Line Comfort | `Line` | +50% | Customers wait that much longer in the checkout line, and a slow line costs fewer Checkout stars (the wait is scored as wait ÷ (1 + bonus)) | Firewood +3%, LightPole +3%, LampPost +5%, Bench +6%, WreathPost +6% |
| Cozy Wait | `Car` | +50% | The same at their car: longer before giving up, and Delivery stars scored as time ÷ (1 + bonus) | HayBale +3%, WoodenCrate +3%, Barrel +4% |

RailFence has no ability. The [Patient Lines](CUSTOMERS.md#patience) player upgrade adds to Line Comfort.

- **Catalog:** each tile has a tooltip with its appeal and its ability (`Decor.AbilityText`).
- **Analytics → Your lot now:** Decor tip chance, Line patience (Patient Lines plus decor) and Car wait patience
  (`snapshot.DecorAbilities`, `snapshot.LineBonus`).
