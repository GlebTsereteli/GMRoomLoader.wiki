While GMRoomLoader provides various tools for handling data, loading rooms and working with loaded elements, the following functions calls are all you need to get it working!

1) [Initialize](https://github.com/glebtsereteli/GMRoomLoader-Docs?tab=readme-ov-file#initialization) the data for the room you'd like to load at the start of your game.
```js
RoomLoader.data_init(rm_chunk_easy_01);
```

2) [Load](https://github.com/glebtsereteli/GMRoomLoader-Docs?tab=readme-ov-file#loading) the room and store the returned instance of [RoomLoaderReturnData](https://github.com/glebtsereteli/GMRoomLoader/wiki/RoomLoaderReturnData-%E2%80%90-returned-data-handler) in a variable to clean up later.
```js
room_data = RoomLoader.load(rm_chunk_easy_01, x, y);
```
3) (Optional) [Clean up](https://github.com/glebtsereteli/GMRoomLoader-Docs/tree/main?tab=readme-ov-file#cleanup) the loaded room when needed.
```js
room_data.cleanup();
```