Welcome to the Kux-GuiLib wiki!

Kux-GuiLib is a [Factorio library mod](https://mods.factorio.com/mod/Kux-GuiLib) used to build Factorio GUIs with little effort and good maintainability.

## Main Features
- clear code (declarative, nested DSL ⇒ [KuxFaml](https://github.com/kuxynator/Kux-GuiLib/wiki/KuxFaml)™)
- event handling per element (scoped, declarative, SRP-aligned)

## Recommended Topics
- [KuxFaml™](https://github.com/kuxynator/Kux-GuiLib/wiki/KuxFaml)
- [Elements](https://github.com/kuxynator/Kux-GuiLib/wiki/Elements)
- [Beginner-Tutorial](https://github.com/kuxynator/Kux-GuiLib/wiki/Beginner-Tutorial)

## Basic Usage

```Lua
KuxGuiLib = require("__Kux-GuiLib__/lib/init")
GuiEventDistributor = KuxGuiLib.require.GuiEventDistributor
ElementBuilder = KuxGuiLib.require.GuiBuilder.ElementBuilder
...
```
see: [GuiEventDistributor](https://github.com/kuxynator/Kux-GuiLib/wiki/GuiEventDistributor), [ElementBuilder](https://github.com/kuxynator/Kux-GuiLib/wiki/ElementBuilder)
