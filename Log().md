`log()` defers all input to `MOCK20log()` within Mock20_Output.js. If you wish to change the way Mock20 logs, make your edits here. By default it uses `console.log()`.

When using `log()` on an object, such as a character, it will use `JSON.stringify()` on the object's data.