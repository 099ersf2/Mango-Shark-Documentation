# Decor

Decorations players buy in the Catalog and place on their lot. Placed decor adds appeal, which raises what customers
will pay.

!!! info "Status"

    Current. Last verified: 2026-11-29 in Studio (ordering, the crate, unpacking, placing).

## At a glance

| Concern | Details |
| --- | --- |
| Runtime | Server: `Systems.TreeLot.DecorService` (and `Supply` for orders, `Display` for crates). Client: Catalog tab, `Client.TreeLot.Decorate` |
| Tuning | `Content.TreeLot.Decor`: items, `APPEAL_FULL` (60), `MAX_PLACED` (80) |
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

Decor only has to be on owned land, the same rule as trees: it can go on paths and overlap trees and other decor.

## Items

| Category | Items |
| --- | --- |
| Rustic | HayBale $40, WoodenCrate $60, Firewood $60, Barrel $75, Bench $120 |
| Lights | LightPole $90, LampPost $150 |
| Christmas | GiftPile $70, CandyCane $80, Snowman $160, DecoratedTree $200, WreathPost $220 |
| Fences | RailFence $35 |

Each has an `Appeal`; the lot's decor appeal is their total (`snapshot.DecorAppeal`), plus extra upgrades'
([Plot and upgrades](PLOT.md#extra-upgrades)).
