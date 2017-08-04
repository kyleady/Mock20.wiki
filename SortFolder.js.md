## MOCK20sortFolder(folder)

Sorts the objects in folder or playlist by name, title, or n.

For example
```
var handoutA = createObj('handout', {name: 'A'});
var characterB = createObj('character', {name: 'B'});
var subfolderC = createObj('folder', {n: 'C'}, {MOCK20override: true});
var handoutD = createObj('handout', {name: 'D'});
var characterE = createObj('character', {name: 'E'});
var subfolderF = createObj('folder', {n: 'F'}, {MOCK20override: true});
var folder = createObj('folder', {n: 'Folder'}, {MOCK20override: true});
var handoutY = createObj('handout', {name: 'Y'});
var handoutZ = createObj('handout', {name: 'Z'});

MOCK20moveToFolder(handoutD, folder.id);
MOCK20moveToFolder(handoutA, folder.id);
MOCK20moveToFolder(characterE, folder.id);
MOCK20moveToFolder(subfolderF, folder.id);
MOCK20moveToFolder(subfolderC, folder.id);
MOCK20moveToFolder(characterB, folder.id);
MOCK20moveToFolder(handoutZ, subfolderC.id);
MOCK20moveToFolder(handoutY, subfolderC.id);

MOCK20sortFolder(folder);

//folder will be sorted to handoutA, characterB, subfolderC, handoutD, characterE, subfolderF
//the contents of subfolderC will remain unsorted
```