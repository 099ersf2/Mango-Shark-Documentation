# Adding content

Tools are in `ServerStorage.CarTools` and run in Edit mode from the command bar.

## A car

1. Copy a module in `CarTools.Shapes`, change its numbers, and run
   `require(game.ServerStorage.CarTools.CarBuilder).Build("Name")`. An imported model works too: the header of `CarBuilder` lists the
   parts it needs.
2. Copy an entry in `Content.Vehicles.Cars` and give it the same name.

Smooth cars are modelled in Blender. The Ridgeback, an original muscle coupe, is the example: `ridgeback.py` makes
`ridgeback.fbx`, the 3D Importer brings it in, and `CarTools.RidgebackSetup` turns it into a car and adds its entry. Meshes are named
`<Panel>__<Look>`, and four small Mark cubes give the size and direction.

The Mustang works the same way: `mustang.py`, `mustang.fbx` and `CarTools.MustangSetup`. It also brings its own engine (`T4`), wheel
(`Pony`) and spoiler (`Street`). Running the setup again resets hand edits.

**Its logos** are separate parts to recolor or delete: `LogoGrille`, `LogoTrunk`, `LogoPlate` and `LogoSteering` in
`ServerStorage.Vehicles.Cars.Mustang`, and `LogoEngine` in `ServerStorage.Vehicles.Engines.T4`. Delete `LogoPlate` and
`LogoPlatePanel` to show the normal number plate.

Use original names and shapes, no real brands.

## A part

Add a line to its slot in `Content.Vehicles.Mods`. The header lists the numbers each slot understands.

## An engine

Add an entry to `Content.Vehicles.Engines`, then its name to the `Engine` slot. The model under the hood, its moving pistons, the
picture and the power curve all come from the numbers.

## A wheel

Add a line to `STYLES` in `CarTools.WheelBuilder`, run `BuildAll()`, then add the name to the `Wheels` slot.

## A sound

See [Sounds](SOUNDS.md).

## A spoiler

Add a line to the `Spoiler` slot. A model with the same Id in `ServerStorage.Vehicles.Spoilers` is used if there is one. Its parts are
placed from `SpoilerMount`, and parts with the attribute `Paint` take the car's color.

## The track and the garage

`CarTools.TrackBuilder` and `CarTools.GarageBuilder` build `workspace.TestTrack`. Building again replaces it.
