All [GuiElementType](https://lua-api.factorio.com/latest/concepts/GuiElementType.html) are supported. with the advantage that each type is a separate object. with separate documentation and the really available attributes. The original names are largely retained, "-" chars replaced to be Lua compatible.

| Element | Description |
| --- | --- |
button | A clickable element. Relevant event: on_gui_click
spritebutton | A button that displays a sprite rather than text. Relevant event: on_gui_click ["sprite-button"]
checkbox | A clickable element with a check mark that can be turned off or on. Relevant event: on_gui_checked_state_changed
flow | An invisible container that lays out its children either horizontally or vertically.
frame | A non-transparent box that contains other elements. It can have a title (set via the caption attribute). Just like a flow, it lays out its children either horizontally or vertically. Relevant event: on_gui_location_changed
label | A piece of text.
line | A horizontal or vertical separation line.
progressbar | A partially filled bar that can be used to indicate progress.
table | An invisible container that lays out its children in a specific number of columns. The width of each column is determined by the widest element it contains.
textfield | A single-line box the user can type into. Relevant events: on_gui_text_changed, on_gui_confirmed
radiobutton | An element that is similar to a checkbox, but with a circular appearance. Clicking a selected radio button will not unselect it. Radio buttons are not linked to each other in any way. Relevant event: on_gui_checked_state_changed
sprite" | An element that shows an image.
scrollpane | An invisible element that is similar to a flow, but has the ability to show and use scroll bars. ["scroll-pane"]
dropdown | A drop-down containing strings of text. Relevant event: on_gui_selection_state_changed ["drop-down"]
listbox | A list of strings, only one of which can be selected at a time. Shows a scroll bar if necessary. Relevant event: on_gui_selection_state_changed ["list-box"]
camera | A camera that shows the game at the given position on the given surface. It can visually track an entity that is set after the element has been created.
"choose-elem-button" | A button that lets the player pick from a certain kind of prototype, with optional filtering. Relevant event: on_gui_elem_changed
textbox | A multi-line textfield. Relevant event: on_gui_text_changed ["text-box"]
slider | A horizontal number line which can be used to choose a number. Relevant event: on_gui_value_changed
minimap | A minimap preview, similar to the normal player minimap. It can visually track an entity that is set after the element has been created.
entitypreview | A preview of an entity. The entity has to be set after the element has been created. ["entity-preview"]
emptywidget | An empty element that just exists. The root GUI elements screen and relative are empty-widgets. ["empty-widget"]
tabbedpane | A collection of tabs and their contents. Relevant event: on_gui_selected_tab_changed ["tabbed-pane"]
tab | A tab for use in a tabbed-pane.
switch | A switch with three possible states. Can have labels attached to either side. Relevant event: on_gui_switch_state_changed
| | |
window | A complete definition for a top-level window
dialog | A complete definition for a top-level dialog
stack | A flow with `direction="vertical"` by default

"button"	
A clickable element. Relevant event: [on_gui_click](https://lua-api.factorio.com/latest/events.html#on_gui_click)

"sprite-button"	
A button that displays a sprite rather than text. Relevant event: [on_gui_click](https://lua-api.factorio.com/latest/events.html#on_gui_click)

"checkbox"	
A clickable element with a check mark that can be turned off or on. Relevant event: [on_gui_checked_state_changed](https://lua-api.factorio.com/latest/events.html#on_gui_checked_state_changed)

"flow"	
An invisible container that lays out its children either horizontally or vertically.

"frame"	
A non-transparent box that contains other elements. It can have a title (set via the caption attribute). Just like a flow, it lays out its children either horizontally or vertically. Relevant event: [on_gui_location_changed](https://lua-api.factorio.com/latest/events.html#on_gui_location_changed)

"label"	
A piece of text.

"line"	
A horizontal or vertical separation line.

"progressbar"	
A partially filled bar that can be used to indicate progress.

"table"	
An invisible container that lays out its children in a specific number of columns. The width of each column is determined by the widest element it contains.

"textfield"	
A single-line box the user can type into. Relevant events: [on_gui_text_changed](https://lua-api.factorio.com/latest/events.html#on_gui_text_changed), [on_gui_confirmed](https://lua-api.factorio.com/latest/events.html#on_gui_confirmed)

"radiobutton"	
An element that is similar to a checkbox, but with a circular appearance. Clicking a selected radio button will not unselect it. Radio buttons are not linked to each other in any way. Relevant event: [on_gui_checked_state_changed](https://lua-api.factorio.com/latest/events.html#on_gui_checked_state_changed)

"sprite"	
An element that shows an image.

"scroll-pane"	
An invisible element that is similar to a flow, but has the ability to show and use scroll bars.

"drop-down"	
A drop-down containing strings of text. Relevant event: [on_gui_selection_state_changed](https://lua-api.factorio.com/latest/events.html#on_gui_selection_state_changed)

"list-box"	
A list of strings, only one of which can be selected at a time. Shows a scroll bar if necessary. Relevant event: [on_gui_selection_state_changed](https://lua-api.factorio.com/latest/events.html#on_gui_selection_state_changed)

"camera"	
A camera that shows the game at the given position on the given surface. It can visually track an [entity](https://lua-api.factorio.com/latest/classes/LuaGuiElement.html#entity) that is set after the element has been created.

"choose-elem-button"	
A button that lets the player pick from a certain kind of prototype, with optional filtering. Relevant event: [on_gui_elem_changed](https://lua-api.factorio.com/latest/events.html#on_gui_elem_changed)

"text-box"	
A multi-line textfield. Relevant event: [on_gui_text_changed](https://lua-api.factorio.com/latest/events.html#on_gui_text_changed)

"slider"	
A horizontal number line which can be used to choose a number. Relevant event: [on_gui_value_changed](https://lua-api.factorio.com/latest/events.html#on_gui_value_changed)

"minimap"	
A minimap preview, similar to the normal player minimap. It can visually track an [entity](https://lua-api.factorio.com/latest/classes/LuaGuiElement.html#entity) that is set after the element has been created.

"entity-preview"	
A preview of an entity. The [entity](https://lua-api.factorio.com/latest/classes/LuaGuiElement.html#entity) has to be set after the element has been created.

"empty-widget"	
An empty element that just exists. The root GUI elements screen and relative are empty-widgets.

"tabbed-pane"	
A collection of tabs and their contents. Relevant event: [on_gui_selected_tab_changed](https://lua-api.factorio.com/latest/events.html#on_gui_selected_tab_changed)

"tab"	
A tab for use in a tabbed-pane.

"switch"	
A switch with three possible states. Can have labels attached to either side. Relevant event: [on_gui_switch_state_changed](https://lua-api.factorio.com/latest/events.html#on_gui_switch_state_changed)