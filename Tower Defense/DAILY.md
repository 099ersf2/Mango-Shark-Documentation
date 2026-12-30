# Daily rewards and skins

!!! info "Status"

    Built 2026-12-30. Checked solo in Studio on PC with saving off: claiming, the reveal, the pop-up, wearing a skin, the
    boost math, and both daily towers placing and upgrading in a match. Not tried: a phone, a gamepad, a published server.

One reward a day for 28 days, with a big one every seventh day. Two towers and five skins only come from here.

## At a glance

| | |
| --- | --- |
| The 28 rewards | `ReplicatedStorage.Content.TowerDefense.Daily` |
| Skins | `ReplicatedStorage.Content.TowerDefense.Skins` |
| Saved | `data.Daily`: `Day`, `Last`, `Coins`, `XP`, `Skins`, `Worn`, `Visits` (`Shared.DailyData`) |
| Server | `Systems.TowerDefense.DailyService`; packets `Packets.Lobby.ClaimDaily` and `WearSkin` |
| Screen | `ReplicatedFirst.UILoader.DailyRewards`, template `Assets.UI.Templates.DailyCard` |
| Client | `Client.Lobby.DailyRewards`; the skin picker is in `StoreInventory` |

## The rules

- A new day starts at midnight UTC for everyone.
- A missed day costs nothing: the player goes on where they stopped. After day 28 it starts over.
- A skin or tower the player already has becomes Coins (`Repeat`).
- Coins from daily rewards are not multiplied by passes.
- The menu opens by itself in the lobby when today's reward is waiting, but not in a player's first session. It waits for the
  loading screen, cutscenes and other menus. It closes by itself after the claim. Opened with the DAILY button, it stays open.

## The rewards

Some days also give a picture, border or effect for the [profile](PROFILE.md#collecting), on top of what is below.

| Week | Days 1 to 6 | Day 7 |
| --- | --- | --- |
| 1 | 100 Coins, 3X XP (1 match), 200 Coins, Neon Scout, 300 Coins, 3 shards | **Sunkeeper** |
| 2 | 150 Coins, 3X Coins (1 match), 250 Coins, 3 shards, Candy Snowballer, 400 Coins | Solid Gold Minigunner |
| 3 | 200 Coins, 3X XP (3 matches), 300 Coins, Blue Fire Pyromancer, 500 Coins, 5 shards | 10 shards and 1,000 Coins |
| 4 | 250 Coins, 3X Coins (3 matches), 400 Coins, 5 shards, Galaxy Sniper, 750 Coins | **Moon Reaper** |

A boost is used up only when a match pays out. It adds to the pass instead of multiplying it: 2X alone, 3X with the pass,
never 4X. VIP's 25% comes on top. The math is in `ShopService.Boost`.

## Skins

A skin is another palette picture for a tower, so one picture fits all its levels. The player must own the tower to use it, and
picks it under the tower in the inventory. The server checks it, saves it in `Worn` and lists it in the player attribute
`Skins`; a placed tower carries the attribute `Skin`. Blue Fire also changes the flames (`Shot`).

**Add a skin:** draw the palette with `Models/daily-towers/skins.py`, upload it, add a line to `Skins.LIST`, and give it out in
`Daily.REWARDS`. Never rename an `Id`: saves use it.

## Test it

In a Studio playtest, set the Workspace attribute `TestDaily` to a day (1 to 28) to replay its reveal. Nothing is paid.
