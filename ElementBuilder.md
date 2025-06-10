The ElementBuilder is used to create the GUI from a definition.

Example:

```Lua
local v = createView {
    container = player.gui.screen,
    view_name = "ViewName",
    localization_section="ModName-ViewName", locale=player.locale,

    inline_definition { 
        more_elements { ... }
    }
}
```

| Method | Description |
| --- | --- |
createView | create a new [view](https://github.com/kuxynator/Kux-GuiLib/wiki/View-(concept))
createPart | create a part in an existing view (adds elements into a view)
add | add element definition directly to the gui (as LuaGuiELement.add would do it but with all the advantages of [KuxFAML™](https://github.com/kuxynator/Kux-GuiLib/wiki/KuxFAML))