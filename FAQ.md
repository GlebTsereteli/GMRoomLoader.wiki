### My rooms have instances with Variable Definitions and Creation Code. Does GMRoomLoader support those?
It does! [room_get_info()](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Rooms/room_get_info.htm) provides both of those as scripts and GMRoomLoader calls them when creating instances. 

Though GMRoomLoader's instance execution order differs from what you're used to in GameMaker. Please note the difference as shown in the comparison below and structure your instances accordingly.
| Index  | GameMaker Default | GMRoomLoader | 
| --- | --- | --- |
| 1  | Variable Definitions | Room-defined parameters:<br>`image_xscale` `image_yscale` `image_angle`<br>`image_blend`<br>`image_index` `image_speed` |
| 2  | Optional Variables Struct | Create event |
| 3  | Create event | Variable Definitions |
| 4  | Creation Code | Creation Code |

---
