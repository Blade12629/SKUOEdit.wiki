### This is simply a list of implement/ed stuff

## Planned/WIP
* More mapping tools, such as:
  * Randomized tileid brush
  * Randomized height brush
  * User-defined brushes
* Region editor (to edit/create regions for ServUO)
* Spawn editor (to edit/create spawners for ServUO)
* Allow going to specific coordinates

* Hotkeys:
  * Create hotkeys
    * Mapping tools
    * Tile Browser
    * Saving
    * Goto position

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
  * Queue to undo/redo actions (Ctrl+Z, Ctrl+Y)
  * Resizing of current selection area size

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

* Statics:
  * There are quite some statics already available but much more will come over time, pretty tedious process so it will take time, help is appreciated there

## Preview Img (10.10.2021)
![](https://cdn.discordapp.com/attachments/791095340916277249/896663449432629298/unknown.png)