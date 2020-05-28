**Vanilla** is a *de facto* package of functions for [PapajScript](PapajScript). This package contains all basic functions for PS. It was 'released' on May 28, 2020, however it existed since the birth of RPN Calculator in 2014. 

## List of Vanilla functions

**Note**: 
- If you do not want to type `Array.` every time, just type `@use(Array)` before. However, if you want to stop using the package, type `@unuse(Array)`.
- The arrays are indexed starting from 0, i.e. 0th element of Array means the "real-life" first one.

### Constants

Package Function | Syntax | Output type | Purpose
---------------- | ------ | ----------- | -------
TRUE | (no args) function | Boolean | A logical value of TRUE
FALSE | (no args) function | Boolean | A logical value of FALSE
[] | (no args) function | Array | A logical value of TRUE
EXC | (no args) function | Exception | An empty exception

### Type casting

Package Function | Syntax | Output type | Purpose
---------------- | ------ | ----------- | -------
toString | ENT1 function | String | convert to a string
toNumber | ENT1 function | Number | convert to a number
toBoolean | ENT1 function | Boolean | convert to a logical value (TRUE or FALSE)
toArray | ENT1 function | Array | build an array from N elements of the stack
toException | ENT1 function | Exception | build an exception (if X is a string, then it creates an unraised exception with this string message)
raiseException | ENT1 function | Exception | same as above, but it raises exception too

