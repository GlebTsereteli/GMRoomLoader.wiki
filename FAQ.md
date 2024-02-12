### 📍 I'm loading a room using RoomLoader's .load() method and everything works fine, but loaded layers appear behind the already existing layers in the room. How can I fix that?
Mind your depth! GMRoomLoader will create room layers at the exact depths assigned to them in the Room Editor. So if the room you're loading other rooms into already has a few layers, make sure to manage their depths in a way for the loaded layers to be either in front or behind them, depending on your exact use case.

---

### 📍 My rooms have instances with Variable Definitions and Creation Code. Does GMRoomLoader support those?
It does! [room_get_info()](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Rooms/room_get_info.htm) provides both as scripts and GMRoomLoader calls them when creating instances.

❗ Though keep in mind - GMRoomLoader's instance execution order differs from what you're used to in GameMaker. Please note the differences shown in the table below and structure your instances accordingly.
| Order | GameMaker Default | GMRoomLoader | 
| --- | --- | --- |
| 1  | Variable Definitions | Room-defined parameters:<br>`image_xscale` `image_yscale` `image_angle`<br>`image_blend`<br>`image_index` `image_speed` |
| 2  | Optional Variables Struct | Create event |
| 3  | Create event | Variable Definitions |
| 4  | Creation Code | Creation Code |

