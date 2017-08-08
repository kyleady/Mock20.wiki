Functions just like [object.remove()](https://wiki.roll20.net/API:Objects#Deleting_Objects).

In addition, you can delete the following objects with a `MOCK20override` in the first argument

* [card](https://wiki.roll20.net/API:Objects#Card)
* [deck](https://wiki.roll20.net/API:Objects#Deck)
* [folder](https://github.com/kyleady/Mock20/wiki/folder)
* [hand](https://wiki.roll20.net/API:Objects#Hand)
* [jukeboxtrack](https://wiki.roll20.net/API:Objects#Jukebox_Track)
* [page](https://wiki.roll20.net/API:Objects#Page)
* [player](https://wiki.roll20.net/API:Objects#Player)
* [playlist](https://github.com/kyleady/Mock20/wiki/playlist)

For example
```
var page = createObj('page', {name: 'Page'}, {MOCK20override: true});
var graphic = createObj('graphic', {_pageid: page.id});
graphic.remove();
page.remove({MOCK20override: true});
```
