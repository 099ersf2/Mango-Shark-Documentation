# Shop, inventory and Infinite towers

!!! info "Status"

    Built 2026-12-29. Buying with Coins, unlocking with shards, equipping, saving a loadout, all six Infinite powers and
    shards after a loss were checked solo in Studio. The Robux items were created 2026-12-30: grants,
    prices and the purchase prompt were checked in Studio, but nobody has completed a purchase yet.

The lobby's SHOP and TOWERS buttons open one full-screen menu. The shop previews whatever is pressed; the inventory picks
the towers to bring. Some towers have an **Infinite** version, unlocked with Infinite Shards.

**BACK** is a large pink button at the top left, in the same place in the shop's preview and the profile's CUSTOMIZE page. X closes
the whole menu.

The shop is one long list. Its tabs are Featured, Infinite, Shards, Passes, Towers and Coins; Towers covers every category (`Tab` in
`StoreShop`'s `SECTIONS`).

### Buying

A tower can be bought in the shop's preview and in the inventory, with the same button: `Client.Lobby.StorePrice` decides what it says and
does. The green price on a pack or pass and UNLOCK on an Infinite card work without opening the preview.

| The player | The button says | A press |
| --- | --- | --- |
| Can pay with Coins | The price | Buys it |
| Has too few Coins | The price, gray | Says how many are missing |
| Has too low a best wave | The price and the wave, gray | Says which wave they reached |
| Can unlock an Infinite | UNLOCK | Asks first, then unlocks it |
| Has too few Shards | GET 350 MORE | Opens the Shards packs |
| Lacks the normal tower first | NEEDS GALAXOR | Shows that tower |

`Client.Lobby.StoreConfirm` asks before Shards are spent (`Root.Confirm` of the menu): what they have, the cost and what is left. It is called in
`ctx.Unlock` of `Client.Lobby.Store`, so nothing can skip it.

**On a phone** (a menu under 520 px tall) the inventory has its own layout, in `StoreInventory`: three columns, tabs that swipe
sideways, and a right side placed by `arrangeDetail` with the skins beside the tower. Buttons there aim for 44 px.

## At a glance

| | |
| --- | --- |
| What is sold, tower prices, shard rewards | `ReplicatedStorage.Content.TowerDefense.Shop` |
| Pictures | `ReplicatedStorage.Content.TowerDefense.ShopArt` |
| Saved | `data.Shop`: `Shards`, `Owned`, `Set1` to `Set3`, `Started`, `SeenPasses`, `Unclaimed` (`Shared.ShopData`) |
| Server | `Systems.TowerDefense.ShopService`; packets `Packets.Lobby.UnlockTower`, `SaveSet`, `SeenPass` and `SeenPack` |
| Screen | `ReplicatedFirst.UILoader.Store`, templates `Assets.UI.Templates.Store…` and `InfiniteCard` |
| Client | `Client.Lobby.Store` (opens, sizes, wallet), `StoreShop`, `StoreInventory`, `StoreCards`, `StorePrice` (the buy button), `StoreConfirm` (asks before spending Shards), `LiveFrame` (the light around Infinite cards) |

## Getting towers

| Tower | How |
| --- | --- |
| Scout, Pyromancer, Snowballer, Mortar, Farm | Free |
| Sniper, DJ Booth, Military Base | 500, 1,000 and 1,500 Coins |
| Minigunner | Free from player level 10, or Robux before that |
| Infinite Snowballer, Pyromancer, Minigunner | 150, 300 and 500 Infinite Shards |
| Sunkeeper, Moon Reaper | [Daily rewards](DAILY.md) only, days 7 and 28. They are never sold (`Daily` in `Shop.TOWERS`) |

Players keep the towers they had equipped before towers were sold (`Started`). `LoadoutService` refuses a tower the
player doesn't own.

## Infinite Shards

One kind for every Infinite tower. A match pays 3 for each boss beaten and 10 for a win, times the mode's Coins
multiplier (`BOSS_SHARDS`, `WIN_SHARDS`). Shards are also sold for Robux.

## Infinite towers

A tower module of its own (`Towers.InfinitePyromancer`…) with these extra fields:

| Field | Does |
| --- | --- |
| `Infinite` | `Of` (the normal tower), `Shards`, and `Perks`, the two powers its card shows |
| `Kind` | The tower whose shots, muzzle and motion it uses |
| `EndlessBurn` | Its burns last until the enemy is beaten |
| `IgnoreShield` | Its hits skip shields |
| `IceBlast` | An enemy it froze, beaten while frozen, damages the ones around it |

| Tower | Ability | Passive |
| --- | --- | --- |
| Pyromancer | Supernova: burns every enemy on the map | Endless Fire |
| Minigunner | Bullet Storm: hits every enemy in range | Shredder |
| Snowballer | Time Freeze: stops every enemy, bosses for half as long | Ice Blast |

The inventory lists Infinite towers last. A locked one is wrapped in chains (`InfiniteCard.Chains`, drawn by
`UI Mockups/inventory-shop/chains/build.py`): the glow pulses and the padlock sways.

### Models and effects

Pyromancer, Minigunner and Snowballer have their own models since 2026-12-30: galaxy hoods, the classic Roblox face, and wings, a
star, black hole or ice planet, and effects that grow with each of the five levels. They are
`Assets.Towers.Infinite<Tower>.Infinite<Tower>Lvl1` to `Lvl5`, made in Blender by `Models/infinites` (its README has the steps).

| In a level's model | Is |
| --- | --- |
| Attribute `Cosmic` on the model | It brings its own effects. `InfiniteVfx`, `Models.Infinite` and the symbol and crystals on cards skip it (`Models.Cosmic(def)`) |
| Attributes `Top`, `Muzzle` on the model | How high buff icons hang, and where shots leave it. With a `Barrel2` the two guns take turns |
| A part with the attribute `Pivot` | `Visuals.Motion` turns it around that point: `Side` makes it a wing that flaps, `Axis` and `Spin` make it spin |
| Anything named `Fx…` | Effects: `FxSwirl`, `FxWave`, `FxFlames`, `FxBolts`, `FxHalo`, `FxComet1`…, `FxRocks`, `FxRiftSwirl` and `FxBeam` (level 5) |

Effects are ordinary emitters, trails and beams inside the models, so change them there in Studio. Keep `LightEmission` and
`Brightness` low: in daylight, bloom turns brighter ones white. Pictures on cards and in the inventory are drawn from the level 5
model without its `Fx…` parts. They are framed by the character, not the wings, so it is as big as on a normal tower's picture, and the wings
reach over the edge (`COSMIC_FIT` and `COSMIC_OVER` in `Build`; `Lift` in the tower's `Portrait` moves it up or down). `Flames` in the tower module sets the Pyromancer's three flame colors. Reduced Motion stops the wings and
rings. On the cards and the featured banner the wings beat and the orbs and rings turn as in a match: `Build.InfiniteArt` returns the function that
moves them, and both use `Motion.Turned`. Pictures elsewhere, such as the hotbar, stand still. A new skin for one of these needs a `SurfaceAppearance` color map, since `Models.Paint` only changes `TextureID`.

### The Anime Infinites

Infinite Galaxor, Glint and Lagoro (`OPVoidcaster`, `OPCometRanger`, `OPTidebreaker`) got their own models on 2026-12-30:
`Assets.Towers.InfiniteGalaxor`, `InfiniteGlint` and `InfiniteLagoro`, five levels each, made by `Models/anime-infinites` (its README has the
steps). They are the [Anime characters](TOWERS.md#anime-models) in cosmic clothes and work like the models above. Their old looks are still
`GojoLvl6`, `GokuLvl6` and `LuffyLvl6`.

| Tower | Theme | Its own effects |
| --- | --- | --- |
| Galaxor | Galaxy: crystal wings, a galaxy over his head | Comets, a galaxy that opens behind him at level 5, stars and nebula from the wings |
| Glint | Gray hair and a blue and purple aura for wings. No rocks or comets | Burning wings, flames of aura from the ground, `FxFlames` |
| Lagoro | Clouds and a moon, not water. His fist is bigger at level 5 | Mist, `FxMist`, gold bolts, also in the wings |

Each card has its own background, border and character: `Back`, `Border`, `Hero` and `Icon` in `ShopArt.Named`. A card with a `Border` skips
the shared frame, rays and comets. `Border` and `Hero` share one canvas, `ShopArt.CANVAS` times the card, so both reach over its edge. The
card sits on a lower `ZIndex`, so its border never covers the button of the card above. `Icon` is the picture everywhere else,
instead of a 3D view.

`Wide` is the picture that fills the screen behind the tower in the shop and inventory, as the first three Infinites have
(`UI Mockups/anime-infinites/backs_wide.py`). `ShopArt.WideOf` gives it for any tower, `ShopArt.WideTint` how much it is darkened. The
screen shows only about x 12 to 77% and y 17 to 82% of it, less height on wide screens, so keep what matters in there.

The cards move piece by piece (`Client.Lobby.LiveArt`). The border and the character are cut into layers in
`Assets.UI.Templates.InfiniteLive.<tower id>`, and each layer's attributes say how it moves (`Move`: `Flap`, `Spin`, `Bolt`, `Flame` and more),
so a new card needs no code. Leave at least 16 empty pixels around every piece on a sheet: with less, a small card shows its neighbours as thin
flickering lines. `Border` and `Hero` in `ShopArt.Named` are now only the still pictures for a card without layers. Only cards on
screen move, a locked card dims the character but not the border, and Reduced Motion holds everything still.

Glint's wings in a match are flat parts with a loop of nine flame pictures: `Texture`s with the attribute `Flame`, played by
`Visuals.Motion`. Every sheet has a mirrored copy, because a `Texture` can't be flipped. `Beat` on a wing makes it beat wider and `Lag` later; all six Infinites have `Beat` 1.7.

## Unlock cutscene

Unlocking any of the six Infinite towers plays `Client.Lobby.InfiniteUnlock` over the menu, with the tower's own card, colors and `Wide`
picture. The two boxes under the card come from `Cards.PerksOf`: an Infinite's powers, or its DPS and range at the last level for the
Anime ones, which have none. It follows the position of the sound
`Assets.Sounds.InfiniteUnlock`, and the times are at the top of the module. A new sound needs new times. The stage itself
(sound, SKIP, confetti, fireworks, titles) is `Client.Lobby.Cutscene`, shared with the [pass cutscenes](#pass-cutscenes).

| Seconds | On screen |
| --- | --- |
| 0 to 5.2 | The normal tower spins as a dark shape. A shard lands on the hum's pulses and fills it from the feet up |
| 5.2 | Everything stops, and the tower is pure light |
| 5.45 | Blast: the Infinite card spins in, with confetti from both corners |
| 6.07, 6.38, 6.69 | Three brass notes: its two powers, then UNLOCKED! |
| 6.70, 7.30, 7.95, 8.45 | Fireworks, on the side where each is heard |

SKIP jumps to the blast. CONTINUE appears at 7.2 seconds. The lobby song is silent meanwhile (`Music.Hush`). With Roblox's
reduced motion setting there is no shake, a weaker flash and a slower spin.

To watch it in Studio without paying, start the lobby and set the Workspace attribute `TestUnlock` to
`InfinitePyromancer`, `InfiniteMinigunner` or `InfiniteSnowballer`.

## Pass cutscenes

Every pass has a cutscene with confetti and fireworks (`Client.Lobby.PassUnlock`), in time with its own sound:

| Pass | On screen | Sound in `Assets.Sounds` |
| --- | --- | --- |
| VIP | Two vault doors open on golden light. The crown lights up under the player's name in gold, and each of the three fireworks brings a perk | `VipUnlock` |
| 2X Coins | One coin drops, splits in two, and it rains coins. Two fireworks | `DoubleCoinsUnlock` |
| 2X XP | Energy streaks into the badge until a beam shoots up. Two fireworks | `DoubleXPUnlock` |

It plays in the lobby for any pass the player owns and has not seen it for, however they got it: bought in the shop, bought
on the Roblox site, or given while they were away. Several wait for each other.

1. `ShopService` watches all three passes with Scribe's `ObserveOwned`, and lists the unseen ones in the player's
   attribute `NewPasses`. Trials don't count.
2. The list is first set 2 seconds after `Player.Presence` becomes `Connected`, so nothing plays behind the loading screen or a
   pre-roll ad.
3. `Client.Lobby.Store` plays them, but not while the player stands on a party pad. When the pass appears on screen it sends
   `SeenPass`, and the server adds the pass to `data.Shop.SeenPasses`. Leaving earlier means seeing it next time.

Players who owned a pass before this was added see its cutscene once, on their next visit. To watch one in Studio, set the
Workspace attribute `TestUnlock` to `VIP`, `DoubleCoins` or `DoubleXP` in the lobby. To test the ad, turn on **Show Preroll
Ad** in the Player Emulator before playing.

## Pack animation

Bought Coins and Shards arrive with an animation (`Client.Lobby.PackClaim`): the bundle pops in and bursts, 30 coins or shards
fly in arcs into the counter, and the counter counts up in one second. With the shop open they fly to its own counter,
otherwise to one at the top of the screen. The Starter Pack's Coins use it too.

- **Bought in this visit:** it plays by itself once Roblox's purchase window is closed.
- **Bought on the Roblox site, given, or missed:** the bundle waits for the player to press CLAIM, then shows the amount.
- Packs are never added together: each has its own claim, in the order they were bought.

The Coins or Shards are paid the moment they are bought; claiming only shows them. The grant adds the pack's `Key` to
`data.Shop.Unclaimed`, the shop's counters leave those amounts out, and `SeenPack` takes the pack off the list at the burst.
It waits for the loading screen, a pre-roll ad, cutscenes and party pads. Passes play first.

To watch it in Studio, set the Workspace attribute `TestUnlock` in the lobby to a pack's `Key`: `Shards400` asks to claim it,
`Shards400 now` doesn't.

## Robux items

Listed in `Shop.ITEMS`. While `Id` is 0 the shop shows SOON and Scribe never hears of the item. To sell one, create it on
Roblox and put its number in `Id`. Buttons show the price Roblox gives, not `Robux`. Never rename a `Key`.

| Item | Robux | Id |
| --- | --- | --- |
| 50, 150, 400, 1,000 shards | 99, 249, 599, 1,299 | 3756007953, 3756007981, 3756007996, 3756008014 |
| 500, 1,500, 4,000, 10,000 Coins | 59, 149, 349, 799 | 3756008041, 3756008063, 3756008078, 3756008107 |
| Starter Pack (Sniper and 1,000 Coins, once) | 17 | 3756007684 |
| Minigunner | 399 | 3756008131 |
| VIP, 2X Coins, 2X XP (passes) | 299, 249, 199 | 2135406723, 2135428676, 2135179239 |

A Coin pack stays cheaper than the shard pack of the same size step. A pack's Tag is how much more it gives per Robux than
the smallest one: change it with the price. Icons are built by `Tower Defense/Icons/robux/build.py`.

Passes: VIP (+25% Coins and XP, gold chat name), 2X Coins, 2X XP. `ShopService.Boost` multiplies what a match pays. A
[daily boost](DAILY.md#the-rewards) adds to the pass: 3X together, not 4X.

## Add things

- **A tower category:** set `Category` in the tower module (Classic, Anime, Superhero, Arcade). Empty categories say COMING SOON.
- **An Infinite version:** copy an Infinite module, add its line to `ShopArt.Infinite`, and its background and logo to the sheets
  drawn by `UI Mockups/inventory-shop/export.py`; the moving light by `export_live.py`,
  the shard shine and the featured border by `export_shine.py`, the pass icons by `3d/passes.py` and `3d/passes_text.py`.
- **The layout** is in design pixels, 1080 high; `Root.Unit` scales it. Never name a label `Name`: code can't reach it.
