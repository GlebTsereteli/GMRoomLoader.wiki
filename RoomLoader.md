`RoomLoader` holds processed room data and handles room loading.

It is a statically initialized constructor that acts as a "global namespace" of sorts and is not designed to make instances of. All methods are to be called as follows: `RoomLoader.action(<arguments>)` - notice the lack of `()` after the constructor name.
> `RoomLoader` is located in the `RoomLoaderMain` script.

# Methods
* [Data Handling](https://github.com/glebtsereteli/GMRoomLoader/wiki/RoomLoader#data-handling)
    * [Initialization](https://github.com/glebtsereteli/GMRoomLoader/wiki/RoomLoader#initialization)
        * [.data_init(room, ...)](https://github.com/glebtsereteli/GMRoomLoader/wiki/RoomLoader#data_initroom----structroomloader)
        * [.data_init_array(rooms)](https://github.com/glebtsereteli/GMRoomLoader/wiki/RoomLoader#data_init_arrayrooms---structroomloader)
        * [.data_init_prefix(prefix)](https://github.com/glebtsereteli/GMRoomLoader/wiki/RoomLoader#data_init_prefixprefix---structroomloader)
    
- Whitelist/Blacklist Layer Filtering
- Loading
    - .load()
    - .load_instances_layer()
    - .load_instances_depth()

# Data Handling

## Initialization
> [!IMPORTANT]
> While GMRoomLoader is designed to be as performant as possible, this part will cost you the most, as it utilizes `room_get_info()` to fetch and process room data for future loading.
> It's best to call these methods at the very start of your game or between levels, hidden behind a transition.

---

#### `.data_init(room, ...)` -> [struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm).[RoomLoader](https://github.com/glebtsereteli/GMRoomLoader-Docs/tree/main?tab=readme-ov-file#roomloader---the-main-interface)
Initializes data for all given rooms.
| Argument | Type | Description |
| ------------- | ------------- | ------------- |
| `room` | [Asset.GMRoom](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Rooms/Rooms.htm) | The room to initialize data for. |
| `...` | [Asset.GMRoom](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Rooms/Rooms.htm) | Another room to initialize data for, supports _any_ amount of arguments. |

#### Example
```js
// Initializes data for rm_level_castle:
RoomLoader.data_init(rm_level_castle);

// Initializes data for rm_level_forest and rm_level_cliffs:
RoomLoader.data_init(rm_level_forest, rm_level_cliffs);
```

---

#### `.data_init_array(rooms)` -> [struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm).[RoomLoader](https://github.com/glebtsereteli/GMRoomLoader-Docs/tree/main?tab=readme-ov-file#roomloader---the-main-interface)
Initializes data for all rooms in the given array.
| Argument | Type | Description |
| ------------- | ------------- | ------------- |
| `rooms` | [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)<[Asset.GMRoom](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Rooms/Rooms.htm)>  | The array of rooms to initialize data for. |

#### Example
```js
// Initializes data for all rooms inside the _rooms array:
var _rooms = [rm_level_cabin, rm_level_alley, rm_level_beach];
RoomLoader.data_init_array(_rooms);
```

---

#### `.data_init_prefix(prefix)` -> [struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm).[RoomLoader](https://github.com/glebtsereteli/GMRoomLoader-Docs/tree/main?tab=readme-ov-file#roomloader---the-main-interface)
Initializes data for all rooms starting with the given prefix.
| Argument | Type | Description |
| ------------- | ------------- | ------------- |
| `prefix` | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The prefix to filter rooms with. |

#### Example
```js
// Initializes data for all rooms starting with "rm_level_":
RoomLoader.data_init_prefix("rm_level_");
```