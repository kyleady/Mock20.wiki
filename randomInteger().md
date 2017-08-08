Functions like [randomInteger()](https://wiki.roll20.net/API:Utility_Functions#Random_Numbers).

Uses the following formula: `Math.floor(Math.random() * max) + 1`. The results will differ drastically from the Roll20 version if you input a non-integer. The Mock20 version of `randomInteger()` will only return integers.