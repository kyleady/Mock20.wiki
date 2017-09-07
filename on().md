Functions just like [on()](https://wiki.roll20.net/API:Events).

`on()` will only trigger the `'ready'` event when the `MOCK20endOfLastScript()` function is called. Be sure you append that function to any script you are testing.

For example
```
on('ready', function(){
  log('ready')
});

MOCK20endOfLastScript();
```

## Mock20 features

#### Playlist and Folder events

`on()` will listen for folder and playlist events.


For example
```
on('add:folder', function(obj){
 log('add:folder')
 log(obj)
});

on('change:folder', function(obj, prev){
 log('change:folder')
 log(prev)
 log('->')
 log(obj)
});

on('change:folder:n', function(obj, prev){
 log('change:folder:n')
 log(prev.n)
 log('->')
 log(obj.get('n'))
});

on('destroy:folder', function(obj, prev){
 log('destroy:folder')
 log(obj)
});

var folder = createObj('folder', {n: 'New Folder'}, {MOCK20override: true});
folder.set('n', 'Folder 1');
folder.remove({MOCK20override: true});
```

#### Tagged sendChat() Events

If a [sendChat()](https://github.com/kyleady/Mock20/wiki/sendChat()) has a `MOCK20tag`, it will trigger that tag event as well.

````
var chatEvent = false;
var tagEvent = false;

on('chat:message', function(){
  chatEvent = true;
});

on('chat:message:a_custom_tag', function(){
  tagEvent = true;
});

sendChat('API', 'content', null, {MOCK20tag: 'a_custom_tag'});

//chatEvent == true;
//tagEvent == true;
````

#### Deleting Events

It is possible to delete a single event without having to reset the entire Campaign. Set the event tag as an object with `MOCK20remove: true`. It will then search for the given function and delete the first event that shares that same exact function.

````
on('change:graphic', function(){
  log('one time alert')
  on({MOCK20remove: true}, this);
});

var myFunction = function(){ log('Delete this event.')};
on('change:player', myFunction);
on({MOCK20remove: true}, myFunction);
````