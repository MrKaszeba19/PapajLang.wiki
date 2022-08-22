**Number** is a package of functions for [PapajScript](PapajScript). This package contains basic mathematical functions for numbers. It was released on August 22, 2022. 

## List of current Number functions

**Notes**: 
- If you do not want to type `Number.` every time, just type `@use(Number)` before. However, if you want to stop using the package, type `@unuse(Number)`.

Package Function | Syntax | Output type | Purpose | Since
---------------- | ------ | ----------- | ------- | -----
Math.sqr | NUM1 function | Number | Raise a number to the power of 2 | [0.5.1](Khaf)
Math.cub | NUM1 function | Number | Raise a number to the power of 3 | [0.5.1](Khaf).2
Math.inv | NUM1 function | Number | Return 1/x | [0.5.1](Khaf).2
Math.cbrt | NUM1 function | Number | cubic root | [0.5.1](Khaf)
Math.log | NUM1 NUM2 function | Number | Logarithm of N1 to base N2 | [0.4.3](Tet)
Math.lbin | NUM1 function | Number | Binary logarithm of N1 | [0.4.3](Tet)
Math.log2 | NUM1 function | Number | Binary logarithm of N1 | [0.5.1](Khaf)
Math.ldec | NUM1 function | Number | Decimal logarithm of N1 (to base 10) | [0.5.1](Khaf)
Math.log10 | NUM1 function | Number | Decimal logarithm of N1 (to base 10) | [0.5.1](Khaf)
Math.lhex | NUM1 function | Number | Hexadecimal logarithm of N1 (to base 16) | [0.5.1](Khaf)
Math.log16 | NUM1 function | Number | Hexadecimal logarithm of N1 (to base 16) | [0.5.1](Khaf)
Math.abs | NUM1 function | Number | Absolute value | [0.4.3](Tet)
Math.factorial | NUM1 function | Number | Factorial | [0.4.3](Tet)
Math.sign | NUM1 function | Number | Sign function (`-1` if N1 is negative, `1` if N is positive, `0` if N1 = 0) | [0.5.2](Lamed)
Math.sgn | NUM1 function | Number | Alias for `Math.sign` | [0.5.2](Lamed)
Math.round | NUM1 function | Number | round | [0.4.3](Tet)
Math.floor | NUM1 function | Number | floor | [0.4.3](Tet)
Math.ceiling | NUM1 function | Number | ceiling | [0.4.3](Tet)
Math.isPrime | NUM1 function | Boolean | returns `TRUE` if a number is a prime, otherwise it returns `FALSE` | [0.4.3](Tet)
Math.isEven | NUM1 function | Boolean | checks if a number is even | [0.4.3](Tet)
Math.isOdd | NUM1 function | Boolean | checks if a number is odd | [0.4.3](Tet)
Math.isInteger | NUM1 function | Boolean | checks if a number is integer | [0.4.3](Tet)
Math.isNatural | NUM1 function | Boolean | checks if a number is natural (non-negative integer) | [0.5.1](Khaf)


