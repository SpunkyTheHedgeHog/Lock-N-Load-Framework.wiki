# What is the Lock N Load Framework?
The Lock N Load Framework, which usually will be abbreviated to **LnL**, is a simple utility for creating tools from xml files.
It uses an armature like system, where bodies represent bones that can be moved, which also update it's connected bones - hierarchy wise. It also features some other utility functions such as creating physical bodies from shapes - even if they are scaled.

# Every Function
## `LnLInitializeTool(id, xml, name, group)`
Registers a Tool, enables it, and returns a table containing some data that will be used in future functions.
## `LnLSelected(tool)`
Returns true if the player is holding the tool, also has a second return value of `GetBool('game.player.canusetool')`
## `LnLSpawnTool(tool)`
Spawns the tool's xml, generates some data in the tool table that will be used when applying the rig. Returns all spawned entities. This function is called in `LnLApplyRig`, so don't worry about it.
## `LnLApplyRig(tool, regenerate)`
Sets up the tool body with the spawned tool xml. This is where all the bone transforms are calculated and applied to the shapes. If the tool's shapes have not been spawned in yet, then it will create them. This must he called when using the tool, otherwise the tool defaults to `sledge.vox`
## `LnLSetTransformation(tool, id, transformation)`
