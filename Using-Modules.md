##import vs require
In order to make a module accesible there are two ways in CPL. You can either import or require a module: Importing makes the module a global variable named the same as the module / function you imported. Require however (similar to nodes require) returns the required module / function that can be either assigned to a variable or used directly.
```javascript
import("chat");
chat.tellraw("hello world");

//vs

//note: chat could be any identifier
object chat = require("chat");
chat.tellraw("hello world");
//note: using require you can also do
require("chat").tellraw("hello world");
```

##Importing members
Instead of importing/requiring modules you can also import/require member of modules directly
```javascript
import("chat.tellraw");
tellraw("hello world");
//or
object tellraw = require("chat.tellraw");
tellraw("hello world");
//or
require("chat.tellraw")("hello world");
```

##Importing `*`
Importing * or module.* imports all modules or members of a module
> Note: you cannot require `*`

```javascript
import("chat.*");
tellraw("hello world");

import("*"); //this imports all modules available
util.command("say hello world");

import("*.*"); //this imports all members of all modules
command("say hello world");
```