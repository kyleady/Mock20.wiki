## player.MOCK20gm

A boolean for storing whether or not the player is a GM.

For example
```
var player = createObj('player', {_displayname: 'Test User'}, {MOCK20override: true});
var gm = createObj('player', {_displayname: 'Test GM'}, {MOCK20override: true});
gm.MOCK20gm = true;

playerIsGM(player) == false;
playerIsGM(gm) == true;
```

## player.Mock20chat(input[, options])

Sends a message through [sendChat()](https://github.com/kyleady/Mock20/wiki/sendChat()).

`speakingAs` is set to `player.get('speakingas')`. If the player is not speaking as anyone, it will default to `player.get('_displayname')`. If the `'_displayname'` is used and the player is a GM, it will add `' (GM)'`.

`input` is passed directly to `sendChat()`.

`callback` is set to `null`.

`options` can be optionally set, but `options.MOCK20playerid` is set to `player.id`.

For example
```
var page = createObj('page', {name: 'test page'}, {MOCK20override: true});
var player = createObj('player', {_displayname: 'test user', speakingas: 'Sir Knightly'}, {MOCK20override: true});
var graphic = createObj('graphic', {name: 'Common Thief', _pageid: page.id});

player.MOCK20chat('!attack', {MOCK20selected: [{_type: 'graphic', _id: graphic.id}]});
```

## campaign.MOCK20reset()

Completely resets the campaign.

All objects are deleted.

All functions saved with [on()](https://github.com/kyleady/Mock20/wiki/on()) are deleted.

[state](https://github.com/kyleady/Mock20/wiki/state) is reset to an empty object.

For example
```
var changeCharacterDetected = false;
on('change:character', function() {
  changeCharacterDetected = true;
});
var character = createObj('character');
var page = createObj('page', {}, {MOCK20override: true});
Campaign().set('playerpageid', page.id);

Campaign().MOCK20reset();

//state = {};
//getObj('chracter', character.id) = undefined;
changeCharacterDetected = false;
var character = createObj('character');
character.set('name', 'changed character');
//changeCharacterDetected = false;
```