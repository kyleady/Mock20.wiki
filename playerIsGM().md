Functions just like [playerIsGM()](https://wiki.roll20.net/API:Utility_Functions#Player_Is_GM).

This function will not be of much use unless you  manually set a player as a GM.

For example
```
var player = createObj('player', {_displayname: 'Test User'}, {MOCK20override: true});
var gm = createObj('player', {_displayname: 'Test GM'}, {MOCK20override: true});
gm.MOCK20gm = true;

playerIsGM(player) == false;
playerIsGM(gm) == true;
```