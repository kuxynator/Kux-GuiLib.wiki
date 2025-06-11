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

## Alias Snippet

```JSON
{
	"ElementBuilder alias": {
		"prefix": "local eb",
		"body": [
			"local eb = KuxGuiLib.require.GuiBuilder.ElementBuilder",
			"local createView, createPart, add, eventof = eb.createView, eb.createPart, eb.add, eb.eventof",
			"local button, camera, checkbox, chooseelembutton, dropdown, emptywidget, entitypreview, flow",
			"\t= eb.button, eb.camera, eb.checkbox, eb.chooseelembutton, eb.dropdown, eb.emptywidget, eb.entitypreview, eb.flow",
			"local frame, label, line, listbox, minimap, progressbar, radiobutton, scrollpane, slider",
			"\t= eb.frame, eb.label, eb.line, eb.listbox, eb.minimap, eb.progressbar, eb.radiobutton, eb.scrollpane, eb.slider",
			"local sprite, spritebutton, switch, tab, tabbedpane, table, textbox, textfield",
			"\t= eb.sprite, eb.spritebutton, eb.switch, eb.tab, eb.tabbedpane, eb.table, eb.textbox, eb.textfield",
			"local window, dialog, stack = eb.window, eb.dialog, eb.stack"
		],
		"description": ""
	}
}
```