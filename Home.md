# About


# Features
- Pure GML library with no external tools required.
- `room_get_info()`-based data, parsed and optimized for loading.
- Multiple ways to initialize room data: single or multiple, array, prefix.
- Loading rooms at custom coordinates and [origins](https://github.com/glebtsereteli/GMRoomLoader-Docs/tree/main?tab=readme-ov-file#roomloader_flag), like Middle Center or Bottom Right, GameMaker sprite style.
- Options to load full rooms including all layers and elements, or only instances using existing layers or depth.
- Element type filtering using [bitwise blags](https://github.com/glebtsereteli/GMRoomLoader-Docs/tree/main?tab=readme-ov-file#roomloader_flag).
- Layer filtering using Whitelisting/Blacklisting.
- Keeping track of loaded elements to [fetch their IDs](https://github.com/glebtsereteli/GMRoomLoader-Docs/tree/main?tab=readme-ov-file#getters) and/or [clean them up](https://github.com/glebtsereteli/GMRoomLoader-Docs/tree/main?tab=readme-ov-file#cleanup) later.

# Getting Started
1) Download the latest .yymps package from the [Releases](https://github.com/glebtsereteli/GMRoomLoader/releases) page.
2) Import the package into your project.
   * Drag'n'drop the `GMRoomLoader.yymps` file into your project.
   * Import it manually via _Tools -> Import Local Package -> Locate `GMRoomLoader.yymps`, Open -> Add All -> Import._
3) That's it! Check out the [Quick Setup](https://github.com/glebtsereteli/GMRoomLoader/wiki/Quick-Setup) page to get going.

# Documentation
* [RoomLoader](https://github.com/glebtsereteli/GMRoomLoader/wiki/RoomLoader) - main interface.
* [RoomLoaderReturnData](https://github.com/glebtsereteli/GMRoomLoader/wiki/RoomLoaderReturnData-%E2%80%90-returned-data-handler) - returned data handler.
* [Enums](https://github.com/glebtsereteli/GMRoomLoader/wiki/Enums)
* [Configuration](https://github.com/glebtsereteli/GMRoomLoader/wiki/Configuration).