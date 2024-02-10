# Description
`RoomLoader` is GMRoomLoader's main interface. It handles data initialization, removal, layer filtering and, of course, room loading.

It is a statically initialized constructor that acts as a "global namespace" of sorts and is not designed to make instances of. All methods are to be called as follows: `RoomLoader.action(<arguments>)` - notice the lack of `()` after the constructor name.
> `RoomLoader` is located in the `RoomLoaderMain` script.

# Methods
* [Data Handling](https://github.com/glebtsereteli/GMRoomLoader/wiki/RoomLoader#data-handling)
    * [Initialization](https://github.com/glebtsereteli/GMRoomLoader/wiki/RoomLoader#%E2%84%B9%EF%B8%8F-initialization)
        * [.data_init(room, ...)](https://github.com/glebtsereteli/GMRoomLoader/wiki/RoomLoader#-data_initroom----structroomloader)
        * [.data_init_array(rooms)](https://github.com/glebtsereteli/GMRoomLoader/wiki/RoomLoader#-data_init_arrayrooms---structroomloader)
        * [.data_init_prefix(prefix)](https://github.com/glebtsereteli/GMRoomLoader/wiki/RoomLoader#-data_init_prefixprefix---structroomloader)
    * [Removal](https://github.com/glebtsereteli/GMRoomLoader/wiki/RoomLoader#%E2%84%B9%EF%B8%8F-removal)
        * [.data_remove(room, ...)](https://github.com/glebtsereteli/GMRoomLoader/wiki/RoomLoader#-data_removeroom----structroomloader)
        * [.data_remove_array(rooms)](https://github.com/glebtsereteli/GMRoomLoader/wiki/RoomLoader#-remove_arrayrooms---structroomloader)
        * [.data_remove_prefix(prefix)](https://github.com/glebtsereteli/GMRoomLoader/wiki/RoomLoader#-data_remove_prefixprefix---structroomloader)
        * [.data_clear()](https://github.com/glebtsereteli/GMRoomLoader/wiki/RoomLoader#-data_clear---structroomloader)
- Whitelist/Blacklist Layer Filtering
- Loading
    - .load()
    - .load_instances_layer()
    - .load_instances_depth()

# Data Handling

## ℹ️ Initialization
> [!IMPORTANT]
> While GMRoomLoader is designed to be as performant as possible, this part will cost you the most, as it utilizes `room_get_info()` to fetch and process room data for future loading.
> It's best to call these methods _at the very start of your game_, or if you're working with large volumes and need to load/unload data throughout the game - _between levels, hidden behind a transition/loading screen_.

#### 🔶 `.data_init(room, ...)` -> [struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm).[RoomLoader](https://github.com/glebtsereteli/GMRoomLoader-Docs/tree/main?tab=readme-ov-file#roomloader---the-main-interface)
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

#### 🔶 `.data_init_array(rooms)` -> [struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm).[RoomLoader](https://github.com/glebtsereteli/GMRoomLoader-Docs/tree/main?tab=readme-ov-file#roomloader---the-main-interface)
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

#### 🔶 `.data_init_prefix(prefix)` -> [struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm).[RoomLoader](https://github.com/glebtsereteli/GMRoomLoader-Docs/tree/main?tab=readme-ov-file#roomloader---the-main-interface)
Initializes data for all rooms starting with the given prefix.
| Argument | Type | Description |
| ------------- | ------------- | ------------- |
| `prefix` | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The prefix to filter rooms with. |

#### Example
```js
// Initializes data for all rooms starting with "rm_level_":
RoomLoader.data_init_prefix("rm_level_");
```

---

## ℹ️ Removal
Even though the packaged room data doesn't take _too much_ space, you still might want to unload it for rooms that are no longer needed. The following methods follow the [initialization](https://github.com/glebtsereteli/GMRoomLoader/wiki/RoomLoader#initialization) structure and remove packaged data from `RoomLoader`'s internal data pool.

#### 🔶 `.data_remove(room, ...)` -> [struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm).[RoomLoader](https://github.com/glebtsereteli/GMRoomLoader-Docs/tree/main?tab=readme-ov-file#roomloader---the-main-interface)
Removes data for all (initialized) given rooms.
| Argument | Type | Description |
| ------------- | ------------- | ------------- |
| `room` | [Asset.GMRoom](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Rooms/Rooms.htm) | The room to remove data for. |
| `...` | [Asset.GMRoom](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Rooms/Rooms.htm) | Another room to remove data for, supports  _any_ amount of arguments. |

#### Example
```js
// Removes data for rm_level_castle:
RoomLoader.data_remove(rm_level_castle);

// Removes data for rm_level_forest and rm_level_cliffs:
RoomLoader.data_remove(rm_level_forest, rm_level_cliffs);
```

#### 🔶 `.remove_array(rooms)` -> [struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm).[RoomLoader](https://github.com/glebtsereteli/GMRoomLoader-Docs/tree/main?tab=readme-ov-file#roomloader---the-main-interface)
Removes data for all (initialized) rooms in the given array.
| Argument | Type | Description |
| ------------- | ------------- | ------------- |
| `rooms` | [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)<[Asset.GMRoom](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Rooms/Rooms.htm)>  | The array of rooms to remove data for. |

#### Example
```js
// Removes data for all rooms inside the _rooms array:
var _rooms = [rm_level_cabin, rm_level_alley, rm_level_beach];
RoomLoader.data_remove_array(_rooms);
```

#### 🔶 `.data_remove_prefix(prefix)` -> [struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm).[RoomLoader](https://github.com/glebtsereteli/GMRoomLoader-Docs/tree/main?tab=readme-ov-file#roomloader---the-main-interface)
Removes data for all (initialized) rooms starting with the given prefix.
| Argument | Type | Description |
| ------------- | ------------- | ------------- |
| `prefix` | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The prefix to filter rooms with. |

#### Example
```js
// Removes data for all rooms starting with "rm_level_":
RoomLoader.data_remove_prefix("rm_level_");
```

#### 🔶 `.data_clear()` -> [struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm).[RoomLoader](https://github.com/glebtsereteli/GMRoomLoader-Docs/tree/main?tab=readme-ov-file#roomloader---the-main-interface)
Removes all initialized room data.

#### Example
```js
RoomLoader.data_clear();
```