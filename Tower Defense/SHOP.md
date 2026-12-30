# Shop, inventory and Infinite towers

!!! info "Status"

    Built 2026-12-29. Buying with Coins, unlocking with shards, equipping, saving a loadout, all six Infinite powers and
    shards after a loss were checked solo in Studio. No Robux item exists on Roblox yet, so all of them show SOON.

The lobby's SHOP and TOWERS buttons open one full-screen menu. The shop previews whatever is pressed; the inventory picks
the towers to bring. Some towers have an **Infinite** version, unlocked with Infinite Shards.

## At a glance

| | |
| --- | --- |
| What is sold, tower prices, shard rewards | `ReplicatedStorage.Content.TowerDefense.Shop` |
| Pictures | `ReplicatedStorage.Content.TowerDefense.ShopArt` |
| Saved | `data.Shop`: `Shards`, `Owned`, `Set1` to `Set3`, `Started` (`Shared.ShopData`) |
| Server | `Systems.TowerDefense.ShopService`; packets `Packets.Lobby.UnlockTower` and `SaveSet` |
| Screen | `ReplicatedFirst.UILoader.Store`, templates `Assets.UI.Templates.Store…` and `InfiniteCard` |
| Client | `Client.Lobby.Store` (opens, sizes, wallet), `StoreShop`, `StoreInventory`, `StoreCards`, `LiveFrame` (the light around Infinite cards) |

## Getting towers

| Tower | How |
| --- | --- |
| Scout, Pyromancer, Snowballer, Mortar, Farm | Free |
| Sniper, DJ Booth, Military Base | 500, 1,000 and 1,500 Coins |
| Minigunner | Free from player level 10, or Robux before that |
| Infinite Snowballer, Pyromancer, Minigunner | 150, 300 and 500 Infinite Shards |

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

**The characters are placeholders.** The owner wants cooler ones. For a new character, upload a square picture with a clear
background and change `ShopArt.Infinite.<Tower>.Hero`. For a new model, change `ModelFolder` and each level's
`Model` in the tower module.

## Robux items

Listed in `Shop.ITEMS`. While `Id` is 0 the shop shows SOON and Scribe never hears of the item. To sell one, create it on
Roblox and put its number in `Id`. Buttons show the price Roblox gives, not `Robux`. Never rename a `Key`.

Passes: VIP (+25% Coins and XP, gold chat name), 2X Coins, 2X XP. `ShopService.Boost` multiplies what a match pays.

## Add things

- **A tower category:** set `Category` in the tower module (Classic, Anime, Superhero, Arcade). Empty categories say COMING SOON.
- **An Infinite version:** copy an Infinite module, add its line to `ShopArt.Infinite`, and its background and logo to the sheets
  drawn by `UI Mockups/inventory-shop/export.py`; the moving light by `export_live.py`,
  the shard shine and the featured border by `export_shine.py`, the pass icons by `3d/passes.py` and `3d/passes_text.py`.
- **The layout** is in design pixels, 1080 high; `Root.Unit` scales it. Never name a label `Name`: code can't reach it.
