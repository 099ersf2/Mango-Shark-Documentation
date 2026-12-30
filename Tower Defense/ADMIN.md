# Admin tools

!!! info "Status"

    Built 2026-12-30. Checked solo in Studio on PC with saving off: the panel, edits on a player who is here, looking up someone who
    isn't, the command bar, the match commands, and that somebody who isn't an admin is refused. Not tried, because Studio can't: real bans and ban history, saving
    a change to an offline player, and everything between servers (GO TO, BRING, KICK and edits elsewhere). The panel's layout
    was checked on a simulated iPhone 14. Also not tried: a real phone, a gamepad.

Admins look up any player by user id or username, see their save, and change it. They can also ban, kick, message and visit
players on any server. Who is an admin: the list in `ReplicatedStorage.Modules.Classes.Admins`.

## Opening it

| | |
| --- | --- |
| Admin panel | F4, the ADMIN button in the top bar (touch too), or the command `adminpanel` |
| Command bar (Cmdr) | F2, or COMMANDS in the panel. `help` lists every command |

The ADMIN button hides while a full-screen menu is open, so it never covers a title. In a match on a phone it sits under the cash.

## The panel

Type a user id or a username, or pick somebody from the list of this server. A username made of digits needs an `@` before it.

| Tab | What you can do |
| --- | --- |
| STATS | Set level, XP, Coins, shards, best wave, wins, boosts and daily day; let them claim today again; reset their progress |
| TOWERS | See every tower. Press one to give or take it. GIVE ALL, TAKE ALL |
| SKINS | The same for tower skins |
| SKILLS | Raise or lower each upgrade. MAX ALL, RESET ALL |
| PASSES | Give a pass's perks, or take back given ones. Only while the player is in the game |
| HISTORY | Their bans, and what admins did to them (the last 40 actions) |

The window stays under Roblox's top bar. On a phone it is **compact**: it fills the safe area, its top row sits beside Roblox's
buttons, and everything is rearranged with larger buttons, so nothing has to be dragged. `arrange` in `Client.Core.Admin` holds
those places. Something new in the panel needs a line there too.

On the left: GO TO, BRING, MESSAGE, FREEZE, HEAL, RESPAWN, KICK, and BAN or UNBAN.

- **Bans** use Roblox's ban system (`Players:BanAsync`), so they also work on players who are offline and cover every server.
  Roblox also bans accounts it believes belong to the same person.
- **Resetting progress** keeps passes, settings and the Minigunner (it is sold for Robux). It takes everything else, also a Sniper
  from the Starter Pack, and can't be undone.
- A pass bought on Roblox can't be taken away.
- Admins can't be kicked or banned.

## Commands

`player` is a user id, a username, or `.` for yourself.

| Group | Commands |
| --- | --- |
| Coins and levels | `givecoins`, `setcoins`, `giveshards`, `setshards`, `givexp`, `setlevel`, `setbestwave`, `setwins` |
| Towers and skins | `givetower`, `taketower`, `givealltowers`, `giveskin`, `takeskin`, `giveallskins` |
| Skills | `setskill`, `maxskills`, `resetskills` |
| Daily and boosts | `setdailyday`, `resetdaily`, `setcoinboosts`, `setxpboosts` |
| Passes and resets | `givepass`, `takepass`, `resetdata` |
| Players | `data`, `kick`, `ban`, `unban`, `goto`, `bring`, `message`, `freeze`, `heal`, `announce` (every server) |
| Match | `givecash`, `setcash`, `skipwait`, `wave`, `killall`, `spawnenemy`, `basehealth`, `cleartowers`, `winmatch`, `losematch` |

Examples: `ban 12345 7d Cheating`, `givetower . QuakeBoxer`, `wave 20`, `spawnenemy Runner 10 2`.

`wave`, `winmatch` and `losematch` make the match set no records. Waves that were jumped over pay nothing. `wave` during a
wave ends it and starts a break before the new one.

## How it works

| | |
| --- | --- |
| What admins can do | `Systems.Admin.AdminService` |
| Save changes | `Systems.Admin.SaveEdits` |
| Match commands | `Systems.Admin.MatchAdmin` |
| History | `Systems.Admin.AdminLog`, DataStore `AdminLog` |
| Client | `Client.Core.Admin` starts Cmdr and runs the panel |
| Panel | `ServerStorage.AdminUI`, copied only to admins |
| Packets | `Packets.Admin`: `Look`, `Act`, `Open` |
| Commands and their argument types | `Services.CmdrSetup.Commands` and `Types` |

Only the server a player is on may change their save. So a change goes one of three ways:

1. The player is here: their live data changes and the game shows it at once.
2. They aren't in the game: Scribe's `UpdateOffline` changes the save.
3. They are on another server: that server is asked over MessagingService (topic `TowerDefenseAdmin`), does it and answers.

A match is a reserved server, which can only be joined with its id. `Travel.ToMatch` therefore sends the id along (`Server` in
the teleport data), and `Travel.Here` gives it to an admin who wants to come. A match that started before this was published can't be joined.

**A new save change:** add a function to `EDITS` in `SaveEdits`. The panel and a command can then ask for it by name.
**A new command:** a pair of modules in a folder of `Commands`, `Name` (what it is called and takes) and `NameServer` (what it does).

In Studio with `ScribeNoSave` on, offline players can be looked at but not changed.
