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

### Stack aggregating functions
Package Function | Syntax | Output type | Purpose
---------------- | ------ | ----------- | -------
sum | N1 function | Number | sum of the last N1 values of the stack
product | N1 function | Number | product of the last N1 values of the stack
count | N1 function | Number | amount of the last N1 values of the stack (stack's size)
size | N1 function | Number | as above, but don't clear the stack
all | N1 function | Number | as above
avg | N1 function | Number | mean of the last N1 values of the stack
max | N1 function | Number | maximum value of the last N1 values of the stack
min | N1 function | Number | minimum value of the last N1 values of the stack
median | N1 function | Number | median of the last N1 values of the stack
variance | N1 function | Number | variance of the last N1 values of the stack
stddev | N1 function | Number | stddev of the last N1 values of the stack

### Stack manipulating functions
Package Function | Syntax | Output type | Purpose
---------------- | ------ | ----------- | -------
rev | N1 function | none | reverse the last N1 values of the stack
reverse | (*no args*) function | none | reverses the entire stack
clone | N1 function | set of Entity | Clone the last N1 values of the stack
keep | N1 function | none | Keep the last N1 values of the stack
copy | N1 function | set of Entity | Copy the last N1 values of the stack
sort | N1 function | none | Sort the values of the last N1 values of the stack
strsort | N1 function | none | Sort the strings of the last N1 values of the stack alphabetically
mcopy | N1 function | none | Copy the top n values on the stack and put them on the stack in reversed order
rem | (*no args*) function | none | Remove a value from the top of the stack
clear | (*no args*) function | none | Clear entire stack

### Stack generating functions
Package Function | Syntax | Output type | Purpose
---------------- | ------ | ----------- | -------
seq | NUM1 NUM2 NUM3 | set of Number | generate an arithmetical sequence from NUM1 to NUM3 by step of NUM2 and put it on the stack
gseq | NUM1 NUM2 NUM3 | set of Number | generate a geometrical sequence from NUM1 to NUM3 by quotient of NUM2 and put it on the stack
seql | NUM1 NUM2 NUM3 | set of Number | generate an arithmetical sequence of NUM3 numbers, starting with NUM1 and having step of NUM2, and put it on the stack
gseql | NUM1 NUM2 NUM3 | set of Number | generate a geometrical sequence of NUM3 numbers, starting with NUM1 and having quotient of NUM2, and put it on the stack

### Other

| Package Function | Syntax | Output type | Purpose |
| ---------------- | ------ | ----------- | ------- |
| makeChar | NUM1 function | String | assuming N1 is an ASCII code, it returns a char from the ASCII table
| getAscii | STR1 function | Number | Return an ASCII code number of a char S1 (it must be a single char)

## Examples and protips
**Protips:**
- `2 3 +` gives 5
- `10 times rand` gives 10 random numbers of a range [0,1)
- `5 times 2 sum` sums five 2's
- `5 times scan all sum` sums five numbers scanned by an input
- `2 3 4 5 6 2 avg` brings a result of 5.5, as avg(5,6) = 5.5. The bottom values stay on the stack and now the stack looks like `2 3 4 5.5`.
- `2 3 4 5 6 all avg` brings a result of 4, as avg(2,3,4,5,6) = 4.
- `5 3 8 10 32.5 4 Math.sin 2 2 + 5 10 all sum` sums all values previously put on the stack
- `1 1 8 seq` generates "1 2 3 4 5 6 7 8"
- `1 3 8 seql` generates "1 4 7 10 13 16 19 22"
- `8 2 1 gseq` generates "8 4 2 1"
- `8 -1 10 gseql` generates "8 -8 8 -8 8 -8 8 -8 8 -8"
- `1 2 3 4 reverse` transforms into "4 3 2 1"
- `5 10 times clone` generates "5 5 5 5 5 5 5 5 5 5 5"
- `5 4 3 2 1  2 keep` results in a stack of "2 1"
- `5 4 3 2 1  2 copy` results in a stack of "5 4 3 2 1 2 1"
- `5 4 3 2 1  2 mcopy` results in a stack of "5 4 3 2 1 1 2"
- `5 4 3 2 1  2 all sort` results in a stack of "1 2 2 3 4 5"
- `5 4 3 1 7 2  3 rev` results in a stack of "5 4 3 2 7 1"

**Protips:**
- `size copy` (or `all copy`) replicates the stack (e.g. `1 2 3 4 size copy` results in "1 2 3 4 1 2 3 4"), and `size 2 / keep` halves the stack and lets the new one stay, e.g. after you don't need a replication anymore. If you want to keep the "old stack", just use `reverse size 2 / keep reverse` - assuming the sizes of "old stack" and the "new stack" are the same.
- `size mcopy` creates a mirrored stack (e.g. `1 2 3 4 size mcopy` results in "1 2 3 4 4 3 2 1")


