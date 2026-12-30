# Design decisions

Why things are the way they are.

## Original designs

The suit, the monster, the robots and the other heroes are designed for this game, with their own shapes, colors and
names. Thor comes from the Norse myths. New heroes and opponents get an original look and name too.

## The client shows, the server decides

A punch that waits for the server feels slow, so the player sees their own attack at once. The server checks the
cooldown and finds the targets itself, so a changed client can't hit more or harder.

## One weapon service

Every hero's attacks are tables with the same fields, and one module decides all of them. Armor, blocking, lost arms and
the hitbox view work for a new hero without extra code.

## Heroes don't know each other

Blocking, extra damage and energy go through `Shared.Extensions`. The exception is the check that a player has only one
power, which lists them.

## Double jump to fly

Flying had its own key. A second jump works the same on keyboard, gamepad and touch, and frees a button on phones.

## Armor belongs to pieces

The suit's extra health is shared out over its pieces, so losing one means losing health and an ability. The player
inside keeps the health they came with until the last piece is gone.

## Hero bots wear the players' bodies

`HeroBody` dresses a plain body with the same assets as a player. When a hero is made over, its bot changes too.

## A chosen opponent fights one player

Two people near each other can fight different opponents without getting in each other's way. The robot army is shared,
so that friends can also fight together.

## Poses in code

Bodies have very different sizes and limbs, from 1 stud to 80. Poses worked out every frame fit all of them; recorded
animations wouldn't.
