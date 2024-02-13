# Description

The following config macros can be used to customize various `RoomLoader` behaviors.
> Config Macros are located in the `RoomLoaderConfig` script.

# Macros

| Macro | Type | Default Value | Description |
| ------------- | ------------- | ------------- | ------------- |
| `ROOMLOADER_LAYER_PREFIX` | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) | `"__roomloader__"`  | String prefix added to [RoomLoader](https://github.com/glebtsereteli/GMRoomLoader/wiki/RoomLoader()-static-constructor-%E2%80%90-main-interface)-created layers. |
| `ROOMLOADER_DEFAULT_ORIGIN` | [Enum](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Variables/Constants.htm#:~:text=get%20an%20error.-,Enums,-An%20enum%20is) | `ROOMLOADER_ORIGIN.TOP_LEFT` | Default origin used by [RoomLoader](https://github.com/glebtsereteli/GMRoomLoader/wiki/RoomLoader()-static-constructor-%E2%80%90-main-interface)'s [load methods](https://github.com/glebtsereteli/GMRoomLoader/wiki/RoomLoader()-static-constructor-%E2%80%90-main-interface#%E2%84%B9%EF%B8%8F-loading). |
| `ROOMLOADER_DEFAULT_FLAGS` | [Enum](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Variables/Constants.htm#:~:text=get%20an%20error.-,Enums,-An%20enum%20is) | `ROOMLOADER_FLAG.CORE` | Default flags used by [RoomLoader](https://github.com/glebtsereteli/GMRoomLoader/wiki/RoomLoader()-static-constructor-%E2%80%90-main-interface)'s [.load()](https://github.com/glebtsereteli/GMRoomLoader/wiki/RoomLoader()-static-constructor-%E2%80%90-main-interface#-loadroom-x-y-originroomloader_default_origin-flagsroomloader_default_flags---structroomloaderreturndata-or-undefined) method. |
| `ROOMLOADER_SEQUENCES_PAUSE` | [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm#:~:text=Real%20Numbers-,Boolean,-Strings) | `false` | Whether to pause loaded sequences (`true`) or not (`false`). |
| `ROOMLOADER_PARTICLE_SYSTEMS_STEPS`  | [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm#:~:text=of%20the%20following%3A-,Real%20Numbers,-Boolean) | `0` | Steps to progress loaded particle systems by. <br>**NOTE:** this will affect loading performance. |
| `ROOMLOADER_ROOM_RUN_CREATION_CODE` | [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm#:~:text=Real%20Numbers-,Boolean,-Strings) | `true` | Whether to run the loaded rooms' [Creation Code](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Room_Properties/Room_Properties.htm#:~:text=then%20add%20the-,Room%20Creation%20Code,-%2C%20should%20you%20require) (`true`) or not (`false`). |