# What is the Lock N Load Framework?
The Lock N Load Framework, which usually will be abbreviated to **LnL**, is a simple utility for creating tools from xml files.
It uses an armature like system, where bodies represent bones that can be moved, which also update it's connected bones - hierarchy wise. It also features some other utility functions such as creating physical bodies from shapes - even if they are scaled.

# Every Function
`LnLInitializeTool(id, xml, name, group)` - Registers a Tool, enables it, and returns a table containing some data that will be used in future functions.

`LnLSelected(tool)` - Returns true if the player is holding the tool, also has a second return value of `GetBool('game.player.canusetool')`

`LnLSpawnTool(tool)` - Spawns the tool's xml, generating some data that will be used when applying the rig. Returns all spawned entities.