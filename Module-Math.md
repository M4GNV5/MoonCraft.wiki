##Member
- `random` int [line 5-20](https://github.com/M4GNV5/CPL/blob/master/src/api/math.js#L5-L20)
- `randomSeed` void [line 21-35](https://github.com/M4GNV5/CPL/blob/master/src/api/math.js#L21-L35)
- `pi` fixed [line 38-41](https://github.com/M4GNV5/CPL/blob/master/src/api/math.js#L38-L41)
- `euler` fixed [line 42-45](https://github.com/M4GNV5/CPL/blob/master/src/api/math.js#L42-L45)
- `pow` fixed [line 48-74](https://github.com/M4GNV5/CPL/blob/master/src/api/math.js#L48-L74)
- `sin` fixed [line 76-90](https://github.com/M4GNV5/CPL/blob/master/src/api/math.js#L76-L90)
- `sqrt` fixed [line 92-106](https://github.com/M4GNV5/CPL/blob/master/src/api/math.js#L92-L106)
- `factorial` fixed [line 108-129](https://github.com/M4GNV5/CPL/blob/master/src/api/math.js#L108-L129)

###random
```javascript
function random()
```
outputs a random value based on the `randomSeed` and sets `randomSeed` to the generated value

###randomSeed
```javascript
function randomSeed(int seed)
```
sets the random seed for `random`

###pi
```javascript
function pi()
```
returns `3.14`

###euler
```javascript
function euler()
```
returns `2.72`

###pow
```javascript
function pow(int|fixed base, int|fixed exponent)
```
returns the result of `base ^ exponent`

###sin
```javascript
function sin(fixed value)
```
returns the sine of `value`

###sqrt
```javascript
function sqrt(int|fixed value)
```
returns the square root of `value`

###factorial
```javascript
function factorial(int|fixed value)
```
returns the factorial of `value`

##Example
```javascript
import("math");
import("chat.tellraw");

int rnd = math.random();
fixed result;

if(rnd > 0)
{
    result = math.pow(rnd, 2);
}
else
{
    result = math.sqrt(rnd);
}

tellraw("Result: ", result);
```

##See also
[Language Design](https://github.com/M4GNV5/CPL/wiki/Language-Design)
[Module Chat](https://github.com/M4GNV5/CPL/wiki/Module-Chat)