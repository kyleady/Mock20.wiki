Built off of the same structure as other Roll20 objects. Simulates Jukebox Playlist Folders.
```
{    
   n: "", //Name of the playlist
   _i: [], //List of contained object ids and types
   s: "s" //(b) Back to Back, (s) Shuffle, (a) All at Once
   _type: "playlist",    
   _id: ""
}
```

As playlists do not exist in the Roll20 API, any function with them will likely require a `MOCK20override`.

Can be used with [createObj()](https://github.com/kyleady/Mock20/wiki/createObj()), [getObj()](https://github.com/kyleady/Mock20/wiki/getObj()), [findObjs()](https://github.com/kyleady/Mock20/wiki/findObjs()), [filterObjs()](https://github.com/kyleady/Mock20/wiki/filterObjs()), and [getAllObjs()](https://github.com/kyleady/Mock20/wiki/getAllObjs()).

Has the same methods as other Roll20 objects such as playlist.get(), playlist.set(), and [playlist.remove()](https://github.com/kyleady/Mock20/wiki/object.remove()).

When editing the playlist, both the `'change:playlist'` and `'change:campaign:_jukeboxfolder'` [events](https://github.com/kyleady/Mock20/wiki/on()) will be triggered.

If you wish to edit the inventory of a playlist, use [FolderStructure.js](https://github.com/kyleady/Mock20/wiki/FolderStructure.js).