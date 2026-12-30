# Rift cards

!!! info "Status"

    Built 2026-12-29. Voting by key and by click, card effects on range, and the card list were played solo in
    Studio. Voting with several players is not tested.

After wave 2, then every 4 waves (6, 10, 14…), a rift opens. Players vote for one of three cards, and the winner
changes the rest of the match for everyone.

## At a glance

| | |
| --- | --- |
| Module | `ServerScriptService.Modules.Systems.TowerDefense.RiftService` |
| Cards | `ReplicatedStorage.Content.TowerDefense.Rifts` |
| Effects | `ReplicatedStorage.Modules.Shared.TowerDefense.Mods` (multipliers, as `Mod<Name>` attributes) |
| Client | `Client.TowerDefense.RiftCards`; UI `UILoader.RiftScreen.RiftVote` and `UILoader.TowerDefense.RiftList` |
| Packet | `Packets.TowerDefense.RiftVote` |
| State | `Workspace.TowerDefense`: `RiftCards`, `RiftVotes`, `RiftEnd`, `Rifts`; player: `RiftVote` |

## The cards

| Card | Gives | Costs |
| --- | --- | --- |
| Power Surge | +15% damage | |
| Overclock | +15% attack speed | |
| Eagle Eye | +12% range | |
| Hot Streak (needs a Pyromancer) | Burns hurt 60% more | |
| Cold Open (needs a Snowballer) | Freezes last 40% longer | |
| Chain Reaction (needs a Mortar) | Combos hit twice as hard | |
| Harvest Event (needs a Farm) | Farms pay 30% more | |
| Side Quest | +20% cash from kills | |
| Second Wind | Abilities recharge 35% faster | |
| Respec | Towers sell for their full price | |
| Hotfix (base below 75%) | The base gets 35 health back | |
| Glass Cannon | +35% damage | The base takes 50% more damage |
| Speedrun | +40% cash from kills | New enemies move 15% faster |
| New Game Plus | Wave bonuses are doubled | New enemies have 15% more health |

A card comes once per match. A card that needs a tower is offered only while somebody has one.

## Voting

Click or tap a card, press 1 to 3, or select one on a gamepad and press A. The vote lasts `VOTE_TIME` (20) real
seconds, whatever the match speed. The hotbar's 1 to 3 keys go to the cards while a rift is open.

## Adding a card

Add an entry to `Content.TowerDefense.Rifts`; its header lists every field and multiplier. A new multiplier also has
to be read with `Mods.Get("Name")` where it applies.
