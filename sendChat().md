## sendChat(speakingAs, input[, callback[, options]] )
Functions just like [sendChat()](https://wiki.roll20.net/API:Chat#sendChat.28speakingAs.2C_input_.5B.2Ccallback_.5B.2C_options.5D.5D_.29_.5BAsynchronous.5D).

For more information on the `msg` object, see [Chat Events](https://github.com/kyleady/Mock20/wiki/Chat-Events)

Has the following additional `options`
* `MOCK20selected` - If `msg.type` is `'api'` then the contents of `MOCK20selected` will be passed as `msg.selected`.
* `MOCK20playerid` - Overrides `msg.playerid` to be `MOCK20playerid`. By default, `msg.playerid` is `'API'`. Note that simply setting `speakingAs` to `'player|' + player.id` will not modify `msg.playerid`.

Example usage
```
var page = createObj('page', {name: 'test page'}, {MOCK20override: true});
var player = createObj('player', {_displayname: 'test user', speakingas: 'Sir Knightly'}, {MOCK20override: true});
var graphic = createObj('graphic', {name: 'Common Thief', _pageid: page.id});

sendChat(player.get('speakingas'), '!attack', null, {
  MOCK20playerid: player.id,
  MOCK20selected: [{_type: 'graphic', _id: graphic.id}]
});
```

For ease of use, the method `MOCK20chat()` was added to the Roll20 player object.

## player.MOCK20chat(input[, options])

Both `input` and `options` function exactly the same as they do for `sendChat()`.

`speakingAs` is set to `player.get('speakingas')`.

`callback` is set to `null`.

`options.playerid` is set to `player.id`.

Example usage
```
var page = createObj('page', {name: 'test page'}, {MOCK20override: true});
var player = createObj('player', {_displayname: 'test user', speakingas: 'Sir Knightly'}, {MOCK20override: true});
var graphic = createObj('graphic', {name: 'Common Thief', _pageid: page.id});

player.MOCK20chat('!attack', {MOCK20selected: [{_type: 'graphic', _id: graphic.id}]});
```

