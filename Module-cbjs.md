##Example
This page describes how to use CommandblocksJS APIs in CPL

For this example lets say we want to use [Util.Timer](https://github.com/M4GNV5/CommandBlocksJS/blob/master/Core/Util/Timer.ts) in order to send a message to the chat every x seconds
```javascript
//first of all we need to import/require Util.Timer (or just Util)
object Timer = require("Util.Timer");

//next we need to create an instance of Util.Timer (or Timer as we named it)
//therefore we need to import "construct"
//a function for creating instances of CommandblocksJS classes
import("construct");

//function construct(object cbjsFunction, ...object args)
//returns the created instance
object timer = construct(Timer, adCpl, 600); //600 ticks = 30 seconds

//now we can use timer like we could in javascript
int delay = timer.getDelay();
delay *= 2;
timer.setDelay(delay);
timer.start();

function adCpl()
{
    require("util.command")("say check out CPL at https://github.com/M4GNV5/CPL");
}
```

##See also
- [CommandblocksJS](https://github.com/M4GNV5/CommandBlocksJS)
- [Module Management](https://github.com/M4GNV5/CPL/wiki/Using-Modules)