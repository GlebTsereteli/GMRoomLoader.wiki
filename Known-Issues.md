# Current

#### ⚠️ Sprite element data provides wrong `image_yscale` values - `image_xscale` is used for both.
* [Bug report](https://github.com/YoYoGames/GameMaker-Bugs/issues/2576).
* Fixed in [2024.2 Beta](https://github.com/YoYoGames/GameMaker-Bugs/milestone/7).
* `image_yscale` will be ignored until the Monthly 2024.2 release.

#### ⚠️ Given the current execution order of [RoomLoader](https://github.com/glebtsereteli/GMRoomLoader/wiki/RoomLoader()-static-constructor-%E2%80%90-main-interface)'s main [.load()](https://github.com/glebtsereteli/GMRoomLoader/wiki/RoomLoader()-static-constructor-%E2%80%90-main-interface#-loadroom-x-y-originroomloader_default_origin-flagsroomloader_default_flags---structroomloaderreturndata-or-undefined) method (layer, elements, layer, elements...), loaded instances might not be able to target other loaded layers.
* Investigating...

# Fixed
