# Design decisions

Why things are the way they are.

## Shared saves

A lot belongs to a group of players, not to one, so it can't live in one player's Scribe profile. Lots are kept in
their own DataStore (`TreeLotSaves_v1`) with a session lock, and each player's list of lots is a separate key. Daily
rewards are a player's own and live in `TreeLotPlayers_v1`.

## One lot table and hooks

Every system plugs into `LotService` hooks and actions instead of naming each other. A new system adds per-lot state
in `Load`, saves it in `BeforeSave` and shows it in `Snapshot` without touching anything else.

## Whole snapshots

The client gets the whole lot as one table whenever anything changed (at most 4 times a second). It is simple, the
lot is small, and every screen reads the same state.

## The owner's models

Trees, bundles, turkeys, houses, the car and the truck are the owner's models (`Assets.Models`). The code adapts to
them (pivots, ride heights, the truck bed) instead of making placeholder models.

## Physics-driven vehicles

Vehicles were moved by setting an anchored Root's CFrame every frame, which stutters for players. They now use rigid
`AlignPosition` / `AlignOrientation` on an unanchored Root owned by the server, which players see smoothly.

## Plot changes as attributes

Upgrades change the plot through `ShowWhen` / `HideWhen` attributes so that adding scenery for an upgrade is a Studio
job, not a code change, and the same rules work on all four plots.

## Reviews from three parts

A single "how fast was the tree loaded" review made the rating hard to raise. Reviews now average delivery speed,
checkout speed and price, so players can improve each one, and customers who simply found nothing don't review.

## Copying reference games

The user shares videos and screenshots of another tree lot game. Layout and features are copied; the look, wording
and art are this game's own.
