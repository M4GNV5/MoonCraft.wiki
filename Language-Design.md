##Variables
###Definition
```
[modifier] <type> <identifier> [= <value>]
```

###Types
Keyword | Name | Value | Intializer
--- | --- | --- | ---
`bool` | Boolean | `true` or `false` | `false`
`int` | Integer | `-2147483648` to `2147483647` | `0`
`fixed` | Fixed | `-21474836.48` to `21474836.47` | `0.00`
`string` | String | sequence of characters | `""`
`delegates` | Delegate | zero or more functions | `function() {}`
`object` | Object | - | -

##Modifier
Keyword | Affect
--- | ---
`static <variable>` | Makes the variable a compiletime variable (when the code is compiled to commandblocks). Can be used with `static` Statements to create multiple commands in a few lines of code
`static <statement>` | Makes the statement a compiletime statement, that is executed when the code is compiled to commandblocks
`async <statement>` | Makes the body of the statement being called async

##Operators
Operator | Usage | Affect
--- | --- | ---
`.` | `a.<identifier>` | returns the named member of `a`
`=` | `a = b` | Sets the value of `a` to the value of `b`
`+=` | `a += b` | Calculates the sum of `a` and `b` and stores the result in `a`
`-=` | `a -= b` | Calculates the difference of `a` and `b` and stores the result in `a`
`*=` | `a *= b` | Calculates the product of `a` and `b` and stores the result in `a`
`/=` | `a /= b` | Calculates the quotient of `a` and `b` and stores the result in `a`
`%=` | `a %= b` | Calculates the remainder of the division of `a` and `b` and stores the result in `a`
`++` | `a++` | Adds one to `a`
`--` | `a--` | Removed one from `a`

##Conditions
Operator | Usage | Affect
--- | --- | ---
- | `a` | Is true when `a` is true
`==` | `a == b` | Is true when `a` is equal to `b`
`<` | `a < b` | Is true when `a` is smaller than `b`
`>` | `a > b` | Is true when `a` is greater than `b`
`<=` | `a <= b` | Is true when `a` is smaller than or equal to `b`
`>=` | `a >= b` | Is true when `a` is greater than or equal to `b`

##Statements
###Function Definition
```javascript
function <name>(<type1> <identifier1> [, <type2> <identifier2> [, ...<typeN> <identifierN>]])
{
    [statements]
}
```

###Function Call
```javascript
<value>(<arg1> [, <arg2> [, ...<arg3>]]);
```

###Assign Statements
```javascript
<identifier> <operator> <value>
```
or (only with the `++` and `--` operators)
```javascript
<identifier> <operator>
```

###If Statement
```javascript
[modifier] if (<condition>)
{
    [statements]
}
[else
{
    [statements]
}]
```

###For Statement
```javascript
[modifier] for(<assign statement>; <condition>; <assign statement>)
{
    [statements]
}
```

###While Statement
```javascript
[modifier] while(<condition>)
{
    [statements]
}
```

###Do While Statement
```javascript
[modifier] do
{
    [statements]
} while(<condition>)
```