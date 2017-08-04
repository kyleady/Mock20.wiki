Functions like [Chat Events](https://wiki.roll20.net/API:Chat#Chat_Events).

**WARNING**: Currently inlines are parsed just enough to replace them in `msg.content` but `msg.inline` will just be an array of strings yet to be parsed.

Example
```
on('chat:message', function(msg){ 
  log('msg.content')
  log(msg.content)

  log('msg.inlinerolls')
  log(msg.inlinerolls)
});

sendChat('Mock20', ' [[[[0]]3+[[[[1]]2]]]] [[[[4]]5]]');

//will log the following
'msg.content'
'$[[3]] $[[5]]'
'msg.inlinerolls'
['0', '1', '$[[1]]2', '$[[0]]3+$[[2]]', '4', '$[[4]]5']
``` 

**WARNING**: currently rolls are recognised just enough to make `msg.content` into an array and the original content of the message is stored in `msg.origRoll` but no further work is done.

Example
```
on('chat:message', function(msg){ 
  log('msg.content')
  log(msg.content)

  log('msg.origRoll')
  log(msg.origRoll)
});

sendChat('Mock20', '/r D20 with great hope');

//will log the following
'msg.content'
[]
'msg.origRoll'
'D20 with great hope'
```
