# Admin commands

Commands to test and run the game, made with Cmdr. Press **F2** or **;** to open the bar. Only the people in `Classes.Admins` have it, and
the server checks that again for every command.

## At a glance

| | |
| --- | --- |
| Server | `Services.CmdrSetup`: `Commands`, `Types`, `Hooks` |
| Client | `Client.Core.AdminConsole` |
| Who | `UserIds` in `@Classes/Admins` |

## On a phone

Touch screens get a `>_` button beside the camera button that opens the bar. The server sends it to the people in `Classes.Admins`
only. It is the model `ServerStorage.AdminButton`.

## Commands

`players` takes a name, `.` for yourself or `*` for everybody.

| Command | Also | What it does |
| --- | --- | --- |
| `cash <amount>` | `givecash` | Gives the party cash, or takes it with a minus |
| `fuel <percent>` | `gas` | Sets how full the tank is |
| `fixvan <percent>` | `repair` | Sets the van's health |
| `van <van>` | `vantier` | Swaps the van |
| `lambo` | `supercar` | Puts a Lambo beside you, up to 150 mph. Only this command makes one |
| `mustang` | `gt` | Puts a blue Mustang GT beside you, up to 150 mph. Only this command makes one. You have one car at a time: a new one replaces the last |
| `porsche` | `911` | Puts a black Porsche 911 beside you, up to 150 mph. Only this command makes one |
| `upgrade <upgrade> <level>` | `vanpart` | Sets an upgrade |
| `town <number>` | `city` | Takes everybody and the van to a town |
| `skip <studs>` | `drive` | Moves everybody and the van along the road |
| `goto <what>` | `visit` | Takes everybody and the van to the next `train`, `crossroads`, `plant` or `scarecrows`, or a place to explore such as `Bunker` |
| `tovan <players>` | `bring` | Puts players beside the van |
| `item <item> <count> <players>` | `giveitem`, `give` | Gives something |
| `event <event>` | `roadevent` | Starts something on the road ahead |
| `hitchhiker <who>` | `hitch` | Puts a hitchhiker beside the road ahead |
| `raid <count>` | `robbers` | Sends robbers |
| `police <on> <player>` | `cops` | Sends the police, or calls them off |
| `fines <count>` | | Sets how many fines the party has had |
| `devstream` | `stream` | Takes everybody and the van to the developers' live stream |
| `prune` | `agency` | Puts you behind the stage of the dev stream. Use `devstream` first |
| `stray` | `offroad` | Puts the van far off the road. Drive a bit, and the Dev Enforcement Agency comes for it |
| `cases <count>` | `deacases` | Sets how many D.E.A. cases the party has. 5 or more is the D.E.A. ending |
| `dea <fbi>` | `deaending` | Plays the D.E.A. ending, right where the van is. `dea true` has the FBI in it |
| `fbi` | `fbiending` | Plays the cutscene of the FBI ending, right where the van is |
| `suit <gone> <player>` | `sharksuit`, `mangoshark` | Calls [the Mango Shark suit](SHARK_SUIT.md). `suit gone` removes it |
| `points <amount>` | | Gives recycling points |
| `mysterybox <player>` | `surprise` | Opens a mystery box |
| `hour <hour>` | `time` | Sets the time of day |
| `reputation <amount>` | `rep` | Raises or lowers reputation |
| `heal <players>` | `revive` | Heals players and gets them up |
| `god <players> <on>` | `safe` | Nothing can hurt them until it is off |
| `tix <players> <amount>` | `givetix`, `hearts` | Gives Tix. **Saved** |
| `xp <players> <skill> <amount>` | `givexp` | Gives skill XP. **Saved** |

Type `help` in the bar for Cmdr's own commands.

## Add a command

Add two modules to `Commands`: `<name>` describes it, `<name>Server` runs it and returns what to say. Copy `cash` and `cashServer`.
