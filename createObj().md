Functions just like [createObj()](https://wiki.roll20.net/API:Objects#Creating_Objects).

With a MOCK20override in the third argument, the following objects can be created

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
var page = createObj('page', {name: 'test page'}, {MOCK20override: true});
var player = createObj('player', {_displayname: 'test user', speakingas: 'Sir Knightly'}, {MOCK20override: true});
var graphic = createObj('graphic', {name: 'Common Thief', _pageid: page.id});
```