# Create the first view

## 1. Create the class structure (basic version)
Choose a uniqe name for the `root` element. (e.g "ModeName-ViewName")
```Lua
require("__Kux-GuiLib__/lib/init") -- provides the KuxGuiLib namespace

---@class MyMod.MyDialog
local MyDialog = {}

---@class MyMod.MyDialog.private
local this = {name="MyDialog", root="MyMod-MyDialog"}
```
## 2. Require the necessary components
and create short alias names for better readability
```Lua
local GuiEventDistributor KuxGuiLib.require.GuiEventDistributor
local eb = KuxGuiLib.require.GuiBuilder.ElementBuilder
local createView, dialog, label = eb.createView, eb.dialog, eb.label
```

## 3. Define the public methods: open, close
```Lua
---@param player LuaPlayer
function MyDialog.open(player)
    local dlg = createView { container = player.gui.screen, view_name = this.name,
        dialog { name=this.root, caption ="MyDialog"
            label { caption ="Hello FAML" }
        }
    }
end

---@param player LuaPlayer
function MyDialog.close(player)
    local dlg = player.gui.screen[this.root]
    if dlg then dlg.destroy() end
end
```

## 4. Define and register the event handler
```Lua
function this.on_closed(e) MyDialog.close(game.players[e.player_index]) end

GuiEventDistributor.register_view(this.name, this)
```

## 5. Finalize and return the class
```Lua
return MyDialog
```

## Complete code
```Lua
require("__Kux-GuiLib__/lib/init")

---@class MyMod.MyDialog
local MyDialog = {}

---@class MyMod.MyDialog.private
local this = {name="MyDialog", root="MyMod-MyDialog"}

local GuiEventDistributor KuxGuiLib.require.GuiEventDistributor
local eb = KuxGuiLib.require.GuiBuilder.ElementBuilder
local createView, dialog, label = eb.createView, eb.dialog, eb.label

---@param player LuaPlayer
function MyDialog.open(player)
    local dlg = createView { container = player.gui.screen, view_name = this.name,
        dialog { name=this.root, caption ="MyDialog"
            label { caption ="Hello FAML" }
        }
    }
end

---@param player LuaPlayer
function MyDialog.close(player)
    local dlg = player.gui.screen[this.root]
    if dlg then dlg.destroy() end
end

function this.on_closed(e) MyDialog.close(game.players[e.player_index]) end

GuiEventDistributor.register_view(this.name, this)

return MyDialog
```