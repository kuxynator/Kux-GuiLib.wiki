**KuxFaml**™ is a fluent application markup languange for Factorio.
You can easily create hierarchical GUI templates. 
KuxFaml™ is designed to create compact code to keep the overview even in more complex GUIs.


Example:

```Lua
dialog { name = "fact_clipboard_dialog", on_closed = nameof(this.on_closed),
    stack {
        textfield { name = "dialog_text"},
	label { caption = {loc.dialog_hint} },
    },
    flow {
        button { caption = {loc.close}, on_click = nameof(this.closed_clicked) }
    }
}
```

- 100% Lua compatible code
- All known [Elements](https://github.com/kuxynator/Kux-GuiLib/wiki/Elements) and a few additional
- All available LuaGuiElement and LuaStyle attributes available in the same definition
- With hierarchical styles you can easily group and reuse all attributes (not only those in LuaStyle)
- Assignable event handlers for exact one specific GUI element. No need to use global events and complex filtering.
- Element specific code completion, type checking (using LuaLS annotations)




