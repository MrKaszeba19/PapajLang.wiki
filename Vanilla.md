**Vanilla** is a *de facto* package of functions for [PapajScript](PapajScript). This package contains all basic functions for PS. It was 'released' on May 28, 2020, however it existed since the birth of RPN Calculator in 2014. 

## List of Vanilla functions

**Note:**
- The vanilla functions do not require attaching them by `@use(Vanilla)` and they cannot be unattached. Moreover, they don't require the prefix `Vanilla.` – just type `toString` instead of `Vanilla.toString`.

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
| ++ | NUM1 function | Number | increment
| inc | NUM1 function | Number | increment
| -- | NUM1 function | Number | decrement
| dec | NUM1 function | Number | decrement
| sqrt | NUM1 function | Number | suqare root
| trunc | NUM1 function | Number | truncate
| random | NUM1 function | Number | Return a random integer from a range [0; N1-1]
| rand | (*no args*) function | Number | Return a random real from a range [0; 1)

### Conditionals and loops
Package Function | Syntax | Output type | Purpose
---------------- | ------ | ----------- | -------
callIf | BOO1 FUN1 function | none | Calls a function FUN1 whether FOO1 = `TRUE`
callUnless | BOO1 FUN1 function | none | Calls a function FUN1 whether BOO1 = `FALSE`
times | NUM1 function | none | Do the next thing N1 times

###

### Other

| Package Function | Syntax | Output type | Purpose |
| ---------------- | ------ | ----------- | ------- |
| makeChar | NUM1 function | String | assuming N1 is an ASCII code, it returns a char from the ASCII table
| getAscii | STR1 function | Number | Return an ASCII code number of a char S1 (it must be a single char)

## Examples
- `2 3 +` gives 5
- `10 times rand` gives 10 random numbers of a range [0,1)


