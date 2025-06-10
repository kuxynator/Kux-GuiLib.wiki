A view is a part of the GUI with its own management. E.g. a top-level frame with its chidren. Views can have sub-views, e.g. the content anf scroll-pane or a tab. Any LuaGuiElment can be a view.

The view properties are stored in `LuaGuiElment.tags`

| Attibute | Description |
| --- | --- |
mod_name | The mod name (faster as using `get_mod()`)
view_name | The name of the view.
parent_view_name | The name of the parent view.
path | The full path of the element.
path_dic | Dictionary of all (named) elements with there paths.
view_dic | Dictionary of all sub-views with there paths.
