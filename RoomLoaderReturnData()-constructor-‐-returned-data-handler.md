# Description

An instance of the `RoomLoaderReturnData` constructor is returned by [RoomLoader](https://github.com/glebtsereteli/GMRoomLoader/wiki/RoomLoader)'s [.load()](https://github.com/glebtsereteli/GMRoomLoader/wiki/RoomLoader#-loadroom-x-y-originroomloader_default_origin-flagsroomloader_default_flags---structroomloaderreturndata) method. It stores all layers and elements created by [RoomLoader](https://github.com/glebtsereteli/GMRoomLoader/wiki/RoomLoader), and handles element fetching and cleanup.

`RoomLoaderReturnData` is only used in the context of storing and handling returned data and is **not designed to make instances of**.

> `RoomLoaderReturnData` is located in the `RoomLoaderMain` script.

# Methods

* [Getters](https://github.com/glebtsereteli/GMRoomLoader/wiki/RoomLoaderReturnData()-constructor-%E2%80%90-returned-data-handler#%E2%84%B9%EF%B8%8F-getters)
    * get_instances()
    * get_tilemap(layer_name)
    * get_tilemaps()
    * get_sprite(name)
    * get_sprites()
    * get_particle_system(name)
    * get_particle_systems()
    * get_sequence(name)
    * get_sequences()
    * get_background(layer_name)
    * get_backgrounds()
* [Cleanup](https://github.com/glebtsereteli/GMRoomLoader/wiki/RoomLoaderReturnData()-constructor-%E2%80%90-returned-data-handler#%E2%84%B9%EF%B8%8F-cleanup)
    * [.cleanup()](https://github.com/glebtsereteli/GMRoomLoader/wiki/RoomLoaderReturnData()-constructor-%E2%80%90-returned-data-handler#-cleanup---undefined)

# ℹ️ Getters
This section covers two ways to retrieve loaded element IDs:
1) Individual ID `.get_<element_type>(name)` getters using string names for lookup.
     * Sprites, Particle Systems and Sequences use their unique in-room names.
     * Tilemaps and Backgrounds use the name of the layer they're on.
     * These are supported for all element types **except Instances** due to internal GameMaker limitations. Given instances are considered the most commonly used asset type and there could be up to thousands of        them in a room, storing a unique string ID for each instance is considered inefficient and is not currently supported.
4) Type-based `.get<element_type>s()` getters that return an array of element IDs.
> [!TIP]
> Use Instance Creation Code to target specific loaded instances using your own custom logic.

---

#### 🔶 `.get_instances()` -> [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)<[Id.Instance](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Instances/Instances.htm)>
Returns an array of loaded instance IDs.

#### Example
```js
// Gets an array of instances and targets a random one:
var _instances = data.get_instances();
var _target = script_execute_ext(choose, _instances);
```

---

#### 🔶 `.get_tilemap(layer_name)` -> `Id.Tilemap` or [undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm#:~:text=Enum-,Undefined,-NaN)
Returns the loaded tilemap ID matching the given layer name, or `undefined` if it doesn't exist.
| Argument | Type | Description |
| ------------- | ------------- | ------------- |
| `layer_name` | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) | The layer name to search for. |

#### Example
```js
// Gets the tilemap on the "tiles_collision" layer to be used for collision:
collision_tilemap = data.get_tilemap("tiles_collision");
```

#### 🔶 `.get_tilemaps()` -> [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)<[Id.Tilemap](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Rooms/Tile_Map_Layers/Tile_Map_Layers.htm)>
Returns an array of loaded tilemap IDs.

#### Example
```js
// Gets an array of tilemaps and targets a random one:
var _tilemaps = data.tilemaps();
var _target = script_execute_ext(choose, _tilemaps);
```

---

#### 🔶 `.get_sprite(name)` -> `Id.Sprite` or [undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm#:~:text=Enum-,Undefined,-NaN)
Returns the loaded sprite ID matching the given name, or `undefined` if it doesn't exist.
| Argument | Type | Description |
| ------------- | ------------- | ------------- |
| `name` | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) | The sprite name to search for. |

#### Example
```js
// Gets the sprite named "graphic_259B3093" and if found, randomly rotates it:
var _sprite = data.get_sprite("graphic_259B3093");
if (_sprite != undefined) {
    layer_sprite_angle(_sprite, irandom(360));
}
```

#### 🔶 `.get_sprites()` -> [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)<Id.Sprite>
Returns an array of all loaded sprite IDs.

#### Example
```js
// Gets an array of all loaded sprites and blends them red:
array_foreach(data.get_sprites(), function(_sprite) {
    layer_sprite_blend(_sprite, c_red);
});
```

---

#### 🔶 `.get_particle_system(name)` -> [Id.ParticleSystem](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Drawing/Particles/Particle_Systems/Particle_Systems.htm) or [undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm#:~:text=Enum-,Undefined,-NaN)
Returns the created Particle System ID matching the given name, or `undefined` if it doesn't exist.
| Argument | Type | Description |
| ------------- | ------------- | ------------- |
| `name` | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) | The particle system to search for. |

#### Example
```js
// Get the particle system named "particles_smoke" and if found, progress it by 3 seconds:
var _smoke_particles = data.get_particle_system("particles_smoke");
if (_smoke_particles != undefined) {
    repeat (game_get_speed(gamespeed_fps) * 3) {
        part_system_update(_smoke_particles);
    }
}
```

---

#### 🔶 `.get_particle_systems()` -> [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)<[Id.ParticleSystem](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Drawing/Particles/Particle_Systems/Particle_Systems.htm)>
Returns an array of created Particle System IDs.

#### Example
```js
// Get all particle systems and position them randonly around the player:
array_foreach(data.ref.get_particle_systems(), function(_ps) {
    var _offset = irandom_range(32, 96);
    var _angle = irandom(360);
    var _x = obj_player.x + lengthdir_x(_offset, _angle);
    var _y = obj_player.y + lengthdir_y(_offset, _angle);
    part_system_position(_ps, _x, _y);
});
```

---

# ℹ️ Cleanup

#### 🔶 `.cleanup()` -> [undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm#:~:text=Enum-,Undefined,-NaN)
Destroys all loaded layers and all their elements. After calling this method, the instance becomes practically useless and should be dereferenced to be picked up by the [Garbage Collector](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Garbage_Collection/Garbage_Collection.htm).

#### Example
```js
// Cleans up the RoomLoaderReturnData instance stored in the data variable:
data.cleanup();
```
