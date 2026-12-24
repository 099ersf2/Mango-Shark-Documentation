# Party and lobby

The game is one place. Public servers are lobbies; every party's trip runs in its own reserved server.

## At a glance

| | |
| --- | --- |
| Server | `Systems.Party.PartyService`, `Travel` (every teleport), `ServerRole` (what this server is for), `Lobby` |
| Packets | `Shared.Packets.Party` (the header documents the whole `State` table) |
| Party size | `Content.Trip.MAX_PLAYERS` (4) |

## How players end up together

- Friends in the same **Roblox party** are put in one party when they arrive.
- Friends coming back **from the same trip** are too, when they land on the same lobby server.
- Anyone else joins with a 4-letter **code**. A code from another lobby server moves the player there first
  (MemoryStore `PartyCodes`).
- A leader can **open** the party so others in the lobby see it in the list.

The leader sets off: one `TeleportAsync` for everybody, with a new `TeleportOptions.ReservedServerId`. Setting off alone
starts a solo trip.

## Dropping out

A running trip reports itself to MemoryStore `LiveTrips` every 50 s. Each player's last trip id is saved (`LastTrip`), so
somebody who lost connection sees **Rejoin** in the lobby while that trip is still going.

## The lobby model

`Systems.Party.Lobby` clones `ServerStorage.LobbyModel` if there is one (put a `SpawnLocation` in it). Until then it is a
plain flat pad. Trip servers never load it.

The lobby uses Roblox's own camera, mouse and walking. First person, the hidden mouse and the hands start with the trip
(`Client.Van.View`, `Pointer`, `Movement` and `Interact` look at `TripState.Phase`).

## Limits

- Teleports don't run in Studio: there, setting off starts the trip on the same server.
- Codes are only looked up across servers in a live game.
