# AI coding guide

How code is written in Tower Defense. The rules every Mango Shark game shares are in
[For AI agents](../ai-agents.md), and the template's extension points are in
[Adding systems without editing the template](../game-templates/game-template.md#adding-systems-without-editing-the-template).
This page adds what is particular to this game as its systems land.

## Where new code goes

| Kind | Where |
| --- | --- |
| A server system | A ModuleScript in `ServerScriptService.Modules.Systems` with `Init` and `Start` |
| A client module | A ModuleScript in `ReplicatedStorage.Modules.Client` with the `ClientOnly` attribute |
| Packets | A child ModuleScript of `Shared.Packets` returning the system's packet group |
| Tuning numbers | A ModuleScript in `ReplicatedStorage.Content` |
| Saved data | A ModuleScript tagged `ScribeFragment` returning `{ Template = {...} }` |
