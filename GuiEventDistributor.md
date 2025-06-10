The GuiEventDistributor registers the global events from the Factorio API and distributes each event to the specific element. 

<details>
<summary>internaly registered Factorio API events </summary>

```
script.on_event(defines.events.on_gui_click, function (e) on_gui_click(e) end)
script.on_event(defines.events.on_gui_elem_changed, function (e) on_gui_elem_changed(e) end)
script.on_event(defines.events.on_gui_checked_state_changed, function (e) on_gui_checked_state_changed(e) end)
script.on_event(defines.events.on_gui_selection_state_changed, function (e) on_gui_selection_state_changed(e) end)
script.on_event(defines.events.on_gui_text_changed, function (e) on_gui_text_changed(e) end)
script.on_event(defines.events.on_gui_value_changed, function (e) on_gui_value_changed(e) end)
script.on_event(defines.events.on_gui_location_changed, function (e) on_gui_location_changed(e) end)
script.on_event(defines.events.on_gui_confirmed, function (e) on_gui_confirmed(e) end)
script.on_event(defines.events.on_gui_opened, function (e) on_gui_opened(e) end)
script.on_event(defines.events.on_gui_closed, function (e) on_gui_closed(e) end)
script.on_event(defines.events.on_gui_selected_tab_changed, function (e) on_gui_selected_tab_changed(e) end)
script.on_event(defines.events.on_gui_switch_state_changed, function (e) on_gui_switch_state_changed(e) end)
script.on_event(defines.events.on_gui_hover, function (e) on_gui_hover(e) end)
script.on_event(defines.events.on_gui_leave, function (e) on_gui_leave(e) end)
```
</details>

## Basic usage

```Lua
local GuiEventDistributor = KuxGuiLib.require.GuiEventDistributor
local handler = {}
function handler.myButton_clicked(e) ... end
GuiEventDistributor.register_view("MyView", handler)
```
`myButton` is a GUI element in the view "MyView" definied with [KuxXaml™](https://github.com/kuxynator/Kux-GuiLib/wiki/KuxXaml) as like:  
- `button { name="myButton" }` or
- `button { on_click = nameof(handler.myButton_clicked) }` or
- `button { on_click = "myButton_clicked" }`

The low level API definion of the button would be like
```Lua
{
    type = "button",
    name = "myButton"
    tags = {
        mod_name = "MyMod"
        view_name = "MyView"
        on_click = "myButton_clicked"
    }
}
```
