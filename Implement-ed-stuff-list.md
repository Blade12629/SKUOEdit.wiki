### This is simply a list of implement/ed stuff

## Planned/WIP
* More mapping tools, such as:
  * Randomized tileid brush
  * Randomized height brush
  * User-defined brushes
* Allow resizing of current selection area size
* Region editor (to edit/create regions for ServUO)
* Spawn editor (to edit/create spawners for ServUO)
* Optimization of code speed and quality
* Code and user documentation
* Allow going to specific coordinates

* Hotkeys:
  * Create hotkeys
    * Mapping tools
    * Tile Browser
    * Saving
    * Goto position

* Queue to undo/redo actions (Ctrl+Z, Ctrl+Y)
* Maybe a server so users could synchronize actions and let multiple people work on the same map at once?
  * Can be implemented last, only requires adding hooks into Game/EditorInput.cs

* Statics:
  * Static model builder (so we can easly build 3d models out of UO static images)
    * Will be super simple, anyone will be able to use it even without knowing any 3d tools :)
  * Loading of statics
  * Figuring out an efficient way to spawn statics without using one gameobject per static
    * Idea: create one mesh per X*X area, cache static positions with vertex index start

* I think there is no need to increase or lower the size of the currently rendered area, so will will leave it as it is
  * This does not affect the map size (you can even go with a mapsize of 8x8) (currently rendered size is 32 * 32 * 3)

## Implemented

* Map related:
  * Support of any map sizes dividable by 8 (e.g.:  8x8, 8x32, 32x8, 8192x8096, 4068x7552 etc.)
  * Loading/saving
    * UOP
    * MUL
  * Convert (load) map from image
    * BMP
  * Unloading current map
  * Generating maps from scratch of any size

* Map modding related:
  * Change tile/point heights
  * Change tile id's

* Rendering related:
  * Map grid
  * Rendering of currently selected tile

* Control related:
  * Camera rotation + movement
  * Speedup camera movement by holding left shift

* UI Related:
  * Tilebrowser
  * Minimap
  * FPS display
  * X/Z position display
  * Map modding toolsw
  * Modify current tool height value
  * Modify current tool tileid

## Preview Img (10.10.2021)
![](https://cdn.discordapp.com/attachments/791095340916277249/896663449432629298/unknown.png)