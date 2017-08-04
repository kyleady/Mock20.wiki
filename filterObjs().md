Functions just like [filterObjs()](https://wiki.roll20.net/API:Objects#filterObjs.28callback.29).

In addition, you may enter in a `MOCK20override` as the second argument to find folders and playlists.

For example
```
var foldersANDplaylists = filterObjs(function(obj){
  return obj.get('_type') == 'folder' || obj.get('_type') == 'playlist');
}, {MOCK20override: true});
```