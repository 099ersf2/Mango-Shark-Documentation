# Match, cash and the base

!!! info "Status"

    Played in Studio 2026-12-29 (solo): a win, a loss, speeds, auto skip, a rift and endless mode. Not tested with
    more than one player.

## At a glance

| | |
| --- | --- |
| Module | `ServerScriptService.Modules.Systems.TowerDefense.GameService`, `.Cash` |
| Client | `ReplicatedStorage.Modules.Client.TowerDefense.Hud` |
| Tuning | `ReplicatedStorage.Content.TowerDefense.Config` |
| Packets | `Packets.TowerDefense.Skip`, `Speed`, `Auto`, `Endless`, `Announce` |
| State | Attributes on `Workspace.TowerDefense`: `State`, `Wave`, `BaseHealth`, `BaseMaxHealth`, `CountdownEnd`, `EnemiesLeft`, `NextWave`, `SkipVotes`, `SkipNeeded`, `Speed`, `Endless`, `EndlessVotes`, `EndlessNeeded`, `Won`, `Result…` |
| Saved | `Shared.TowerDefenseData`: `TowerDefense.BestWave`, `TowerDefense.Wins` |

## How a match runs

1. **Waiting**: no player has finished loading (`Player.Presence` is not `Connected`).
2. **Intermission**: `FIRST_INTERMISSION` (30 s) to place towers, of which the [enter screen](UI.md#the-match-enter-screen) takes about 7. Every player starts with `START_CASH` ($350).
3. **Wave**: enemies spawn from [Content.TowerDefense.Waves](ENEMIES.md#waves) and walk the path to the base.
4. **Break**: when the wave is cleared, every player gets `WAVE_BONUS + WAVE_BONUS_PER_WAVE × wave` ($72 after wave
   1), and Farms pay their owners. Then `WAVE_BREAK` (8 s) and the next wave.
5. **Rift**: after some waves, before the break, players vote for a [rift card](RIFTS.md).
6. **GameOver**: an enemy that reaches the end takes its `BaseDamage` off the base (100 health). At 0 the match ends,
   every player earns `COINS_PER_WAVE` (5) saved Coins per wave cleared, and after `GAME_OVER_TIME` (12 s) a new match
   starts with every tower and enemy cleared.

Clearing `FINAL_WAVE` (30) wins the match and pays `VICTORY_COINS` (100) more. On the victory screen players can vote
KEEP GOING (`SKIP_SHARE` of them) for **endless mode**: same towers, no last wave, and enemy health also grows 6% per
wave past 30.

## Cash

Match cash is the player's `Cash` attribute, written only by `Systems.TowerDefense.Cash`. It is not saved. Every kill
pays its reward to **every** player (co-op), so nobody steals kills. A player who joins late gets
`START_CASH + LATE_JOIN_CASH_PER_WAVE × wave`.

## Skipping a countdown

The SKIP button under the top bar votes to end the countdown early. It ends once `SKIP_SHARE` (half, at least one)
of the loaded players voted; alone, one press skips.

Skipping a **break** pays every player for the time left: `EARLY_CASH + EARLY_CASH_PER_WAVE × waves cleared` per
second. The button shows the amount. The first countdown pays nothing.

**AUTO** votes to skip every break for that player.

## Match speed

The SPEED button cycles 1×, 2× and 3×. The match runs at the **slowest** speed any player picked, and at 1× on the
results screen. The button shows your own pick in brackets while somebody holds it back.

Everything timed in a match uses `Shared.TowerDefense.MatchClock`, not server time: `MatchClock.Now()` for times,
`MatchClock.Delay()` for delays. New match code must do the same, or it breaks at 2× and 3×. The rift vote is the one
exception.

## HUD

See [Interface](UI.md). `UILoader.TowerDefense.Top` shows the wave, the status and countdown, the base's health bar and enemies left. `NextWave` names a coming boss
and is empty for every other wave, so players find out what a normal wave holds when it arrives.
Short messages (`Announce`) name bosses, cleared waves and rift cards. A normal wave starts without one. The base has its own
health bar over its core (`Map.Blockers.Base.Core.HealthBar`).

## Music

`Client.Core.Music` picks the song from `ServerRole`, `State`, `Wave` and the enemies' `Boss` attribute, and fades between
songs. The songs are Sounds in `Assets.Sounds.Music`; change a song's `SoundId` or `Volume` there. The
songs that take turns are listed in `PLAYLISTS` in the module; the next one fades in over the last second of the one before.

| When | Song | Sound |
| --- | --- | --- |
| Lobby | Between Worlds, Between the Stars, then Every World At Once, in turn | `Lobby`, `LobbyChill`, `Theme` |
| Match | Rift Runners, then Glitch in the Sky, in turn | `Battle`, `Battle2` |
| A boss wave, or while a boss is alive | World Eater, looped | `Boss` |
| Win | Rift Sealed, once | The `TDVictory` effect |
| Loss | World Lost, once | The `TDDefeat` effect |

The win and loss songs are in `Content.Effects.Registry.TowerDefense`. All of them use the Music sound group, so the Music
slider in the settings works on them. World Lost lasts 19 seconds and the results screen 12, so going back to the lobby cuts it off.

## Limits

- One match per server; everyone defends the same base.
- If every player leaves, the match ends without paying Coins.
