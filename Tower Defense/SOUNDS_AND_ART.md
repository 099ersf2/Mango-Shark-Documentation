# Sounds and art

The game's own music and sounds, and the SVG drawings its interface was made from. The players and moving pictures work on
the [documentation site](https://099ersf2.github.io/Mango-Shark-Documentation/); on GitHub, use the File links.

## Music

| Song | Plays | Listen | |
| --- | --- | --- | --- |
| **Between Worlds** | First in the lobby | <audio controls preload="none" src="../assets/audio/02_Between_Worlds_Lobby.ogg"></audio> | [File](assets/audio/02_Between_Worlds_Lobby.ogg) |
| **Between the Stars** | In the lobby, second: the calm one | <audio controls preload="none" src="../assets/audio/11_Between_The_Stars_Chill.ogg"></audio> | [File](assets/audio/11_Between_The_Stars_Chill.ogg) |
| **Every World At Once** | In the lobby, third: the main theme | <audio controls preload="none" src="../assets/audio/08_Every_World_At_Once_Theme.ogg"></audio> | [File](assets/audio/08_Every_World_At_Once_Theme.ogg) |
| **Rift Runners** | In a match, in turn with the next | <audio controls preload="none" src="../assets/audio/09_Rift_Runners_Battle.ogg"></audio> | [File](assets/audio/09_Rift_Runners_Battle.ogg) |
| **Glitch in the Sky** | In a match | <audio controls preload="none" src="../assets/audio/10_Glitch_In_The_Sky_Battle.ogg"></audio> | [File](assets/audio/10_Glitch_In_The_Sky_Battle.ogg) |
| **World Eater** | Boss waves, and while a boss is alive | <audio controls preload="none" src="../assets/audio/07_World_Eater_Boss.ogg"></audio> | [File](assets/audio/07_World_Eater_Boss.ogg) |
| **Rift Sealed II** | A win | <audio controls preload="none" src="../assets/audio/05_Rift_Sealed_Victory.ogg"></audio> | [File](assets/audio/05_Rift_Sealed_Victory.ogg) |
| **World Lost** | A loss | <audio controls preload="none" src="../assets/audio/06_World_Lost_Defeat.ogg"></audio> | [File](assets/audio/06_World_Lost_Defeat.ogg) |
| **Across Every Sky** | Not in the game: the first main theme | <audio controls preload="none" src="../assets/audio/01_Across_Every_Sky.ogg"></audio> | [File](assets/audio/01_Across_Every_Sky.ogg) |
| **Hold the Rift** | Not in the game: the first battle song | <audio controls preload="none" src="../assets/audio/03_Hold_The_Rift_Battle.ogg"></audio> | [File](assets/audio/03_Hold_The_Rift_Battle.ogg) |
| **Anomaly** | Not in the game: an earlier boss song | <audio controls preload="none" src="../assets/audio/04_Anomaly_Boss.ogg"></audio> | [File](assets/audio/04_Anomaly_Boss.ogg) |

The four newest songs belong together with Between Worlds: chopped synthetic voices, a gliding 808 bass, and one hero melody they
all share.

How the game picks a song: [Match](MATCH.md#music).

## Sound effects

| Sound | Plays | Listen | |
| --- | --- | --- | --- |
| **Infinite Unlock** | The [unlock cutscene](SHOP.md#unlock-cutscene) | <audio controls preload="none" src="../assets/audio/Infinite_Unlock.ogg"></audio> | [File](assets/audio/Infinite_Unlock.ogg) |
| **VIP** | Getting the [VIP pass](SHOP.md#pass-cutscenes) | <audio controls preload="none" src="../assets/audio/VIP_Unlock.ogg"></audio> | [File](assets/audio/VIP_Unlock.ogg) |
| **2X Coins** | Getting the 2X Coins pass | <audio controls preload="none" src="../assets/audio/2X_Coins_Unlock.ogg"></audio> | [File](assets/audio/2X_Coins_Unlock.ogg) |
| **2X XP** | Getting the 2X XP pass | <audio controls preload="none" src="../assets/audio/2X_XP_Unlock.ogg"></audio> | [File](assets/audio/2X_XP_Unlock.ogg) |
| **Tower Unlock** | Unlocking a normal tower | <audio controls preload="none" src="../assets/audio/Tower_Unlock.ogg"></audio> | [File](assets/audio/Tower_Unlock.ogg) |
| **Equip** | A tower locks into its slot | <audio controls preload="none" src="../assets/audio/Equip.ogg"></audio> | [File](assets/audio/Equip.ogg) |
| **Buy Coins** | The [pack animation](SHOP.md#pack-animation) of Coins | <audio controls preload="none" src="../assets/audio/Buy_Coins.ogg"></audio> | [File](assets/audio/Buy_Coins.ogg) |
| **Buy Shards** | The pack animation of Shards | <audio controls preload="none" src="../assets/audio/Buy_Shards.ogg"></audio> | [File](assets/audio/Buy_Shards.ogg) |
| **Skill** | Buying a skill level | <audio controls preload="none" src="../assets/audio/Skill.ogg"></audio> | [File](assets/audio/Skill.ogg) |
| **Skill Max** | Buying a skill's last level | <audio controls preload="none" src="../assets/audio/Skill_Max.ogg"></audio> | [File](assets/audio/Skill_Max.ogg) |
| **Upgrade** | Upgrading a tower in a match, a little higher at levels 3 and 4 | <audio controls preload="none" src="../assets/audio/Upgrade.ogg"></audio> | [File](assets/audio/Upgrade.ogg) |
| **Upgrade Max** | A tower's last level | <audio controls preload="none" src="../assets/audio/Upgrade_Max.ogg"></audio> | [File](assets/audio/Upgrade_Max.ogg) |
| **Infinite Place** | Placing an Infinite tower, instead of the normal thump (`TDInfinitePlace`) | <audio controls preload="none" src="../assets/audio/Infinite_Place.ogg"></audio> | [File](assets/audio/Infinite_Place.ogg) |
| **Infinite Sell** | Selling an Infinite tower (`TDInfiniteSell`); normal towers have no sell sound | <audio controls preload="none" src="../assets/audio/Infinite_Sell.ogg"></audio> | [File](assets/audio/Infinite_Sell.ogg) |
| **Firework** | Four of them are inside Infinite Unlock | <audio controls preload="none" src="../assets/audio/Firework.ogg"></audio> | [File](assets/audio/Firework.ogg) |

### Interface sounds

Played by `Client.Core.UIFeel` on every button and menu. Their ids and volumes are in `Content.Effects.Registry`; the tower
upgrade sounds are in its child `TowerDefense`.

| Sound | Plays | Listen | |
| --- | --- | --- | --- |
| **Hover** | The mouse over a button | <audio controls preload="none" src="../assets/audio/UI_Hover.ogg"></audio> | [File](assets/audio/UI_Hover.ogg) |
| **Press** | A button goes down | <audio controls preload="none" src="../assets/audio/UI_Press.ogg"></audio> | [File](assets/audio/UI_Press.ogg) |
| **Open** | A menu opens | <audio controls preload="none" src="../assets/audio/UI_Open.ogg"></audio> | [File](assets/audio/UI_Open.ogg) |
| **Close** | A menu closes | <audio controls preload="none" src="../assets/audio/UI_Close.ogg"></audio> | [File](assets/audio/UI_Close.ogg) |
| **Confirm** | Something went through | <audio controls preload="none" src="../assets/audio/UI_Confirm.ogg"></audio> | [File](assets/audio/UI_Confirm.ogg) |
| **Error** | Refused | <audio controls preload="none" src="../assets/audio/UI_Error.ogg"></audio> | [File](assets/audio/UI_Error.ogg) |
| **Tick** | Countdowns, and Coins or Shards landing | <audio controls preload="none" src="../assets/audio/UI_Tick.ogg"></audio> | [File](assets/audio/UI_Tick.ogg) |
| **Notify** | Something arrived | <audio controls preload="none" src="../assets/audio/UI_Notify.ogg"></audio> | [File](assets/audio/UI_Notify.ogg) |

### Enemy deaths

Each enemy has its own sound. The server sends which enemy died (`UnreliablePackets.TDDeath`) and
`Client.TowerDefense.Visuals` picks the sound from its `DEATHS` table, with a small random pitch change. The same sound can't
repeat within 0.06 seconds. Ids and volumes are in `Content.Effects.Registry.TowerDefense`. An enemy missing from
`DEATHS` uses the Runner's sounds.

| Sound | Dies | Listen | |
| --- | --- | --- | --- |
| **Runner** | Runner, one of three at random | <audio controls preload="none" src="../assets/audio/Death_Slime_1.ogg"></audio> | [File](assets/audio/Death_Slime_1.ogg) |
| **Runner 2** | Runner | <audio controls preload="none" src="../assets/audio/Death_Slime_2.ogg"></audio> | [File](assets/audio/Death_Slime_2.ogg) |
| **Runner 3** | Runner | <audio controls preload="none" src="../assets/audio/Death_Slime_3.ogg"></audio> | [File](assets/audio/Death_Slime_3.ogg) |
| **Small** | Speedy and Mini, one of two at random | <audio controls preload="none" src="../assets/audio/Death_Tiny_1.ogg"></audio> | [File](assets/audio/Death_Tiny_1.ogg) |
| **Small 2** | Speedy and Mini | <audio controls preload="none" src="../assets/audio/Death_Tiny_2.ogg"></audio> | [File](assets/audio/Death_Tiny_2.ogg) |
| **Heavy** | Tank and Troll | <audio controls preload="none" src="../assets/audio/Death_Heavy.ogg"></audio> | [File](assets/audio/Death_Heavy.ogg) |
| **Glitch** | Glitch | <audio controls preload="none" src="../assets/audio/Death_Glitch.ogg"></audio> | [File](assets/audio/Death_Glitch.ogg) |
| **Medic** | Medic | <audio controls preload="none" src="../assets/audio/Death_Medic.ogg"></audio> | [File](assets/audio/Death_Medic.ogg) |
| **Splitter** | Splitter | <audio controls preload="none" src="../assets/audio/Death_Splitter.ogg"></audio> | [File](assets/audio/Death_Splitter.ogg) |
| **Guard** | Guard | <audio controls preload="none" src="../assets/audio/Death_Guard.ogg"></audio> | [File](assets/audio/Death_Guard.ogg) |
| **Berserker** | Berserker | <audio controls preload="none" src="../assets/audio/Death_Berserker.ogg"></audio> | [File](assets/audio/Death_Berserker.ogg) |
| **Summoner** | Summoner | <audio controls preload="none" src="../assets/audio/Death_Summoner.ogg"></audio> | [File](assets/audio/Death_Summoner.ogg) |
| **Warlord** | Warlord, heard across the map | <audio controls preload="none" src="../assets/audio/Death_Warlord.ogg"></audio> | [File](assets/audio/Death_Warlord.ogg) |
| **Broodmother** | Broodmother, heard across the map | <audio controls preload="none" src="../assets/audio/Death_Broodmother.ogg"></audio> | [File](assets/audio/Death_Broodmother.ogg) |
| **Overlord** | Overlord, heard across the map | <audio controls preload="none" src="../assets/audio/Death_Overlord.ogg"></audio> | [File](assets/audio/Death_Overlord.ogg) |

Everything is made by code in the owner's `Tower Defense/Music/source/` folder: `ost.py`, `ost2.py`, `lobby.py`, `rift.py`, `rift2.py`, `rift3.py`, `sfx.py`,
`firework.py`, `vip.py`, `passes.py`, `shop.py`, `upgrade.py`, `skill.py`, `ui.py`, `ui4.py`, `deaths.py` and `glitch2.py`.

## Shop and inventory

The approved drawings. Prices and pass names in them are from before the shop was built; the real ones are in
[Shop](SHOP.md).

### Infinite cards

![Infinite cards](assets/svg/mockups/0-infinite-cards-animated.svg){ loading=lazy }

### Inventory, Infinite towers

![Inventory, Infinite towers](assets/svg/mockups/1-inventory-infinite.svg){ loading=lazy }

### Inventory, filters

![Inventory, filters](assets/svg/mockups/2-inventory-filter.svg){ loading=lazy }

### Shop, featured

![Shop, featured](assets/svg/mockups/3-shop-featured.svg){ loading=lazy }

### Shop, Infinite towers

![Shop, Infinite towers](assets/svg/mockups/4-shop-infinite.svg){ loading=lazy }

### Shop, Coins

![Shop, Coins](assets/svg/mockups/5-shop-coins.svg){ loading=lazy }

### Preview of a tower

![Preview of a tower](assets/svg/mockups/6-preview-tower.svg){ loading=lazy }

### Preview of an Infinite tower

![Preview of an Infinite tower](assets/svg/mockups/7-preview-infinite.svg){ loading=lazy }

### Preview of a pass

![Preview of a pass](assets/svg/mockups/8-preview-pass.svg){ loading=lazy }

### Icons

![Icons](assets/svg/mockups/9-icons.svg){ loading=lazy }

## Skill tree

### At the start

![Skill tree: at the start](assets/svg/skill-tree/1-start.svg){ loading=lazy }

### Halfway

![Skill tree: halfway](assets/svg/skill-tree/2-middle.svg){ loading=lazy }

### Everything bought

![Skill tree: everything bought](assets/svg/skill-tree/3-full.svg){ loading=lazy }

### Its pieces

![Skill tree: its pieces](assets/svg/skill-tree/4-pieces.svg){ loading=lazy }

## Interface pieces

The dark background is only here, so white and see-through pieces can be seen.

### Tower cards

| | | | |
| --- | --- | --- | --- |
| ![card-DJ](assets/svg/interface/card-DJ.svg){ loading=lazy }<br>`card-DJ` | ![card-Farm](assets/svg/interface/card-Farm.svg){ loading=lazy }<br>`card-Farm` | ![card-MilitaryBase](assets/svg/interface/card-MilitaryBase.svg){ loading=lazy }<br>`card-MilitaryBase` | ![card-Minigunner](assets/svg/interface/card-Minigunner.svg){ loading=lazy }<br>`card-Minigunner` |
| ![card-Mortar](assets/svg/interface/card-Mortar.svg){ loading=lazy }<br>`card-Mortar` | ![card-Pyromancer](assets/svg/interface/card-Pyromancer.svg){ loading=lazy }<br>`card-Pyromancer` | ![card-Sniper](assets/svg/interface/card-Sniper.svg){ loading=lazy }<br>`card-Sniper` | ![card-Snowballer](assets/svg/interface/card-Snowballer.svg){ loading=lazy }<br>`card-Snowballer` |

### Match interface

| | | | |
| --- | --- | --- | --- |
| ![bar](assets/svg/interface/bar.svg){ loading=lazy }<br>`bar` | ![breach](assets/svg/interface/breach.svg){ loading=lazy }<br>`breach` | ![button](assets/svg/interface/button.svg){ loading=lazy }<br>`button` | ![chip](assets/svg/interface/chip.svg){ loading=lazy }<br>`chip` |
| ![close](assets/svg/interface/close.svg){ loading=lazy }<br>`close` | ![coin](assets/svg/interface/coin.svg){ loading=lazy }<br>`coin` | ![core](assets/svg/interface/core.svg){ loading=lazy }<br>`core` | ![damage](assets/svg/interface/damage.svg){ loading=lazy }<br>`damage` |
| ![glow](assets/svg/interface/glow.svg){ loading=lazy }<br>`glow` | ![key](assets/svg/interface/key.svg){ loading=lazy }<br>`key` | ![orbit](assets/svg/interface/orbit.svg){ loading=lazy }<br>`orbit` | ![panel](assets/svg/interface/panel.svg){ loading=lazy }<br>`panel` |
| ![place](assets/svg/interface/place.svg){ loading=lazy }<br>`place` | ![plate](assets/svg/interface/plate.svg){ loading=lazy }<br>`plate` | ![portal](assets/svg/interface/portal.svg){ loading=lazy }<br>`portal` | ![range](assets/svg/interface/range.svg){ loading=lazy }<br>`range` |
| ![rate](assets/svg/interface/rate.svg){ loading=lazy }<br>`rate` | ![results](assets/svg/interface/results.svg){ loading=lazy }<br>`results` | ![skull](assets/svg/interface/skull.svg){ loading=lazy }<br>`skull` | ![speed](assets/svg/interface/speed.svg){ loading=lazy }<br>`speed` |
| ![splash](assets/svg/interface/splash.svg){ loading=lazy }<br>`splash` | ![star](assets/svg/interface/star.svg){ loading=lazy }<br>`star` | ![stars](assets/svg/interface/stars.svg){ loading=lazy }<br>`stars` | ![tower](assets/svg/interface/tower.svg){ loading=lazy }<br>`tower` |
| ![unit](assets/svg/interface/unit.svg){ loading=lazy }<br>`unit` | | | |

### Shop picture sheets

The game cuts these into pieces (`Content.TowerDefense.ShopArt`).

| | |
| --- | --- |
| ![backs](assets/svg/game/backs.svg){ loading=lazy }<br>`backs` | ![fx](assets/svg/game/fx.svg){ loading=lazy }<br>`fx` |
| ![kit](assets/svg/game/kit.svg){ loading=lazy }<br>`kit` | ![live](assets/svg/game/live.svg){ loading=lazy }<br>`live` |
| ![logos](assets/svg/game/logos.svg){ loading=lazy }<br>`logos` | ![passes](assets/svg/game/passes.svg){ loading=lazy }<br>`passes` |
| ![shine](assets/svg/game/shine.svg){ loading=lazy }<br>`shine` | |

### Skill tree sheets

| | | |
| --- | --- | --- |
| ![piece-chip](assets/svg/skill-tree/piece-chip.svg){ loading=lazy }<br>`piece-chip` | ![piece-icons](assets/svg/skill-tree/piece-icons.svg){ loading=lazy }<br>`piece-icons` | ![piece-iconsmax](assets/svg/skill-tree/piece-iconsmax.svg){ loading=lazy }<br>`piece-iconsmax` |
| ![piece-infinity](assets/svg/skill-tree/piece-infinity.svg){ loading=lazy }<br>`piece-infinity` | ![piece-kit](assets/svg/skill-tree/piece-kit.svg){ loading=lazy }<br>`piece-kit` | ![piece-panel](assets/svg/skill-tree/piece-panel.svg){ loading=lazy }<br>`piece-panel` |
| ![piece-space](assets/svg/skill-tree/piece-space.svg){ loading=lazy }<br>`piece-space` | | |

## Updating this page

The files here are copies, in `Tower Defense/assets/`. The SVGs are lighter than the originals: unused fonts are removed and the
pictures inside are compressed. Never upload these copies to Roblox; use the owner's originals in `Tower Defense/Images/` and
`Tower Defense/UI Mockups/`.
