##Member
Name | Arguments | Returns | Description | Definition
--- | --- | --- | --- | ---
objective | `string name`<br />`string type`<br />`[string display]` | `object` | creates an instance of `objective` to use with `score` and `display` | [line 3-7](https://github.com/M4GNV5/CPL/blob/master/src/api/scoreboard.js#L3-L7)
score | `objective obj`<br />`selector entity` | `object` | creates a variable that can be used with the number operators like `=` `+=` etc. | [line 8-14](https://github.com/M4GNV5/CPL/blob/master/src/api/scoreboard.js#L8-L14)
display.belowName | `objective obj` | `void` | displays `obj` in displayslot `belowName` | [line 17-23](https://github.com/M4GNV5/CPL/blob/master/src/api/scoreboard.js#L17-L23)
display.sidebar | `objective obj` | `void` | displays `obj` in displayslot `sidebar` | [line 24-30](https://github.com/M4GNV5/CPL/blob/master/src/api/scoreboard.js#L24-L30)
display.list | `objective obj` | `void` | displays `obj` in displayslot `list` | [line 31-37](https://github.com/M4GNV5/CPL/blob/master/src/api/scoreboard.js#L31-L37)
team | `string name`<br />`[string display]` | `object` | creates an instance of `team` | [line 41-64](https://github.com/M4GNV5/CPL/blob/master/src/api/scoreboard.js#L41-L64)

##Examples
```javascript
import("scoreboard");

object coins = scoreboard("coins", "dummy");
object teamRed = team("red");

object teamRedCoins = score(coins, teamRed.getSelector()); //@e[team=red]
int startCoins = 42;

teamRedCoins += startCoins;
teamRedCoins *= 2;
```

##See also