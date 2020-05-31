**Math** is a package of functions for [PapajScript](PapajScript). This package contains advanced mathematical functions. It was released on May 14, 2020. 

## List of Math functions

**Note**: If you do not want to type `Math.` every time, just type `@use(Math)` before. However, if you want to stop using the package, type `@unuse(Math)`.

Package Function | Syntax | Output type | Purpose
---------------- | ------ | ----------- | -------
Math.PI | (*no args*) function | Number | π (pi) number, π ≈ 3.1415926535897
Math.EU | (*no args*) function | Number | Euler's number, e ≈ 2.7182818284590
Math.FI | (*no args*) function | Number | Golden ratio, φ ≈ 1.6180339887498
Math.EM | (*no args*) function | Number | Euler-Mascheroni constant γ ≈ 0.5772156649015
Math.choose | NUM1 NUM2 function | Number | Binomial coefficient; N1 = n, N2 = k
Math.gcd | NUM1 NUM2 function | Number | Greatest Common Divisor
Math.lcm | NUM1 NUM2 function | Number | Least Common Multiplier 
Math.log | NUM1 NUM2 function | Number | Logarithm of N1 to base N2
Math.lbin | NUM1 function | Number | Binary logarithm of N1
Math.exp | NUM1 function | Number | Euler's number raised to the power of N1
Math.abs | NUM1 function | Number | Absolute value
Math.! | NUM1 function | Number | factorial
Math.factorial | NUM1 function | Number | factorial
Math.sin | NUM1 function | Number | sine
Math.cos | NUM1 function | Number | cosine
Math.tan | NUM1 function | Number | tangent
Math.cot | NUM1 function | Number | cotangent
Math.sec | NUM1 function | Number | secant
Math.csc | NUM1 function | Number | cosecant
Math.arcsin | NUM1 function | Number | arcsine
Math.arccos | NUM1 function | Number | arccosine
Math.arctan | NUM1 function | Number | arctangent
Math.arccot | NUM1 function | Number | arccotangent
Math.sinh | NUM1 function | Number | hyperbolic sine
Math.cosh | NUM1 function | Number | hyperbolic cosine
Math.tanh | NUM1 function | Number | hyperbolic tangent
Math.coth | NUM1 function | Number | hyperbolic cotangent
Math.sech | NUM1 function | Number | hyperbolic secant
Math.csch | NUM1 function | Number | hyperbolic cosecant
Math.arcsinh | NUM1 function | Number | hyperbolic arcsine
Math.arccosh | NUM1 function | Number | hyperbolic arccosine
Math.arctanh | NUM1 function | Number | hyperbolic arctangent
Math.arccoth | NUM1 function | Number | hyperbolic arccotangent
Math.toDegrees | NUM1 function | Number | convert radians to degrees
Math.toRadians | NUM1 function | Number | convert degrees to radians
Math.ln | NUM1 function | Number | natural logarithm
Math.fibonacci | NUM1 function | Number | Fibonacci number
Math.round | NUM1 function | Number | round
Math.floor | NUM1 function | Number | floor
Math.ceiling | NUM1 function | Number | ceiling
Math.isPrime | NUM1 function | Boolean | returns `TRUE` if a number is a prime, otherwise it returns `FALSE`
Math.isEven | NUM1 function | Boolean | checks if a number is even
Math.isOdd | NUM1 function | Boolean | checks if a number is odd
Math.isInteger | NUM1 function | Boolean | checks if a number is integer
Math.Gamma | NUM1 function | Number | Returns a [Gamma function](https://en.wikipedia.org/wiki/Gamma_function) value
Math.distNormStd | NUM1 function | Number | Returns a [CDF](https://en.wikipedia.org/wiki/Cumulative_distribution_function) (i.e. P(X ≤ NUM1)) of standard normal distribution (μ = 0, σ = 1)
Math.funcNormStd | NUM1 function | Number | Returns a [PDF](https://en.wikipedia.org/wiki/Probability_density_function) (i.e. f(NUM1)) of standard normal distribution (μ = 0, σ = 1)
Math.randomNormStd | (*no args*) function | Number | Generate a random number using standard normal distribution (μ = 0, σ = 1)
Math.genNormStd | N1 function | set of Number | Generate N1 random numbers using standard normal distribution (μ = 0, σ = 1)
Math.distNorm | NUM1 NUM2 NUM3 function | Number | Returns a [CDF](https://en.wikipedia.org/wiki/Cumulative_distribution_function) (i.e. P(X ≤ NUM1)) of normal distribution (μ = NUM2, σ = NUM3)
Math.funcNorm | NUM1 NUM2 NUM3 function | Number | Returns a [PDF](https://en.wikipedia.org/wiki/Probability_density_function) (i.e. f(NUM1)) of normal distribution (μ = NUM2, σ = NUM3)
Math.randomNorm | NUM1 NUM2 function | Number | Generate a random number using normal distribution (μ = NUM1, σ = NUM2)
Math.genNorm | NUM1 NUM2 NUM3 function | set of Number | Generate N1 random numbers using normal distribution (μ = NUM2, σ = NUM3)
Math.distBinom | NUM1 NUM2 NUM3 function | Number | Returns a [CDF](https://en.wikipedia.org/wiki/Cumulative_distribution_function) (i.e. P(X ≤ NUM1)) of binomial distribution (n = NUM2, p = NUM3)
Math.funcBinom | NUM1 NUM2 NUM3 function | Number | Returns a [PMF](https://en.wikipedia.org/wiki/Probability_mass_function) (i.e. P(X = NUM1)) of binomial distribution (n = NUM2, p = NUM3)
Math.randomBinom | NUM1 NUM2 function | Number | Generate a random number using binomial distribution (n = NUM1, p = NUM2)
Math.genBinom | NUM1 NUM2 NUM3 function | set of Number | Generate N1 random numbers using binomial distribution (n = NUM2, p = NUM3)
Math.distGeom | NUM1 NUM2 function | Number | Returns a [CDF](https://en.wikipedia.org/wiki/Cumulative_distribution_function) (i.e. P(X ≤ NUM1)) of geometrical distribution (p = NUM2)
Math.funcGeom | NUM1 NUM2 function | Number | Returns a [PMF](https://en.wikipedia.org/wiki/Probability_mass_function) (i.e. P(X = NUM1)) of geometrical distribution (p = NUM2)
Math.randomGeom | NUM1 function | Number | Generate a random number using geometrical distribution (p = NUM1)
Math.genGeom | NUM1 NUM2 function | set of Number | Generate N1 random numbers using geometrical distribution (p = NUM2)
Math.distExp | NUM1 NUM2 function | Number | Returns a [CDF](https://en.wikipedia.org/wiki/Cumulative_distribution_function) (i.e. P(X ≤ NUM1)) of exponential distribution (λ = NUM2)
Math.funcExp | NUM1 NUM2 function | Number | Returns a [PDF](https://en.wikipedia.org/wiki/Probability_density_function) (i.e. f(NUM1)) of exponential distribution (λ = NUM2)
Math.randomExp | NUM1 function | Number | Generate a random number using exponential distribution (λ = NUM1)
Math.genExp | NUM1 NUM2 function | set of Number | Generate N1 random numbers using exponential distribution (λ = NUM2)
Math.distPoisson | NUM1 NUM2 function | Number | Returns a [CDF](https://en.wikipedia.org/wiki/Cumulative_distribution_function) (i.e. P(X ≤ NUM1)) of Poisson distribution (λ = NUM2)
Math.funcPoisson | NUM1 NUM2 function | Number | Returns a [PMF](https://en.wikipedia.org/wiki/Probability_mass_function) (i.e. P(X = NUM1)) of Poisson distribution (λ = NUM2)
Math.randomPoisson | NUM1 function | Number | Generate a random number using Poisson distribution (λ = NUM1)
Math.genPoisson | NUM1 NUM2 function | set of Number | Generate N1 random numbers using Poisson distribution (λ = NUM2)
