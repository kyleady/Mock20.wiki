Functions for changing the inventory of a folder or playlist. All changes will trigger `'change:campaign:_journalfolder'` or `'change:campaign:_jukeboxfolder'`.

## MOCK20moveToFolder(item, folderid)

Moves the item to the end of the folder's inventory. 

If folderid is 'root_folder', the item will be moved to the root folder.

For example
```
var folder = createObj('folder', {n: 'New Folder'}, {MOCK20override: true});
var subfolder = createObj('folder', {n: 'New SubFolder'}, {MOCK20override: true});
var handout = createObj('handout');
var character = createObj('character');

MOCK20moveToFolder(handout, subfolder.id); //moves the handout into New SubFolder
MOCK20moveToFolder(subfolder, folder.id); //moves New Subfolder into New Folder
MOCK20moveToFolder(character, folder.id); //moves the character into New Folder
MOCK20moveToFolder(character, 'root_folder'); //moves the character out of the New Folder and back into the root folder.
```
## MOCK20moveBeforeFolderItem(item, targetid)

Moves the item before target.

For example
```
var folder = createObj('folder', {n: 'New Folder'}, {MOCK20override: true});
var subfolder = createObj('folder', {n: 'New SubFolder'}, {MOCK20override: true});
var handout = createObj('handout');
var character = createObj('character');

MOCK20moveBeforeFolderItem(handout, subfolder.id); //moves the handout in front of New SubFolder
MOCK20moveToFolder(subfolder, folder.id); //moves Subfolder into New Folder
MOCK20moveToFolder(character, subfolder.id); //moves the character into New Folder, before New SubFolder
```

## MOCK20moveToPlaylist(item, playlistid)

Moves the item to the end of the playlist's inventory. 

If playlistid is 'root_folder', the item will be moved to the root folder.

For example
```
var jukeboxtrack = createObj('jukeboxtrack', {title: 'Dripping'}, {MOCK20override: true});
var playlist = createObj('folder', {n: 'New Playlist'}, {MOCK20override: true});


MOCK20moveToFolder(jukeboxtrack, playlist.id); //moves Dripping into New Playlist
MOCK20moveToFolder(jukeboxtrack, 'root_folder'); //moves Dripping out of New Playlist and to the end of the root folder
```
## MOCK20moveBeforePlaylistItem(item, targetid)

Moves the item before target.

For example
```
var playlist1 = createObj('folder', {n: 'Playlist 1'}, {MOCK20override: true});
var playlist2 = createObj('folder', {n: 'Playlist 2'}, {MOCK20override: true});
var jukeboxtrack1 = createObj('jukeboxtrack', {title: 'Song 1'}, {MOCK20override: true});
var jukeboxtrack2 = createObj('jukeboxtrack', {title: 'Song 2'}, {MOCK20override: true});

MOCK20moveBeforeFolderItem(playlist2, playlist1.id); //moves Playlist 1 in front of Playlist 2
MOCK20moveToFolder(jukeboxtrack1, playlist1); //moves Song 1 into Playlist 1
MOCK20moveToFolder(jukeboxtrack2, jukeboxtrack2); //moves Song 2 into Playlist 1, in front of Song 1
```

