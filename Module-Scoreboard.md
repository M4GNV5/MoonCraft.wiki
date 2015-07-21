##Member
- `objective` object [line 3-7](https://github.com/M4GNV5/CPL/blob/master/src/api/scoreboard.js#L3-L7)
- `score` object [line 8-14](https://github.com/M4GNV5/CPL/blob/master/src/api/scoreboard.js#L8-L14)
- `display` object [line 16-37](https://github.com/M4GNV5/CPL/blob/master/src/api/scoreboard.js#L16-L37)
 - `belowName` void [line 17-23](https://github.com/M4GNV5/CPL/blob/master/src/api/scoreboard.js#L17-L23)
 - `sidebar` void [line 24-30](https://github.com/M4GNV5/CPL/blob/master/src/api/scoreboard.js#L24-L30)
 - `list` void [line 31-37](https://github.com/M4GNV5/CPL/blob/master/src/api/scoreboard.js#L31-L37)
- `team` object [line 41-64](https://github.com/M4GNV5/CPL/blob/master/src/api/scoreboard.js#L41-L64)


###objective
```javascript
function objective(string name, string type, [string displayName])
```

creates an instance of `objective` to use with `score` and `display`

###score
```javascript
function score(object objective, object selector)
```
creates a variable that can be used with the number operators like `=` `+=` etc.

###display.belowName
```javascript
function belowName(object objective)
```
displays `objective` in displayslot `belowName`

###display.sidebar
```javascript
function sidebar(object objective)
```
displays `objective` in displayslot `sidebar`

###display.list
```javascript
function list(object objective)
```
displays `objective` in displayslot `list`

###team
```javascript
function team(string name, [string displayName])
```

creates an instance of `team`



##Example
```javascript
import("scoreboard");

object coins = scoreboard.objective("coins", "dummy");
object teamRed = scoreboard.team("red");

object teamRedCoins = scoreboard.score(coins, @e[team=red]);
int startCoins = 42;

teamRedCoins += startCoins;
teamRedCoins *= 2;
```

##See also
- [Class Objective](https://github.com/M4GNV5/CPL/wiki/Class-Objective)
- [Class Team](https://github.com/M4GNV5/CPL/wiki/Class-Team)
- [Class Selecor](https://github.com/M4GNV5/CPL/wiki/Class-Selector)