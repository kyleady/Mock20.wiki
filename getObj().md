Functions just like [getObj()](https://wiki.roll20.net/API:Objects#getObj.28type.2C_id.29).

In addition, you may enter in a `MOCK20override` as the third argument to get folders and playlists.

For example
```
var playlist = createObj('playlist', {n: 'Rain'}, {MOCK20override: true});

var samePlaylist = getObj('playlist', playlist.id, {MOCK20override: true});
```