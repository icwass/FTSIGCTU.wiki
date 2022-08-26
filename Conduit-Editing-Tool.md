<Feature not yet implement>

By using the `CTRL + G` keyboard combination on certain part selections, you can easily create, swap, and destroy conduit parts, and these changes are included in the solution editor's undo/redo history.

#### Mod Setting: Allowing Modified Conduits

In the vanilla game, conduits cannot be created, destroyed, or moved into other cabinet chambers unless an external solution editor is used.

The conduit editing tools are disabled by default, but they can be enabled in the mod settings.

<!--- refer to Track Editing Tool for formatting example --->

## [Create]

![conduit-create1](https://user-images.githubusercontent.com/64374645/186787230-23073b9f-1a32-4d0a-b5a4-fdf64a8ee658.PNG)
![conduit-create2](https://user-images.githubusercontent.com/64374645/186787231-ff7ddac5-814e-4f72-b97a-1a6510ae523d.PNG)
![conduit-create3](https://user-images.githubusercontent.com/64374645/186787232-d9c53db0-fe1a-4e17-842c-5be08494e4be.PNG)

You can create conduit in any shape you want:
1. Place equilibrium glyphs to make the desired conduit shape.
2. Select these glyphs using e.g. `SHIFT` and `Left-Click` (the first graphic above).
3. Press `G` while holding `CTRL` to create the conduit, destroying the equilibrium glyphs in the process (the second graphic above).

Note: both ends of the conduit are placed where the equilibrium glyphs used to be, so they will overlap (the third graphic above).

## [Swap]

![conduit-swap1](https://user-images.githubusercontent.com/64374645/186788950-b34d45ef-d79a-4e28-b7bf-ac8430eb7b40.PNG)
![conduit-swap2](https://user-images.githubusercontent.com/64374645/186788952-9ecb5a96-9668-41fb-96b8-aaa3b8facbd8.PNG)

In production cabinets, you cannot drag a conduit part from one chamber to another. To get around this, you can instead swap a conduit with an equilibrium glyph:
1. Place an equilibrium glyph on the desired conduit location.
2. Select both this equilibrium glyph and the conduit you wish to move (the first graphic above).
3. Press `G` while holding `CTRL` to swap the locations of the two parts (the second graphic above).

Note: The conduit may be overlapping walls or parts when you are done.

## [Destroy]

![conduit-destroy1](https://user-images.githubusercontent.com/64374645/186788822-0cc750a3-3156-49a9-a18d-86e0a681b82f.PNG)
![conduit-destroy2](https://user-images.githubusercontent.com/64374645/186788823-a87c8d99-1305-4be9-8b72-ba6b4167e6c9.PNG)

You can delete any conduit part:
1. Select one end of the conduit you wish to delete.
2. Press `G` while holding `CTRL` to delete both this conduit end and the conduit end it's paired with.




