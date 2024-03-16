# Calculator commands

## Usage of commands
### Commands that takes 1 value
For commands like `abs` that takes just one value, you need to type:
```
...
>>> -1
stack : ..., -1
>>> abs
stack: ..., 1
```
They only effect the last element of the stack
### Commands that takes 2 values
For commands like `mod` that takes 2 values, you need to type:
```
stack: 10, 3
>>> mod
stack: 1
```
### Commands that takes whole list
For commands line `avg` that needs multiple values, you need to type: 
```
stack: 1, 2, 3
>>> avg
stack: 2
```
Or add `keep` end of command to not clear list:
```
stack: 1, 2, 3
>>> avg keep
stack: 1, 2, 3, 2
```
## List of commands
Here is the list of commands and what they are doing.
Some commands can panic and crash the calculator, if does please open a new issue. Thanks.
|Command|Description|
|---|---|
|abs|Changes last element of the stack with his absolute value.|
|avg|Calculates the average of all the elements on the stack. If `keep` is provided, the average will be added on top.|
|clean|Clears the command terminal.|
|clear|Clears whole stack, makes nothing left.|
|del|Pops last element out of stack.|
|fact|Takes factorial number. Float-factorials are supported (like 1.5! ~= 1.3) As a warning, this can lead to a panic because of overflow.|
|flip|Flips the sign of top of the stack.|
|int|Drops decimals of the float and converts it to a integer.|
|log|Calculates base e logarithm.|
|log2|Calculates base 2 logarithm.|
|log10|Calculates base 10 logarithm.|
|max|Takes largest value of the stack, and pushes it into the stack.|
|min|Takes smallest value of the stack, and pushes it into the stack.|
|mod|If the values are integers, applies `%` operator on last 2 items.|

## Functions that will be added in future
- Trigonometric functions
- Functions to save/load stacks to the memory/disk
Use issues for asking new commands. Thanks :heart: 