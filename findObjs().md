Functions just like [findObjs()](https://wiki.roll20.net/API:Objects#findObjs.28attrs.29).

In addition, you may enter in a `MOCK20override` as the second argument to find folders and playlists.

For example

`var folders = findObjs({_type: 'folder'}, {MOCK20override: true});`