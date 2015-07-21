##Member
- `setTimeout` void [line 3-13](https://github.com/M4GNV5/CPL/blob/master/src/api/util.js#L3-L13)
- `callAsnyc` void [line 15-23](https://github.com/M4GNV5/CPL/blob/master/src/api/util.js#L15-L23)
- `asyncOnce` void [line 25-33](https://github.com/M4GNV5/CPL/blob/master/src/api/util.js#L25-L33)
- `command` void [line 35-42](https://github.com/M4GNV5/CPL/blob/master/src/api/util.js#L35-L42)
- `log` void [line 44-47](https://github.com/M4GNV5/CPL/blob/master/src/api/util.js#L44-L47)

###setTimeout
```javascript
function setTimeout(delegate callback, int time)
```
executes `callback` after `time` milliseconds

###setTimeout
```javascript
function callAsync(delegate callback)
```
executes `callback` async

###asyncOnce
```javascript
function asyncOnce(delegate callback)
```
executes `callback` async, but even if asyncOnce is in a while loop `callback` will be only executes once

###command
```javascript
function command(...string[] cmd)
```
combines all arguments to a string and runs that string as a command

###log
```javascript
function log(string text)
```
logs `text` to the console when compiling CPL



##Examples
```javascript
import("util");

//log "hello world!" to the console
util.log("hello world!");

//write "[@] hello world!" to the chat after 1 second
util.setTimeout(function()
{
    util.command("say hello world!");
}, 1000);

int i = 0;
util.callAsnyc(function()
{
    i += 42;
});
require("chat.out")(i); //Output: 0
```

##See also
[Module Chat](https://github.com/M4GNV5/CPL/wiki/Module-Chat)