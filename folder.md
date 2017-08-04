Built off of the same structure as other Roll20 objects. Simulates Journal Folders.
```
{    
   n: "", //Name of the folder
   _i: [], //List of contained object ids and types
   _type: "folder",    
   _id: ""
}
```

As folders do not exist in the Roll20 API, any function with them will likely require a `MOCK20override`.

Can be used with [createObj()](https://github.com/kyleady/Mock20/wiki/createObj()), [getObj()](https://github.com/kyleady/Mock20/wiki/getObj()), [findObjs()](https://github.com/kyleady/Mock20/wiki/findObjs()), [filterObjs()](https://github.com/kyleady/Mock20/wiki/filterObjs()), and [getAllObjs()](https://github.com/kyleady/Mock20/wiki/getAllObjs()).

Has the same methods as other Roll20 objects such as folder.get(), folder.set(), and [folder.remove()](https://github.com/kyleady/Mock20/wiki/object.remove()).

When editing the folder, both the `'change:folder'` and `'change:campaign:_journalfolder'` [events](https://github.com/kyleady/Mock20/wiki/on()) will be triggered.

If you wish to edit the inventory of a folder, use [FolderStructure.js](https://github.com/kyleady/Mock20/wiki/FolderStructure.js).