# Profile and leaderboards

!!! info "Status"

    Built 2026-12-30. Checked solo in Studio on PC with saving off: every page, equipping, the counts of a short match that was
    lost, the daily cards and both boards. Not tried: a won match, an endless match, a party, a phone, a gamepad, a published server.

A card at the top left of the lobby shows the picture, border and effect a player wears, their name, level and XP bar. Pressing
it opens the profile, which shows who they are: a picture with a border and an effect they collected, their level, wins,
losses, favorite towers, lifetime counts and last six matches. Two boards at the lobby's back rail rank the highest level and the
best run.

## At a glance

| | |
| --- | --- |
| What there is to collect | `ReplicatedStorage.Content.TowerDefense.Profile` |
| Its art | `ReplicatedStorage.Content.TowerDefense.ProfileArt`; sources in `Tower Defense/UI Mockups/profile` (`fx.py`, `portraits.py`, `borders3d.py`, `infinity.py`, `export.py`, `export2.py`, `export3.py`) |
| Saved | `data.Profile` (`Shared.ProfileData`); the two lists in it are read and written by `Shared.TowerDefense.ProfileText` |
| Server | `Systems.TowerDefense.ProfileService`; packet `Packets.Lobby.WearProfile` |
| Screen | `ReplicatedFirst.UILoader.Profile`, templates `ProfilePortrait`, `ProfileTile`, `ProfileRun` in `Assets.UI.Templates` |
| Card in the lobby | `UILoader.Store.Buttons.Profile`, filled by `Client.Lobby.Profile`. `Client.Lobby.Store` places it under Roblox's top bar, with SHOP, TOWERS, DAILY and SKILLS below |
| Client | `Client.Lobby.Profile` (the menu and the card), `Client.Lobby.Portrait` (picture, border and effect, moving) |
| What others see | A player's attribute `Profile` (picture, border, effect), read with `Profile.Look`. The cards of the [match enter screen](UI.md#the-match-enter-screen) use it |
| Boards | `Workspace.Lobby.Boards`, `Client.Lobby.Leaderboards`, `Leaderboards` in `Shared.Data` |

## Collecting

| | Free | VIP | Daily rewards | Playing |
| --- | --- | --- | --- | --- |
| Pictures (25) | Scout, Harvest, Snowday | Golden Gunner, Royal Sniper | Neon 3, Candy 10, Sunkeeper 15, Moon Reaper 24 | Firestarter: 1 win. Heavy: 10 wins. On Air: wave 30. Infinity symbol: Bronze wave 50, Silver 75, Gold 100, Platinum 150, Infinite 200. Blue Fire: 10K defeated. Commander: 50K defeated |
| Borders (16) | Starter, Chrome | Gold Crown | Neon 5, Cosmic 12, Frozen 17, Broken Rift 22, Diamond Crown 28 | Slimed: 1K defeated. Champion: 10 wins |
| Effects (16) | None, Stardust | Liquid Gold, Prism | Black Hole 6, Blizzard 13, Krackle 18, Rift Storm 26 | Thunder: 25 wins. Slime Flood: 5K defeated |

**Every Infinite tower brings a set**: a picture, a border and an effect with moving wings. They are there as soon as the tower is unlocked,
in whichever way, and the popup before unlocking says so.

| Tower | Its set |
| --- | --- |
| Infinite Pyromancer | Supernova |
| Infinite Minigunner | Eclipse |
| Infinite Snowballer | Absolute Zero |
| Infinite Galaxor, Glint, Lagoro | Named after the tower |

- The number behind a daily one is its day. It comes on top of that day's normal reward, and the card shows it in the corner.
- **Owning is not saved.** `Profile.Has` works it out from VIP, the rewards claimed, wins, best wave, enemies defeated and towers unlocked. So a new
  item is at once there for everyone who already earned it, and changing a requirement can also take one away.
- Only what is worn is saved. The server checks that the player has it before saving.
- Pressing one shows it on the card, also when it is locked. Pressing it again, or EQUIP, puts it on if the player has it.
- The Bronze symbol has the id `inf`, which was the only infinity picture before, so saves keep working. The Infinite one is a white
  picture; the game colors it with a moving rainbow (`Rainbow`).
- Pictures show the towers' current models. Harvest, Commander, Sunkeeper and Moon Reaper keep their old art: those models weren't remade.

To add one: an entry in `Profile.LISTS` and its art in `ProfileArt`. A day of the daily rewards can give one item at most.

## What is counted

| Count | Means |
| --- | --- |
| Kills | Enemies this player's own towers defeated |
| Bosses | Bosses the whole party defeated |
| Earned | Match cash they got. Not the starting cash, money back for a sold tower, or cash from an admin |
| Spent | Match cash for towers and upgrades |
| Losses | Matches lost. Not Endless, which can only end that way, and not a match they left |

- Counts are kept in memory and saved after every cleared wave and at the end, so leaving loses one wave at most.
- A match is one entry in the list from its first cleared wave. It says LEFT until it ends. A won match that goes on into endless
  stays one entry and becomes ENDLESS; the win still counts.
- A match an admin changed doesn't count (`steered` in `GameService`).
- Everything except wins and best wave started at zero on 2026-12-30.

New ways to give match cash: `Cash.Add(player, amount)` counts as earned, `Cash.Add(player, amount, true)` doesn't.

## The boards

Scribe keeps them; there is no DataStore code of our own. `Level` ranks XP and shows the level it makes. `BestWave` ranks the
highest wave reached in one match. Each shows ten players and, at the bottom, the player's own rank if they are in the first 50.
They refresh about once a minute. With `ScribeNoSave` on, the boards only hold the players of that test.

A player appears after joining once with this version. Changing someone's XP or best wave in the [admin panel](ADMIN.md) also
moves them on the boards. A ban doesn't take a player off them.
