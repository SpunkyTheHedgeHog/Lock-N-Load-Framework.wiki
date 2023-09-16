# XML Setup
I'd rather show before I tell, so here is some imagery of what a correctly structured file might look like:
![image](https://github.com/SpunkyTheHedgeHog/Lock-N-Load-Framework/assets/70984570/ced89c91-b1e9-411c-bba6-3f8c7798f48b)
<details>
  <summary>View Raw XML</summary>

```xml
<prefab version="1.4.0">
	<group name="instance=MOD/xml/tool.xml" pos="0.0 0.0 0.0" rot="0.0 0.0 0.0">
		<body tags="id=stock">
			<vox pos="-0.025 -0.325 0.225" file="MOD/assets/tool.vox" object="stock" scale="0.5"/>
		</body>
		<body tags="id=stock.lever" pos="0.0 0.0 -0.25">
			<vox pos="-0.025 -0.125 0.175" file="MOD/assets/tool.vox" object="lever" scale="0.5"/>
		</body>
		<body tags="id=stock.clip" pos="0.05 0.1 -0.325" rot="0.0 0.0 10.0">
			<vox pos="0.175 -0.025 0.0" file="MOD/assets/tool.vox" object="clip" scale="0.5"/>
		</body>
		<body tags="id=stock.break" pos="0.0 0.0 -0.35" rot="0.0 0.0 0.0">
			<vox pos="-0.025 -0.025 -0.625" file="MOD/assets/tool.vox" object="break" scale="0.5"/>
			<vox pos="-0.01825 0.14625 -1.2" rot="40.0 0.0 0.0" file="MOD/assets/tool.vox" object="sight" scale="0.375"/>
			<vox pos="-0.01825 0.14625 -0.15" rot="40.0 0.0 0.0" file="MOD/assets/tool.vox" object="sight" scale="0.375"/>
		</body>
		<body tags="id=stock.break.pump" pos="0.0 0.0 -1.15">
			<vox pos="0.0 -0.075 0.0" file="MOD/assets/tool.vox" object="pump" scale="0.5"/>
		</body>
		<location tags="id=stock.break.nozzle" pos="0.0 0.1 -1.65"/>
		<location tags="id=stock.break.eject" pos="0.0 0.1 -0.35"/>
	</group>
</prefab>
```
</details>

When the Lnl Framework reads this, it interprets it as an armature *roughly* following this structure:
```Ini
└── stock (id='stock')
    ├── lever (id='stock.lever')
    │	└── shape
    │
    ├── clip (id='stock.clip')
    │	└── shape
    │
    ├── break (id='stock.break')
    │   ├── pump (id='stock.break.pump')
    │	│    └── shape
    │	│
    │   ├── nozzle (id='stock.break.nozzle')
    │   ├── eject (id='stock.break.eject')
    │	│
    │	├── shape
    │	├── shape
    │	└── shape
    └── shape
```

The rough idea is that each bone's transform will also be applied to the bones it is connected to. Shapes also move with the bones that they are under. Anything that isn't a body, such as a location, will be interpreted as a bone, but only bodies can have shapes.

`.` are used to define which bones are connected together. The bone `stock.break` will first look for the bone `stock` and follow it's transforms first before handling it's own.

# Code Setup
Pickup a copy of the **Lock N Load Framework** and the **[Automatic Framework](https://github.com/SpunkyTheHedgeHog/Automatic-Framework)**

Put this stuff in `main.lua` or if you are a psychopath... *somewhere else*
```lua
--[[
#include path_to/Automatic.lua
#include path_to/LnL.lua
]]

function init()
    Tool = LnLInitializeTool('tool_id', 'MOD/pathto/tool.xml', 'Tool Name', 6)

    -- other stuff
end

function tick(dt)
    if LnLSelected(Tool) then
        -- Example of how to get the location of a bone
        local nozzle_t = LnLGetBoneWorldTransform(Tool, 'stock.break.nozzle')

        -- Example of moving a bone
        LnLSetTransformation(Tool, 'stock.break', Transform(Vec(), QuatEuler(-130 * math.sin(GetTime()))))

        -- Always call this on LnL Tools, even if not applying any bone transformations, this is what will actually create the shapes.
        LnLApplyRig(Tool)
    end
end
```