## sendChat(speakingAs, input[, callback[, options]] )
Functions just like [sendChat()](https://wiki.roll20.net/API:Chat#sendChat.28speakingAs.2C_input_.5B.2Ccallback_.5B.2C_options.5D.5D_.29_.5BAsynchronous.5D).

For more information on the `msg` object, see [Chat Events](https://github.com/kyleady/Mock20/wiki/Chat-Events)

Has the following additional `options`
* `MOCK20selected` - If `msg.type` is `'api'` then the contents of `MOCK20selected` will be passed as `msg.selected`.
* `MOCK20playerid` - Overrides `msg.playerid` to be `MOCK20playerid`. By default, `msg.playerid` is `'API'`. Note that simply setting `speakingAs` to `'player|' + player.id` will not modify `msg.playerid`.
* `MOCK20tag` - a custom string tag that causes `sendChat()` to trigger both `on('chat:message', myFunc)` and `on('chat:message:my_custom_tag', myFunc)`.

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