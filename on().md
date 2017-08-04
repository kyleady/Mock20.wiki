Functions just like [on()](https://wiki.roll20.net/API:Events).

`on()` will only trigger the `'ready'` event when the `MOCK20endOfLastScript()` function is called. Be sure you append that function to any script you are testing.

For example
```
on('ready', function(){
  log('ready')
});

MOCK20endOfLastScript();
```


In addition, `on()` will listen for folder and playlist events.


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