##Member
- `out` void [line 3-6](https://github.com/M4GNV5/CPL/blob/master/src/api/chat.js#L3-L6)
- `exactTellraw` void [line 30-34](https://github.com/M4GNV5/CPL/blob/master/src/api/chat.js#L30-L34)
- `tellraw` void [line 36-41](https://github.com/M4GNV5/CPL/blob/master/src/api/chat.js#L36-L41)
- `tellrawTo` void [line 43-52](https://github.com/M4GNV5/CPL/blob/master/src/api/chat.js#L43-L52)
- `message` object [line 54-57](https://github.com/M4GNV5/CPL/blob/master/src/api/chat.js#L54-L57)
- `event` object [line 59-62](https://github.com/M4GNV5/CPL/blob/master/src/api/chat.js#L59-L62)
- `callbackEvent` object [line 69-77](https://github.com/M4GNV5/CPL/blob/master/src/api/chat.js#L69-L77)

###out
```javascript
function out(any arg)
```
shorthand to `tellraw("Output: ", arg);`

###exactTellraw
```javascript
function exactTellraw(bool enable)
```
enable/disable the use of exact tell extra functions (outputting decimals as 3.14 vs 3)

###tellraw
```javascript
function tellraw(...any args)
```
shorthand to `tellrawTo("@a", ...);`

###tellrawTo
```javascript
function tellrawTo(string|object selector, ...any args)
```
concats all args to one tellraw command where variables are converted to tellraw extras

###message
```javascript
function message([string text],
    [string color],
    [object clickEvent],
    [object hoverEvent],
    [bool bold],
    [bool italic],
    [bool obfuscated],
    [bool underlined],
    [bool strikethrough])
```
creates a message object with the given parameter for use with `tellraw` `tellrawTo` and `out`

###event
```javascript
function event(string action, string value)
```
creates a new event object to use with `message`

###callbackEvent
```javascript
function callbackEvent(delegate callback)
```
creates an click event that when triggered calls callback

##Example
```javascript
import("chat");

int i = 42;
string s = "hello world";

out(i);

tellraw("i = ", i, " s = ", s);

object redHelloWorld = chat.message("hello world", "red");
chat.tellraw(redHelloWorld);

object hoverEvent = chat.event("show_text", "bar");
object clickEvent = chat.callbackEvent(function() { chat.tellraw("you clicked it"); });
object eventMessage = chat.message("foo", "gold", clickEvent, hoverEvent);
```

##See also
[CommandblocksJS's Chat API](https://github.com/M4GNV5/CommandBlocksJS/tree/master/Core/Chat)