# XML Setup
# Code Setup
Pickup a copy of the **Lock N Load Framework** and the **[Automatic Framework](https://github.com/SpunkyTheHedgeHog/Automatic-Framework)**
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
        -- All your tool things here

        LnLApplyRig(Tool)
    end
end
```