# Description
The following list of ideas includes features that might or might not be introduced in the future.

If you have a feature you'd like to suggest, please open a [New Issue](https://github.com/glebtsereteli/GMRoomLoader/issues/new) with the `feature request` flag.

# Features

## Library
* Logging.
* Verbose `RoomLoaderFlags(flags)` fluent interface constructor to build flags without bitwise math.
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
* Mention what's currently loaded by [RoomLoader](https://github.com/glebtsereteli/GMRoomLoader/wiki/RoomLoader()-static-constructor-%E2%80%90-main-interface)'s [.load()](https://github.com/glebtsereteli/GMRoomLoader/wiki/RoomLoader()-static-constructor-%E2%80%90-main-interface#-loadroom-x-y-originroomloader_default_origin-flagsroomloader_default_flags---structroomloaderreturndata-or-undefined) method.
* Short description for biwsise flags.



