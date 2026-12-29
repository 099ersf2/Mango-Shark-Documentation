# Match, cash and the base

!!! info "Status"

    Built 2026-12-28. Checked without a playtest: every script compiles and every aliased require resolves. Not
    played yet; see [Next steps](NEXT_STEPS.md).

## At a glance

| | |
| --- | --- |
| Module | `ServerScriptService.Modules.Systems.TowerDefense.GameService`, `.Cash` |
| Client | `ReplicatedStorage.Modules.Client.TowerDefense.Hud` |
| Tuning | `ReplicatedStorage.Content.TowerDefense.Config` |
| Packets | `Packets.TowerDefense.Skip`, `Packets.TowerDefense.Announce` |
| State | Attributes on `Workspace.TowerDefense`: `State`, `Wave`, `BaseHealth`, `BaseMaxHealth`, `CountdownEnd`, `EnemiesLeft`, `SkipVotes`, `SkipNeeded` |

## How a match runs

1. **Waiting**: no player has finished loading (`Player.Presence` is not `Connected`).
2. **Intermission**: `FIRST_INTERMISSION` (25 s) to place towers. Every player starts with `START_CASH` ($350).
3. **Wave**: enemies spawn from [Content.TowerDefense.Waves](ENEMIES.md#waves) and walk the path to the base.
4. **Break**: when the wave is cleared, every player gets `WAVE_BONUS + WAVE_BONUS_PER_WAVE × wave` ($72 after wave
   1), and Farms pay their owners. Then `WAVE_BREAK` (8 s) and the next wave.
5. **GameOver**: an enemy that reaches the end takes its `BaseDamage` off the base (100 health). At 0 the match ends,
   every player earns `COINS_PER_WAVE` (5) saved Coins per wave cleared, and after `GAME_OVER_TIME` (12 s) a new match
   starts with every tower and enemy cleared.

The waves never end: they keep getting bigger and stronger until the base falls.

## Cash

Match cash is the player's `Cash` attribute, written only by `Systems.TowerDefense.Cash`. It is not saved. Every kill
pays its reward to **every** player (co-op), so nobody steals kills. A player who joins late gets
`START_CASH + LATE_JOIN_CASH_PER_WAVE × wave`.

## Skipping a countdown

The SKIP button under the top bar votes to end the countdown early. It ends once `SKIP_SHARE` (half, at least one)
of the loaded players voted; alone, one press skips.

## HUD

`StarterGui.TowerDefense.Top` shows the wave, the status and countdown, the base's health bar, cash and enemies left.
Banners (`Announce`) say each wave, the new enemy it brings, bosses, cleared waves and game over. The base has its own
health bar over its core (`Map.Blockers.Base.Core.HealthBar`).

## Limits

- One match per server; everyone defends the same base.
- If every player leaves, the match ends without paying Coins.
