# Size Shift

A suit that makes its wearer tiny, or a giant as tall as the buildings. The tiny one can climb into somebody's ear.

!!! info "Status"

    Current. Last verified: 2026-12-28 in Studio, one player on keyboard. The maze inside **another player** is
    **not verified** with two people.

## At a glance

| Concern | Details |
| --- | --- |
| Server | `Systems.Size.SizeShift`, `SizeBody`, `Systems.Micro.BodyMaze` |
| Client | `Client.Size.SizeControl`, `SizeView`, `Client.Micro.*` |
| Tuning | `Content.SizeShift`, `Content.BodyMaze` |
| Assets | `Assets.Size` (plates, sounds), `Workspace.BodyVitels` (the maze) |
| Input | Contexts `Size`, `MicroEar`, `Maze` |

## Sizes

| Size | Key | Gamepad | Tall | Health | Punch / heavy |
| --- | --- | --- | --- | --- | --- |
| Small | 1 | D-pad left | 1 stud | 130 | 40 / 85 |
| Normal | 2 | D-pad down | Their own | 200 | 45 / 100 |
| Large | 3 | D-pad right | 80 studs | 700 | 80 / 140 |

The share of health stays the same in every size.

## Controls

| Ability | Keyboard | Gamepad | Numbers |
| --- | --- | --- | --- |
| Punch | Left click | RT | See the sizes |
| Dart (small, normal): shoot at whoever they look at | Right click | LT | 75, every 2.4 s |
| Stomp (large) | Right click | LT | 90, 42 studs, every 4.5 s |
| Grab, then throw (large) | G | B | Holds up to 4 s; throw 80 |
| Rush through everything (large) | R | X | 70, 350 studs, every 8 s |
| Finisher (normal size only) | F | LB | [Finishers](FINISHERS.md) |

A giant knocks down every part named `Buildings` that it hits. They stand again after 35 s. Whoever is grabbed can
wriggle out after 1 s.

## Inside a body

A tiny player within 8 studs of somebody presses V (D-pad up) to go in through the ear.

| Organ | What hitting it does |
| --- | --- |
| Brain | Control the body for 20 s: walk, jump and punch with it |
| Heart | The body dies |
| Left or right arm | That arm is gone: arm attacks do half damage, and none without both |
| Left or right leg | That leg is gone |

- Keys 1 to 6 pick an organ, and arrows on the floor lead to it. V next to an ear leaves.
- After 45 s they are thrown out.
- Every visit gets its own copy of the maze, 40 times the model's size.
- Lost limbs come back with the next body.
- Only attacks in `Content.BodyMaze.ARM_WEAPONS` get weaker. Rockets, beams, slams and stomps don't.

!!! note "Part names in the model"

    The maze's organs are found by name in `BodyMaze.ORGANS`. The model spells one `Righ leg`, so the list has both
    spellings. Don't "fix" one without the other.

## Verify changes

- Go through all three sizes and back, and check health is the same share.
- As a giant, run through a building and wait for it to stand up again.
- Go into a robot's or a bot's ear, reach an organ with the arrows, and leave.
