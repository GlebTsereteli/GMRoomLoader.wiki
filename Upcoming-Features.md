# Description
The following list of ideas includes features that might or might not be introduced in the future.

If you have a feature you'd like to suggest, please open a [New Issue](https://github.com/glebtsereteli/GMRoomLoader/issues/new) with the `feature request` flag.

# Features

## Library
* Throwing errors.
* `.data_is_initialized(room)`.
* Verbose `RoomLoaderFlags(flags)` fluent interface constructor to build flags without bitwise math.
* `.load_tilemap_merged(room, x, y, layer_name, existing_layer_name)` method for loading tilemaps and merging them into existing Tile layers.
* Filter/Effect layers support.
* In-layer Filters/Effects support.
* Cache room data on disk to avoid initialization on every startup. Compare hashes, only re-initialize data if room contents have changed since last cache.
* Loading rooms mirrored/flipped.
* Loading rooms rotated.
* Loading rooms over multiple frames.
* `.room_goto_instant()` - a fake instantaneous (no waiting until the next frame) room changing function. YAL's idea.

## Demo
* Multiple examples with ImGui controls and info.

## Docs
* Migrate to VitePress.
* Short description for biwsise flags.



