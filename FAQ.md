### 📍 How do I update to the latest version of GMRoomLoader?
1) Delete the `GMRoomLoader` folder from your project.
2) Repeat points 1 and 2 from [Getting Started](https://github.com/glebtsereteli/GMRoomLoader/wiki#getting-started).
3) You're all set!
> [!Important]
> If you've changed any config macros in the `RoomLoaderConfig`, make sure to copy the script contents before deleting the `GMRoomLoader` folder and paste them back in after importing the new version.

---

### 📍 I'm loading a room using [RoomLoader](https://github.com/glebtsereteli/GMRoomLoader/wiki/RoomLoader()-static-constructor-%E2%80%90-main-interface)'s [.load()](https://github.com/glebtsereteli/GMRoomLoader/wiki/RoomLoader()-static-constructor-%E2%80%90-main-interface#-loadroom-x-y-originroomloader_default_origin-flagsroomloader_default_flags---structroomloaderreturndata-or-undefined) method and everything works fine, but loaded layers appear behind the existing layers in the room. How can I fix that?
Mind your depth! GMRoomLoader creates room layers at the exact depths assigned in the Room Editor. If the room you're loading other rooms into has a few layers, make sure to manage their depths in a way to be either in front or behind loaded layers, depending on your use case.

---

### 📍 My rooms have instances with Variable Definitions and Creation Code. Does GMRoomLoader support those?
It does! [room_get_info()](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Rooms/room_get_info.htm) provides both as scripts for GMRoomLoader to use. 
> [!Note]
> The execution order follows GameMaker's default and is structured like this:
> 1) Room-defined parameters + Variable Definitions (mixed in a single pre-create struct).
> 2) Create event.
> 3) Creation Code.