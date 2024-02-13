# Description

[RoomLoader](https://github.com/glebtsereteli/GMRoomLoader/wiki/RoomLoader()-static-constructor-%E2%80%90-main-interface)'s [.load()](https://github.com/glebtsereteli/GMRoomLoader/wiki/RoomLoader()-static-constructor-%E2%80%90-main-interface#-loadroom-x-y-originroomloader_default_origin-flagsroomloader_default_flags---structroomloaderreturndata-or-undefined), [.load_instances_layer()](https://github.com/glebtsereteli/GMRoomLoader/wiki/RoomLoader()-static-constructor-%E2%80%90-main-interface#-load_instances_layerroom-x-y-layer-originroomloader_default_origin---arrayidinstance-or-undefined) and [.load_instances_depth()](https://github.com/glebtsereteli/GMRoomLoader/wiki/RoomLoader()-static-constructor-%E2%80%90-main-interface#-load_instances_depthroom-x-y-depth-originroomloader_default_origin---arrayidinstance-or-undefined) methods come with optional [origin](https://github.com/glebtsereteli/GMRoomLoader/wiki/Enums#roomloader_origin) and [flags](https://github.com/glebtsereteli/GMRoomLoader/wiki/Enums#roomloader_flag) enum arguments.
> Enums are located in the `RoomLoaderEnums` script.

# Enums

## `ROOMLOADER_ORIGIN`
`ROOMLOADER_ORIGIN` dictates the origin to load the given room at. This follows GameMaker's sprite origin layout.

### Members
| Member | Description|
| ------------- | ------------- |
| `TOP_LEFT` | Used by default via the [ROOMLOADER_DEFAULT_ORIGIN](https://github.com/glebtsereteli/GMRoomLoader/wiki/Configuration#:~:text=ROOMLOADER_DEFAULT_ORIGIN) config macro. |
| `TOP_CENTER` | - |
| `TOP_RIGHT` | - |
| `MIDDLE_LEFT` | - |
| `MIDDLE_CENTER` | - |
| `MIDDLE_RIGHT` | - |
| `BOTTOM_LEFT` | - |
| `BOTTOM_CENTER` | - |
| `BOTTOM_RIGHT` | - |

### Example
```js
// Loads the Spider boss fight centered in the room on the "Boss" layer:
var _x = (room_width / 2);
var _y = (room_height / 2);
RoomLoader.load_instances_layer(rm_boss_spider, _x, _y, "Boss", ROOMLOADER_ORIGIN.MIDDLE_CENTER);
```

## `ROOMLOADER_FLAG`
`ROOMLOADER_FLAG` holds bitwise flags used for filtering room elements when [.load()](https://github.com/glebtsereteli/GMRoomLoader/wiki/RoomLoader()-static-constructor-%E2%80%90-main-interface#-loadroom-x-y-originroomloader_default_origin-flagsroomloader_default_flags---structroomloaderreturndata-or-undefined)ing rooms. These can be used individually or combined together using the bitwise OR operator.

### Members
| Name  | Description |
| ------------- | ------------- |
| `NONE` | Doesn't load anything. |
| `INSTANCES` | Loads Instances from Instance layers. |
| `TILEMAPS` | Loads Tilemaps from Tile layers. |
| `SPRITES` | Loads Sprites from Asset layers. |
| `PARTICLE_SYSTEMS` | Loads Particle Systems from Asset layers. |
| `SEQUENCES` | Loads Sequences from Asset layers. |
| `BACKGROUNDS` | Loads Backgrounds from Background layers. |
| `CORE` | Includes `INSTANCES`, `SPRITES` and `TILEMAPS`. <br>Used by default via the [ROOMLOADER_DEFAULT_FLAGS](https://github.com/glebtsereteli/GMRoomLoader/wiki/Configuration#:~:text=ROOMLOADER_DEFAULT_FLAGS) config macro. |
| `EXTENDED` | Includes `PARTICLE_SYSTEMS`, `SEQUENCES` and `BACKGROUNDS`. |
| `ALL` | Includes `CORE` and `EXTENDED`. |

### Example
```js
// Loads rm_chunk_easy_01's Tilemaps:
RoomLoader.load(rm_chunk_easy_01, some_x, some_y, some_origin, ROOMLOADER_FLAG.TILEMAPS);

// Loads rm_chunk_hard_03's Instances, Sprites and Particle Systems: 
var _flags = (ROOMLOADER_FLAG.INSTANCES | ROOM_LOADER_FLAG.TILEMAPS | ROOM_LOADER_FLAG.PARTICLE_SYSTEMS);
RoomLoader.load(rm_chunk_hard_03, some_x, some_y, some_origin, _flags);

// Loads rm_chunk_mid_02 with flags set to All BUT Sequences:
var _flags = (ROOMLOADER_FLAG.ALL & ~ROOMLOADER_FLAG.SEQUENCES);
RoomLoader.load(rm_chunk_mid_02, some_x, some_y, some_origin, _flags);
```