# What is the Lock N Load Framework?
The Lock N Load Framework, which usually will be abbreviated to **LnL**, is a simple utility for creating tools from xml files.
It uses an armature like system, where bodies represent bones that can be moved, which also update it's connected bones - hierarchy wise. It also features some other utility functions such as creating physical bodies from shapes - even if they are scaled.

# Every Function
### `LnLInitializeTool(id, xml, name, group)`
Registers a Tool, enables it, and returns a table containing some data that will be used in future functions.
### `LnLSelected(tool)`
Returns true if the player is holding the tool, has a second return value of `GetBool('game.player.canusetool')`, and a third of the id of the currently held tool. Just a quick utility function.
### `LnLSpawnTool(tool)`
Spawns the tool's xml, generates some data in the tool table that will be used when applying the rig. Returns all spawned entities. This function is called in `LnLApplyRig`, so don't worry about it.
### `LnLApplyRig(tool, regenerate)`
Sets up the tool body with the spawned tool xml. This is where all the bone transforms are calculated and applied to the shapes. If the tool's shapes have not been spawned in yet, then it will create them. This must he called when using the tool, otherwise the tool defaults to `sledge.vox`. `regenerate` is an optional boolean to force spawn the tool in, even if it has already been created. This can be useful in case a shape is deleted.
### `LnLSetTransformation(tool, id, transformation)`
Sets the transform of a given bone.
### `LnLGetBoneLocalTransform(tool, id)`
Returns the transform of a bone relative to the tool body.
### `LnLGetBoneWorldTransform(tool, id)`
Returns the transform of a bone relative to the world.
### `LnLGetShapes(tool)`
Returns all the shapes of the tool. this is not identical to `GetBodyShapes(GetToolBody())` as it uses the data setup from `LnLSpawnTool`, but technically they should return the same shapes.
### `LnLGetShapesOfBone(tool, id)`
Returns just the shapes of a given bone.
### `LnLFakeScaledPhysics(shapes, body, transform, density)`
Duplicates a shape, and creates invisible unscaled shapes for it to act as colliders. Everything is placed under a given body. Returns the collider shapes, and returns the visual shapes. Any shapes with the tag `ignore_collider` will not have a fake collider shape generated for it, but will still have a visual shape. This can be useful for highly detailed weapons in which generating colliders for smaller parts may ruin the illusion.
### `LnLDropTool(disable, can_pickup, density)`
Creates a physical version of the tool, matching up transforms to make it as seamless as possible. This works with non-LnL tools as well. `disable` and `can_pickup` are optional, but usually you would enable both, making the weapon become unavailable when dropped, and allowing it to be picked back up again. Returns newly created body, the collider shapes, the visual shapes, and the tool id.
### `LnLCreateBodyFromBone(Tool, id)`
Creates a physical version for a given bone on a tool, matching up transforms to make it as seamless as possible. Does not actually remove the bone from the tool. Returns newly created body, the collider shapes, and returns the visual shapes.
### `LnLFOVToolTransformOffset(transform, multi)`
A simple function that takes in what should be the final transform before `SetToolTransform` is applied, and returns a new one that fixes the offset caused by the engine moving the tool transform with the player's fov setting. Also has a multiplier as a second parameter, though usually it should be left at `1` or `-1` for predicting it. 