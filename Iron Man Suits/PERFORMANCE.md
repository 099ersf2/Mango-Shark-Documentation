# Performance

!!! warning "Not verified"

    Nothing here is measured on a phone or with a full server. These are the parts that cost the most by design.

| Area | Notes |
| --- | --- |
| Opponents | 8 shared robots at most, plus one for each player who chose their own (the Overmind also calls up to 4 Husks). They think 10 times a second and move every frame |
| Bot poses | `RobotView` poses every opponent's joints every frame on every client |
| Bodies | A hero's plates are welded parts without collision, touch or queries |
| Flying shots | Each client flies its own copy. The server sends only the start and the end |
| Finding targets | Each attack goes over every model tagged `SuitTarget`, then casts up to three rays for those in reach |
| Body maze | Every visit clones the maze, and removes it afterwards |
| Streaming | `StreamingEnabled` is on. The world loads around whoever flies |
| Hitbox view | Shapes are sent only to players who turned it on |
