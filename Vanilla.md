**Vanilla** is a *de facto* package of functions for [PapajScript](PapajScript). This package contains all basic functions for PS. It was 'released' on May 28, 2020, however it existed since the birth of RPN Calculator in 2014. 

## List of Vanilla functions

**Note**: 
- If you do not want to type `Array.` every time, just type `@use(Array)` before. However, if you want to stop using the package, type `@unuse(Array)`.
- The arrays are indexed starting from 0, i.e. 0th element of Array means the "real-life" first one.

### Constants

Package Function | Output type | Purpose
---------------- | ----------- | -------
TRUE | Boolean | A logical value of TRUE
FALSE | Boolean | A logical value of FALSE
NULL | Null | Null
[] | Array | An empty array
EXC | Exception | An empty exception

### Type casting

Package Function | Syntax | Output type | Purpose
---------------- | ------ | ----------- | -------
toString | ENT1 function | String | convert to a string
toNumber | ENT1 function | Number | convert to a number
toBoolean | ENT1 function | Boolean | convert to a logical value (TRUE or FALSE)
toArray | ENT1 function | Array | build an array from N elements of the stack
toException | ENT1 function | Exception | build an exception (if X is a string, then it creates an unraised exception with this string message)
raiseException | ENT1 function | Exception | same as above, but it raises exception too

### Mathematical functions
| Package Function | Syntax | Output type | Purpose |
| ---------------- | ------ | ----------- | ------- |
| + | NUM1 NUM2 function | Number | add 
| - | NUM1 NUM2 function | Number | substract
| * | NUM1 NUM2 function | Number | multiply
| / | NUM1 NUM2 function | Number | divide
| ^ | NUM1 NUM2 function | Number | power
| pow | NUM1 NUM2 function | Number | power
| root | NUM1 NUM2 function | Number | root
| div | NUM1 NUM2 function | Number | integer division (`-5 3 div` returns `-1`)
| mod | NUM1 NUM2 function | Number | modulo (`-5 3 mod` returns `-2`)

## Examples
- `2 3 +` gives 5


