## Description

[RoomLoader](https://github.com/glebtsereteli/GMRoomLoader/wiki/RoomLoader)'s [.load()](https://github.com/glebtsereteli/GMRoomLoader/wiki/RoomLoader#-loadroom-x-y-originroomloader_default_origin-flagsroomloader_default_flags---structroomloaderreturndata), [.load_instances_layer()](https://github.com/glebtsereteli/GMRoomLoader/wiki/RoomLoader#-load_instances_layerroom-x-y-layer-originroomloader_default_origin---arrayidinstance) and [.load_instances_depth()](https://github.com/glebtsereteli/GMRoomLoader/wiki/RoomLoader#-load_instances_depthroom-x-y-depth-originroomloader_default_origin---arrayidinstance) methods come with optional [origin](https://github.com/glebtsereteli/GMRoomLoader/wiki/Enums#roomloader_origin) and [flags](https://github.com/glebtsereteli/GMRoomLoader/wiki/Enums#roomloader_flag) enum arguments.
> Enums are located in the `RoomLoaderEnums` script.

## Enums
- [ROOMLOADER_ORIGIN](https://github.com/glebtsereteli/GMRoomLoader/wiki/Enums#roomloader_origin)
- [ROOMLOADER_FLAG](https://github.com/glebtsereteli/GMRoomLoader/wiki/Enums#roomloader_flag)

## `ROOMLOADER_ORIGIN`
`ROOMLOADER_ORIGIN` dictates the origin to load the given room at. This follows GameMaker's sprite origin layout.

### Members
| Member | Description|
| ------------- | ------------- |
| `TOP_LEFT` | ![image](https://github.com/glebtsereteli/GMRoomLoader/assets/50461722/597f7cbf-cfe7-440d-a1fc-c20b8cd3b95f) <br>Used by default via the [ROOMLOADER_DEFAULT_ORIGIN](https://github.com/glebtsereteli/GMRoomLoader/wiki/Configuration#:~:text=ROOMLOADER_DEFAULT_ORIGIN) config macro. |
| `TOP_CENTER` | ![image](https://github.com/glebtsereteli/GMRoomLoader/assets/50461722/bd1b4874-d2d3-4d00-b71d-630ae6ee068e) |
| `TOP_RIGHT` | ![image](https://github.com/glebtsereteli/GMRoomLoader/assets/50461722/bfc6bccf-4378-42b0-bb99-e1830e1b811a) |
| `MIDDLE_LEFT` | ![image](https://github.com/glebtsereteli/GMRoomLoader/assets/50461722/e1f57a85-b481-4724-bc40-527b003ac849) |
| `MIDDLE_CENTER` | ![image](https://github.com/glebtsereteli/GMRoomLoader/assets/50461722/557976f4-40d5-44b8-89a9-34e202147929) |
| `MIDDLE_RIGHT` | ![image](https://github.com/glebtsereteli/GMRoomLoader/assets/50461722/c736bfde-a4c9-497f-8474-f4cb4dd9bb5e) |
| `BOTTOM_LEFT` | ![image](https://github.com/glebtsereteli/GMRoomLoader/assets/50461722/035216ee-92c1-458c-b9c6-f5089d4dbe3d) |
| `BOTTOM_CENTER` | ![image](https://github.com/glebtsereteli/GMRoomLoader/assets/50461722/fbcfbae4-a0e1-47ec-8342-a4b257f27af9) |
| `BOTTOM_RIGHT` | ![image](https://github.com/glebtsereteli/GMRoomLoader/assets/50461722/a566f0f7-7337-4c26-922e-7b527cacfec1) |

### Example
```js
// Loads the Spider boss fight centered in the room on the "Boss" layer:
var _x = (room_width / 2);
var _y = (room_height / 2);
RoomLoader.load_instances_layer(rm_boss_spider, _x, _y, "Boss", ROOMLOADER_ORIGIN.MIDDLE_CENTER);
```

## `ROOMLOADER_FLAG`
`ROOMLOADER_FLAG` holds bitwise flags used for filtering room elements when [.load()](https://github.com/glebtsereteli/GMRoomLoader/wiki/RoomLoader#-loadroom-x-y-originroomloader_default_origin-flagsroomloader_default_flags---structroomloaderreturndata)ing rooms. These can be used individually or combined together using the bitwise OR operator.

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
// Load rm_chunk_easy_01's Tilemaps:
RoomLoader.load(rm_chunk_easy_01, some_x, some_y, some_origin, ROOMLOADER_FLAG.TILEMAPS);

// Load rm_chunk_hard_01's Instances, Sprites and Particle Systems: 
var _flags = (ROOMLOADER_FLAG.INSTANCES | ROOM_LOADER_FLAG.TILEMAPS | ROOM_LOADER_FLAG.PARTICLE_SYSTEMS);
RoomLoader.load(rm_chunk_hard_01, some_x, some_y, some_origin, _flags);
```