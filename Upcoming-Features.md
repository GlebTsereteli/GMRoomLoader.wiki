# Description
The following list of ideas includes features that might or might not be introduced in the future.

If you have a feature you'd like to suggest, please open a [New Issue](https://github.com/glebtsereteli/GMRoomLoader/issues/new) with the `feature` label.

# Features

## Library
* Debug view with initialized rooms display, screenshots and customizable loading.
* Option to merge loaded tile layers with existing layers for `RoomLoader.load()`. On a config, default to `false`.
* `RoomLoader.load_tilemap_into(room, x, y, layer_name, host_layer, host_tilemap)` method for loading tilemaps and merging them into existing Tile layers.
* Function for screenshotting all rooms and exporting them.
* Loading rooms over time.
    * `RoomLoader.load_over_time()` - spread layer loading across multiple frames.
    * Instances.
        * `RoomLoader.load_instances_<layer/depth>_overnframes()`.
        * `RoomLoader.load_instances_<layer/depth>_nperframe()`.
* Filter/Effect layers support.
* In-layer Filters/Effects support.
* Loading rooms mirrored/flipped.
* Loading rooms rotated.
* Cache room data on disk to avoid initialization on every startup. Compare hashes, only re-initialize data if room contents have changed since last cache.

## Demo
* Multiple examples with ImGui controls and info.
* Examples.
    * Procedural generation.
    * UI layouts.
    * Level selection.
    * Drag'n'drop map.
    * Endless runner.

## Docs
* Migrate to [VitePress](https://vitepress.dev/).
* Short description for biwsise flags.