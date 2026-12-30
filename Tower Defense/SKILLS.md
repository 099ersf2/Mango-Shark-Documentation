# Skill tree

!!! info "Status"

    Built 2026-12-29. Buying, the locks and the numbers of most upgrades were checked solo in Studio. Parties,
    a gamepad and a real phone are not tested.

Permanent upgrades, bought in the lobby with saved Coins. The SKILLS button opens a full-screen tree of 48 hexagons in
six branches around the core.

## At a glance

| | |
| --- | --- |
| Upgrades | `ReplicatedStorage.Content.TowerDefense.Skills`: names, levels, prices, places, `Skills.State` |
| Saved | `data.Skills.<Id>` (`Shared.SkillData`) |
| Selling | `ServerScriptService.Modules.Systems.Lobby.SkillService`, packet `Packets.Lobby.UpgradeSkill` |
| Effects | `ReplicatedStorage.Modules.Shared.TowerDefense.Perks` reads them; the match services apply them |
| Screen | `Client.Lobby.SkillTree` (`PlayerGui.SkillTree`) |
| Player attributes | `Skill_<Id>`, `SkillPlacements`, `SkillsReady`; in a match `FreeTower`, `ResultCoins` |

## What shows

- An upgrade can be bought once the one before it has a level.
- A locked upgrade shows only when the one before it isn't locked too. Locked behind locked is invisible.
- The fourth upgrade of a branch is a key upgrade. Its section shows as "?" until it is bought, then four more open.

The server checks the order too, so a changed client can't skip ahead.

## The upgrades

Each branch lists its chain, then what its key upgrade opens. The number is what one level adds, times the levels.

| Branch | Chain | Key | Behind it |
| --- | --- | --- | --- |
| Firepower | Power +2% ×10, Fire Rate +2% ×10, Range +2% ×5 | Overdrive | Critical 2% chance ×5, Boss Slayer +5% ×5, Shield Break +20% ×3, Overkill |
| Economy | Start Cash +$25 ×10, Wave Bonus +5% ×10, Refund +2% ×5 | Black Market | Harvest +5% ×5, Bounty +3% ×5, Quick Skip +20% ×3, Coin Rush +5% ×5 |
| Build | Tower Slots +5 ×4, Cheap Build -2% ×5, Cheap Upgrade -2% ×5 | Blueprint | Farm Plot +1 ×2, High Ground +5% ×3, Second Booth, Free Tower |
| Defense | Base Health +10% ×10, Repair +1 ×5, Armor -5% ×5 | Fortress | Barrier +1 ×3, Second Life, Spikes 2%/s ×5, Head Start +5 s ×3 |
| Elements | Burn +5% ×5, Frost +5% ×5, Splash +3% ×5 | Fusion | Shatter +10% ×5, Flash Point +10% ×5, Brittle +0.25 s ×3, Rift Storm |
| Command | Unit Health +5% ×5, Unit Damage +5% ×5, Ability Speed -4% ×5 | War Room | Big Squad +1 ×2, XP Boost +5% ×5, Loud Booth +5% ×3, Elites |

All 196 levels cost 44,050 Coins. A full 30-wave Campaign win pays 250.

## Parties

Tower, unit, cash, Coins and XP upgrades count for the player who owns them. What everyone shares (the base, Spikes, Head
Start) uses the best level anybody in the party has; levels don't add up (`Perks.Team`).

A match waits up to 8 seconds for everyone's levels before it starts.

## Add an upgrade

1. Add a line to `LIST` in `Skills`. The save, the shop and the screen follow.
2. Use it: `Perks.Value(player, "Id")`, or `Perks.Level(player, "Id") > 0` for a single level.
3. A new icon goes on the sheets drawn by `UI Mockups/skill-tree/export.py`, in the order of `LIST` by branch.

Never rename an `Id`: it is the saved key.
