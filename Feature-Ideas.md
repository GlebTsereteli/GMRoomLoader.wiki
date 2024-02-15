# Description
The following list of ideas includes features that might or might not be introduced in the future.

If you have a feature you'd like to suggest, please open a [New Issue](https://github.com/glebtsereteli/GMRoomLoader/issues/new) with the `feature request` flag assigned.

# Feature Ideas
* Logging and throwing errors.
* [RoomLoaderReturnData](https://github.com/glebtsereteli/GMRoomLoader/wiki/RoomLoaderReturnData()-constructor-%E2%80%90-returned-data-handler) - layer getters.
* Alternative Instance Variable Definitions execution order tied to config macro.
  * Post-Create - faster.
  * Pre-Create - slower.
* Verbose `RoomLoaderFlags(flags)` fluent interface constructor to build flags without bitwise math.
* Demo: multiple examples with ImGui controls and info.
* Filter/Effect layers support.
* In-layer Filters/Effects support.
* `.take_screenshot(room)`. A method to generate room thumbnails at runtime.
* Cache room data on disk to avoid initialization on every startup. Compare hashes, only re-initialize data if room contents have changed since last cache.
* Instance callbacks tied to object index.
* Loading rooms mirrored and/or flipped.
* Loading rooms rotated.
* Loading rooms over multiple steps.


