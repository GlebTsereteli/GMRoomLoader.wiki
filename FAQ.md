### 📍 I'm loading a room using [RoomLoader](https://github.com/glebtsereteli/GMRoomLoader/wiki/RoomLoader()-static-constructor-%E2%80%90-main-interface)'s [.load()](https://github.com/glebtsereteli/GMRoomLoader/wiki/RoomLoader()-static-constructor-%E2%80%90-main-interface#-loadroom-x-y-originroomloader_default_origin-flagsroomloader_default_flags---structroomloaderreturndata) method and everything works fine, but loaded layers appear behind the existing layers in the room. How can I fix that?
Mind your depth! GMRoomLoader creates room layers at the exact depths assigned in the Room Editor. If the room you're loading other rooms into has a few layers, make sure to manage their depths in a way to be either in front or behind loaded layers, depending on your use case.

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

---

### 📍 What is this `thing.a().b().c()...` syntax I'm seeing in some of the examples? How does that work?
That is a [Fluent Interface](https://en.wikipedia.org/wiki/Fluent_interface) - a design pattern that allows chaining methods by returning [self](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Instance_Keywords.htm#:~:text=issues%20later%20on.-,self,-Keyword) from each. Here's a quick example:
```js
// Simple class with 3 self-returning methods:
function Class() constructor {
    static a = function() {
        // ...
        return self;	
    };
    static b = function() {
        // ...
        return self;
    };
    static c = function() {
        // ...
        return self;
    };
}

// .a(), .b() and .c() all return self, meaning class ends up holding the struct reference created by new Class():
class = new Class().a().b().c(); 
}
```

