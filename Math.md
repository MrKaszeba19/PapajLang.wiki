**Math** is a package of functions for [PapajScript](PapajScript). This package contains advanced mathematical functions. It was released on May 14, 2020. 

## List of Math functions

**Note**: If you do not want to type `Math.` every time, just type `@use(Math)` before. However, if you want to stop using the package, type `@unuse(Math)`.

Package Function | Syntax | Output type | Purpose
---------------- | ------ | ----------- | -------
String.between | STR1 NUM1 NUM2 function | String | Extracts a substring from a string S1 positioned between N1 and N2
Math.PI | (no args) Math.PI | Number | π (pi) number, π ≈ 3.1415926535897
Math.EU | (no args) Math.EU | Number | Euler's number, e ≈ 2.7182818284590
Math.FI | (no args) Math.FI | Number | Golden ratio, φ ≈ 1.6180339887498
Math.EM | (no args) Math.EM | Number | Euler-Mascheroni constant γ ≈ 0.5772156649015
Math.choose | NUM1 NUM2 Math.choose | Number | Binomial coefficient; N1 = n, N2 = k
Math.gcd | NUM1 NUM2 Math.gcd | Number | Greatest Common Divisor
Math.lcm | NUM1 NUM2 Math.lcm | Number | Least Common Multiplier 
Math.log | NUM1 NUM2 Math.log | Number | Logarithm of N1 to base N2
Math.lbin | NUM1 Math.lbin | Number | Binary logarithm of N1
Math.exp | NUM1 Math.exp | Number | Euler's number raised to the power of N1
Math.abs | NUM1 Math.abs | Number | Absolute value
Math.! | NUM1 Math.! | Number | factorial
Math.factorial | NUM1 Math.factorial | Number | factorial
Math.sin | NUM1 Math.sin | Number | sine
Math.cos | NUM1 Math.cos | Number | cosine
Math.tan | NUM1 Math.tan | Number | tangent
Math.cot | NUM1 Math.cot | Number | cotangent
Math.sec | NUM1 Math.sec | Number | secant
Math.csc | NUM1 Math.csc | Number | cosecant
Math.ln | NUM1 Math.ln | Number | natural logarithm
Math.fibonacci | NUM1 Math.fibonacci | Number | Fibonacci number
Math.round | Math.round | Number | round
Math.floor | NUM1 Math.floor | Number | floor
Math.ceiling | NUM1 Math.ceiling | Number | ceiling
Math.isPrime | NUM1 Math.isPrime | Boolean | returns `TRUE` if a number is a prime, otherwise it returns `FALSE`
Math.isEven | NUM1 Math.isEven | Boolean | checks if a number is even
Math.isOdd | NUM1 Math.isEven | Boolean | checks if a number is odd
Math.isInteger | NUM1 Math.isInteger | Boolean | checks if a number is integer
Math.Gamma | NUM1 Math.Gamma | Number | Returns a [Gamma function](https://en.wikipedia.org/wiki/Gamma_function) value
Math.distNormStd | NUM1 Math.distNormStd | Number | Returns a [CDF](https://en.wikipedia.org/wiki/Cumulative_distribution_function) (i.e. P(X ≤ NUM1)) of standard normal distribution (μ = 0, σ = 1)
Math.distNorm | NUM1 NUM2 NUM3 Math.distNorm | Number | Returns a [CDF](https://en.wikipedia.org/wiki/Cumulative_distribution_function) (i.e. P(X ≤ NUM1)) of normal distribution (μ = NUM2, σ = NUM3)
