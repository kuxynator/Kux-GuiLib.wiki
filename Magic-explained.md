## Events

Event handler can be a) assigned or are b) auto detected

a) **element attributes** are equal to the event names which can be shortened.  
"gui" can be removed, or all words between first and last word.  

on_gui_elem_changed -> on_elem_changed -> on_changed  

`args.on_gui_elem_changed = eventof(handler.on_myText_changed)` same as  
`args.on_elem_changed = eventof(handler.on_myText_changed)` same as  
`args.on_changed = eventof(handler.on_myText_changed)` 

b) **event handler** are automatically searched if no element attribute is specified.  
The nane is composed of “on_” &lt;element-name> &lt;suffix>  
myButton on_gui_click -> `function on_myButton_clicked(e)`

### Supported mappings

event | handler suffix | element name
--- | --- | ---
on_gui_click | _click, _clicked | on_gui_click,on_<elem-name>_clicked, on_click
on_gui_elem_changed | _changed | on_gui_elem_changed, on_elem_changed, on_changed
on_gui_checked_state_changed | _changed | on_gui_checked_state_changed, on_checked_state_changed,on_changed
on_gui_selection_state_changed | _changed | on_gui_selection_state_changed, on_selection_state_changed, on_changed
on_gui_text_changed | _changed | on_gui_text_changed, on_text_changed, on_changed
on_gui_value_changed | _changed | on_gui_value_changed, on_value_changed,on_changed
on_gui_location_changed | _changed | on_gui_location_changed, on_location_changed, on_changed
on_gui_confirmed | _confirmed | on_gui_confirmed, on_confirmed
on_gui_opened | _opened | on_gui_opened, on_opened
on_gui_closed | _closed | on_gui_closed, on_closed
on_gui_selected_tab_changed | _changed | on_gui_selected_tab_changed, on_changed
on_gui_switch_state_changed | _changed | on_gui_switch_state_changed, on_changed
on_gui_hover | _hover | on_gui_hover, on_hover
on_gui_leave | _leave | on_gui_leave, on_leave

### Strict mode

if the “Strict” mode has been activated, all events must be declared with their full name. no more magic but faster.
