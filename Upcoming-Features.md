# Description
The following list of ideas includes features that might or might not be introduced in the future.

If you have a feature you'd like to suggest, please open a [New Issue](https://github.com/glebtsereteli/GMRoomLoader/issues/new) with the `feature request` flag.

# Features

## Library
* Logging.
* Instance config macros: `ROOMLOADER_INSTANCE_USE_ROOM_PARAMS`, `ROOMLOADER_INSTANCE_USE_VARDEFS`, `ROOMLOADER_INSTANCE_RUN_CREATION_CODE`.
* Verbose `RoomLoaderFlags(flags)` fluent interface constructor to build flags without bitwise math.
* Filter/Effect layers support.
* In-layer Filters/Effects support.
* Cache room data on disk to avoid initialization on every startup. Compare hashes, only re-initialize data if room contents have changed since last cache.
* Loading rooms mirrored/flipped.
* Loading rooms rotated.
* Loading rooms over multiple frames.

## Supporting
* Demo: multiple examples with ImGui controls and info.
* Docs: migrate to VitePress.



