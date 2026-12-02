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

### Where decor can go

Decor has to be on owned land, and it **can't overlap anything standing on the plot**: trees, the house, fences
and posts, storage bays, the campfire, the bus stop or other decor. Floors are fine: land, paths, snow, parking lines.

- **While aiming:** the see-through copy turns **red** where it doesn't fit. PLACE then says what's in the way
  ("That would overlap the fence. Find a clear spot.") and doesn't place it.
- **On the server:** `DecorService` checks the same spot again, with the position and turn it will save, and
  refuses it with the same message.
- **How it's checked** (`Shared.TreeLot.DecorFit.Blocked`): a box query of the decoration's bounding box, only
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
