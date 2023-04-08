**Math** is a package of functions for [PapajScript](PapajScript). This package contains advanced mathematical functions. It was released on May 14, 2020. 

## List of current Math functions

**Notes**: 
- If you do not want to type `Math.` every time, just type `@use(Math)` before. However, if you want to stop using the package, type `@unuse(Math)`.
- The version [0.5.1](Khaf).1 is the last version where you can use `Math.` functions without running `@use(Math)`. Starting from April 16, 2021, all `Math` functions require to be activated by `@use(Math)`


### Constants
Package Function | Syntax | Output type | Purpose | Since
---------------- | ------ | ----------- | ------- | -----
Math.PI | (*no args*) function | Number | π (pi) number, π ≈ 3.1415926535897 | [0.4.3](Tet)
Math.EU | (*no args*) function | Number | Euler's number, e ≈ 2.7182818284590 | [0.4.3](Tet)
Math.FI | (*no args*) function | Number | Golden ratio, φ ≈ 1.6180339887498 | [0.4.3](Tet)
Math.EM | (*no args*) function | Number | Euler-Mascheroni constant γ ≈ 0.5772156649015 | [0.4.3](Tet)

### General purpose
Package Function | Syntax | Output type | Purpose | Since
---------------- | ------ | ----------- | ------- | -----
Math.choose | NUM1 NUM2 function | Number | Binomial coefficient; N1 = n, N2 = k | [0.4.3](Tet)
Math.gcd | NUM1 NUM2 function | Number | Greatest Common Divisor | [0.4.3](Tet)
Math.lcm | NUM1 NUM2 function | Number | Least Common Multiplier | [0.4.3](Tet)
Math.fibonacci | NUM1 function | Number | Fibonacci number | [0.4.3](Tet)
Math.divides | NUM1 NUM2 function | Boolean | Returns TRUE if NUM1 divides NUM2 (i.e. `NUM1 mod NUM2 = 0`), and returns FALSE otherwise | [0.5.1](Khaf).1
Math.gamma | NUM1 function | Number | Returns a [Gamma function](https://en.wikipedia.org/wiki/Gamma_function) value | [0.5.1](Khaf)
Math.gammaln | NUM1 function | Number | Returns a natural logarithm of [Gamma function](https://en.wikipedia.org/wiki/Gamma_function) value | [0.5.1](Khaf)
Math.erf | NUM1 function | Number | error function | [0.5.2](Lamed) 
Math.erfc | NUM1 function | Number | complementary error function | [0.5.2](Lamed) 
Math.randomIntRange | NUM1 NUM2 function | Number | Get a random integer from the range of [a, b] | [0.5.2](Lamed) 
Math.randomRealRange | NUM1 NUM2 function | Number | Get a random real number from the range of [a, b) | [0.5.2](Lamed) 

### Trigonometric and hyperbolic functions
Package Function | Syntax | Output type | Purpose | Since
---------------- | ------ | ----------- | ------- | -----
Math.sin | NUM1 function | Number | sine | [0.4.3](Tet)
Math.cos | NUM1 function | Number | cosine | [0.4.3](Tet)
Math.tan | NUM1 function | Number | tangent | [0.4.3](Tet)
Math.cot | NUM1 function | Number | cotangent | [0.4.3](Tet)
Math.sec | NUM1 function | Number | secant | [0.4.3](Tet)
Math.csc | NUM1 function | Number | cosecant | [0.4.3](Tet)
Math.arcsin | NUM1 function | Number | arcsine | [0.5.0](Yod)
Math.arccos | NUM1 function | Number | arccosine | [0.5.0](Yod)
Math.arctan | NUM1 function | Number | arctangent | [0.5.0](Yod)
Math.arccot | NUM1 function | Number | arccotangent | [0.5.0](Yod)
Math.arcsec | NUM1 function | Number | arcsecant | [0.5.2](Lamed)
Math.arccsc | NUM1 function | Number | arccosecant | [0.5.2](Lamed)
Math.sinh | NUM1 function | Number | hyperbolic sine | [0.5.0](Yod)
Math.cosh | NUM1 function | Number | hyperbolic cosine | [0.5.0](Yod)
Math.tanh | NUM1 function | Number | hyperbolic tangent | [0.5.0](Yod)
Math.coth | NUM1 function | Number | hyperbolic cotangent | [0.5.0](Yod)
Math.sech | NUM1 function | Number | hyperbolic secant | [0.5.0](Yod)
Math.csch | NUM1 function | Number | hyperbolic cosecant | [0.5.0](Yod)
Math.arsinh | NUM1 function | Number | hyperbolic area sine | [0.5.2](Lamed)
Math.arcosh | NUM1 function | Number | hyperbolic area cosine | [0.5.2](Lamed)
Math.artanh | NUM1 function | Number | hyperbolic area tangent | [0.5.2](Lamed)
Math.arcoth | NUM1 function | Number | hyperbolic area cotangent | [0.5.2](Lamed)
Math.arsech | NUM1 function | Number | hyperbolic area secant | [0.5.2](Lamed)
Math.arcsch | NUM1 function | Number | hyperbolic area cosecant | [0.5.2](Lamed)
Math.toDegrees | NUM1 function | Number | convert radians to degrees | [0.5.0](Yod)
Math.toRadians | NUM1 function | Number | convert degrees to radians | [0.5.0](Yod)

### Statistics – general functions

Package Function | Syntax | Output type | Purpose | Since
---------------- | ------ | ----------- | ------- | -----
Math.moment | ARR1 NUM1 function | Number | N-th moment of the elements of A1 | [0.5.2](Lamed)
Math.quantile | ARR1 NUM1 function | Number | a (1/N)-quantile of A1 (i.e. if `N1 = 0.25 = 1/4`, then the first 4-quantile, and if `N1 = 0.5 = 2/4` then the second 4-quantile etc.) | [0.5.2](Lamed)
Math.tertile | ARR1 NUM1 function | Number | the N1-th tertile (3-quantile) | [0.5.2](Lamed)
Math.quartile | ARR1 NUM1 function | Number | the N1-th quartile (4-quantile) | [0.5.2](Lamed)
Math.octile | ARR1 NUM1 function | Number | the N1-th octile (8-quantile) | [0.5.2](Lamed)
Math.decile | ARR1 NUM1 function | Number | the N1-th decile (10-quantile) | [0.5.2](Lamed)
Math.hexadecile | ARR1 NUM1 function | Number | the N1-th hexadecile (16-quantile) | [0.5.2](Lamed)
Math.percentile | ARR1 NUM1 function | Number | the N1-th percentile (100-quantile) | [0.5.2](Lamed)
Math.skewness | ARR1 function | Number | skewness coefficient of A1 | [0.5.3](Mem)
Math.kurtosis | ARR1 function | Number | kurtosis coefficient of A1 | [0.5.3](Mem)
Math.kurtosis3 | ARR1 function | Number | excess kurtosis coefficient of A1 (kurtosis - 3) | [0.5.3](Mem)
Math.excessKurtosis | ARR1 function | Number | same as `Math.kurtosis3` | [0.5.3](Mem)


### Statistics – distribution functions
Package Function | Syntax | Output type | Purpose | Since
---------------- | ------ | ----------- | ------- | -----
Math.distNormStd | NUM1 function | Number | Returns a [CDF](https://en.wikipedia.org/wiki/Cumulative_distribution_function) (i.e. P(X ≤ NUM1)) of standard normal distribution (μ = 0, σ = 1) | [0.4.3](Tet)
Math.funcNormStd | NUM1 function | Number | Returns a [PDF](https://en.wikipedia.org/wiki/Probability_density_function) (i.e. f(NUM1)) of standard normal distribution (μ = 0, σ = 1) | [0.5.0](Yod)
Math.randomNormStd | (*no args*) function | Number | Generate a random number using standard normal distribution (μ = 0, σ = 1) | [0.5.0](Yod)
Math.genNormStd | NUM1 function | set of Number | Generate N1 random numbers using standard normal distribution (μ = 0, σ = 1) | [0.5.0](Yod)
Math.distNorm | NUM1 NUM2 NUM3 function | Number | Returns a [CDF](https://en.wikipedia.org/wiki/Cumulative_distribution_function) (i.e. P(X ≤ NUM1)) of normal distribution (μ = NUM2, σ = NUM3) | [0.4.3](Tet)
Math.funcNorm | NUM1 NUM2 NUM3 function | Number | Returns a [PDF](https://en.wikipedia.org/wiki/Probability_density_function) (i.e. f(NUM1)) of normal distribution (μ = NUM2, σ = NUM3) | [0.5.0](Yod)
Math.randomNorm | NUM1 NUM2 function | Number | Generate a random number using normal distribution (μ = NUM1, σ = NUM2) | [0.5.0](Yod)
Math.genNorm | NUM1 NUM2 NUM3 function | set of Number | Generate N1 random numbers using normal distribution (μ = NUM2, σ = NUM3) | [0.5.0](Yod)
Math.distBinom | NUM1 NUM2 NUM3 function | Number | Returns a [CDF](https://en.wikipedia.org/wiki/Cumulative_distribution_function) (i.e. P(X ≤ NUM1)) of binomial distribution (n = NUM2, p = NUM3) | [0.5.0](Yod)
Math.funcBinom | NUM1 NUM2 NUM3 function | Number | Returns a [PMF](https://en.wikipedia.org/wiki/Probability_mass_function) (i.e. P(X = NUM1)) of binomial distribution (n = NUM2, p = NUM3) | [0.5.0](Yod)
Math.randomBinom | NUM1 NUM2 function | Number | Generate a random number using binomial distribution (n = NUM1, p = NUM2) | [0.5.0](Yod)
Math.genBinom | NUM1 NUM2 NUM3 function | set of Number | Generate N1 random numbers using binomial distribution (n = NUM2, p = NUM3) | [0.5.0](Yod)
Math.distGeom | NUM1 NUM2 function | Number | Returns a [CDF](https://en.wikipedia.org/wiki/Cumulative_distribution_function) (i.e. P(X ≤ NUM1)) of geometrical distribution (p = NUM2) | [0.5.0](Yod)
Math.funcGeom | NUM1 NUM2 function | Number | Returns a [PMF](https://en.wikipedia.org/wiki/Probability_mass_function) (i.e. P(X = NUM1)) of geometrical distribution (p = NUM2) | [0.5.0](Yod)
Math.randomGeom | NUM1 function | Number | Generate a random number using geometrical distribution (p = NUM1) | [0.5.0](Yod)
Math.genGeom | NUM1 NUM2 function | set of Number | Generate N1 random numbers using geometrical distribution (p = NUM2) | [0.5.0](Yod)
Math.distExp | NUM1 NUM2 function | Number | Returns a [CDF](https://en.wikipedia.org/wiki/Cumulative_distribution_function) (i.e. P(X ≤ NUM1)) of exponential distribution (λ = NUM2) | [0.5.0](Yod)
Math.funcExp | NUM1 NUM2 function | Number | Returns a [PDF](https://en.wikipedia.org/wiki/Probability_density_function) (i.e. f(NUM1)) of exponential distribution (λ = NUM2) | [0.5.0](Yod)
Math.randomExp | NUM1 function | Number | Generate a random number using exponential distribution (λ = NUM1) | [0.5.0](Yod)
Math.genExp | NUM1 NUM2 function | set of Number | Generate N1 random numbers using exponential distribution (λ = NUM2) | [0.5.0](Yod)
Math.distPoisson | NUM1 NUM2 function | Number | Returns a [CDF](https://en.wikipedia.org/wiki/Cumulative_distribution_function) (i.e. P(X ≤ NUM1)) of Poisson distribution (λ = NUM2) | [0.5.0](Yod)
Math.funcPoisson | NUM1 NUM2 function | Number | Returns a [PMF](https://en.wikipedia.org/wiki/Probability_mass_function) (i.e. P(X = NUM1)) of Poisson distribution (λ = NUM2) | [0.5.0](Yod)
Math.randomPoisson | NUM1 function | Number | Generate a random number using Poisson distribution (λ = NUM1) | [0.5.0](Yod)
Math.genPoisson | NUM1 NUM2 function | set of Number | Generate N1 random numbers using Poisson distribution (λ = NUM2) | [0.5.0](Yod)
Math.distGamma | NUM1 NUM2 NUM3 function | Number | Returns a [CDF](https://en.wikipedia.org/wiki/Cumulative_distribution_function) (i.e. P(X ≤ NUM1)) of the shape-rate gamma distribution (α = k = NUM2, β = 1/θ = NUM3) | [0.5.1](Khaf)
Math.funcGamma | NUM1 NUM2 NUM3 function | Number | Returns a [PDF](https://en.wikipedia.org/wiki/Probability_density_function) (i.e. f(NUM1)) of the shape-rate gamma distribution (α = k = NUM2, β = 1/θ = NUM3) | [0.5.1](Khaf)
Math.randomGamma | NUM1 NUM2 function | Number | Generate a random number using the shape-rate gamma distribution (α = k = NUM1, β = 1/θ = NUM2) | [0.5.1](Khaf)
Math.genGamma | NUM1 NUM2 NUM3 function | set of Number | Generate N1 random numbers using the shape-rate gamma distribution (α = k = NUM2, β = 1/θ = NUM3) | [0.5.1](Khaf)
Math.distChiSq | NUM1 NUM2 function | Number | Returns a [CDF](https://en.wikipedia.org/wiki/Cumulative_distribution_function) (i.e. P(X ≤ NUM1)) of chi-squared distribution (ν = NUM2) | [0.5.1](Khaf)
Math.funcChiSq | NUM1 NUM2 function | Number | Returns a [PDF](https://en.wikipedia.org/wiki/Probability_density_function) (i.e. f(NUM1)) of chi-squared distribution (ν = NUM2) | [0.5.1](Khaf)
Math.randomChiSq | NUM1 function | Number | Generate a random number using chi-squared distribution (ν = NUM1) | [0.5.1](Khaf)
Math.genChiSq | NUM1 NUM2 function | set of Number | Generate N1 random numbers using chi-squared distribution (ν = NUM2) | [0.5.1](Khaf)
Math.distErlang | NUM1 NUM2 NUM3 function | Number | Returns a [CDF](https://en.wikipedia.org/wiki/Cumulative_distribution_function) (i.e. P(X ≤ NUM1)) of the shape-rate Erlang distribution (α = k = NUM2, β = λ = NUM3) | [0.5.1](Khaf)
Math.funcErlang | NUM1 NUM2 NUM3 function | Number | Returns a [PDF](https://en.wikipedia.org/wiki/Probability_density_function) (i.e. f(NUM1)) of the shape-rate Erlang distribution (α = k = NUM2, β = λ = NUM3) | [0.5.1](Khaf)
Math.randomErlang | NUM1 NUM2 function | Number | Generate a random number using the shape-rate Erlang distribution (α = k = NUM1, β = λ = NUM2) | [0.5.1](Khaf)
Math.genErlang | NUM1 NUM2 NUM3 function | set of Number | Generate N1 random numbers using the shape-rate Erlang distribution (α = k = NUM2, β = λ = NUM3) | [0.5.1](Khaf)
Math.distT | NUM1 NUM2 function | Number | Returns a [CDF](https://en.wikipedia.org/wiki/Cumulative_distribution_function) (i.e. P(X ≤ NUM1)) of Student's t-distribution (ν = NUM2) | [0.5.1](Khaf)
Math.funcT | NUM1 NUM2 function | Number | Returns a [PDF](https://en.wikipedia.org/wiki/Probability_density_function) (i.e. f(NUM1)) of Student's t-distribution (ν = NUM2) | [0.5.1](Khaf)
Math.randomT | NUM1 function | Number | Generate a random number using Student's t-distribution (ν = NUM1) | [0.5.1](Khaf)
Math.genT | NUM1 NUM2 function | set of Number | Generate N1 random numbers using Student's t-distribution (ν = NUM2) | [0.5.1](Khaf)
Math.distBeta | NUM1 NUM2 NUM3 function | Number | Returns a [CDF](https://en.wikipedia.org/wiki/Cumulative_distribution_function) (i.e. P(X ≤ NUM1)) of the beta distribution (α = NUM2, β = NUM3) | [0.5.2](Lamed)
Math.funcBeta | NUM1 NUM2 NUM3 function | Number | Returns a [PDF](https://en.wikipedia.org/wiki/Probability_density_function) (i.e. f(NUM1)) of the beta distribution (α = NUM2, β = NUM3) | [0.5.2](Lamed)
Math.randomBeta | NUM1 NUM2 function | Number | Generate a random number using the beta distribution (α = NUM1, β = NUM2) | [0.5.2](Lamed)
Math.genBeta | NUM1 NUM2 NUM3 function | set of Number | Generate N1 random numbers using the beta distribution (α = NUM2, β = NUM3) | [0.5.2](Lamed)
Math.distF | NUM1 NUM2 NUM3 function | Number | Returns a [CDF](https://en.wikipedia.org/wiki/Cumulative_distribution_function) (i.e. P(X ≤ NUM1)) of Fisher-Snedecor (F) distribution (d1 = NUM2, d2 = NUM3) | [0.5.2](Lamed)
Math.funcF | NUM1 NUM2 NUM3 function | Number | Returns a [PDF](https://en.wikipedia.org/wiki/Probability_density_function) (i.e. f(NUM1)) of Fisher-Snedecor (F) distribution (d1 = NUM2, d2 = NUM3) | [0.5.2](Lamed)
Math.randomF | NUM1 NUM2 function | Number | Generate a random number using Fisher-Snedecor (F) distribution (d1 = NUM1, d2 = NUM2) | [0.5.2](Lamed)
Math.genF | NUM1 NUM2 NUM3 function | set of Number | Generate N1 random numbers using Fisher-Snedecor (F) distribution (d1 = NUM2, d2 = NUM3) | [0.5.2](Lamed)
Math.distArcsine | NUM1 function | Number | Returns a [CDF](https://en.wikipedia.org/wiki/Cumulative_distribution_function) (i.e. P(X ≤ NUM1)) of the arcsine distribution | [0.5.3](Mem)
Math.funcArcsine | NUM1 function | Number | Returns a [PDF](https://en.wikipedia.org/wiki/Probability_density_function) (i.e. f(NUM1)) of the arcsine distribution | [0.5.3](Mem)
Math.randomArcsine | (no args) function | Number | Generate a random number using the arcsine distribution | [0.5.3](Mem)
Math.genArcsine | NUM1 function | set of Number | Generate N1 random numbers using the arcsine distribution | [0.5.3](Mem)


### Number theory
Package Function | Syntax | Output type | Purpose | Since
---------------- | ------ | ----------- | ------- | -----
Math.genDivisors | NUM1 function | set of Number | Generate all divisors of NUM1 (including negative ones) | [0.5.1](Khaf).1
Math.genNaturalDivisors | NUM1 function | set of Number | Generate all positive divisors of NUM1 | [0.5.1](Khaf).1
Math.countNaturalDivisors | NUM1 function | Number | Return the count of N1's natural divisors | [0.5.1](Khaf).2
Math.sumNaturalDivisors | NUM1 function | Number | Return the sum of N1's natural divisors | [0.5.1](Khaf).2
Math.factorize | NUM1 function | set(2) of Number | Divides N1 to 2 factors, one of which is prime | [0.5.2](Lamed) 
Math.primeDistribution | NUM1 function | set of Number | Divides N1 to all prime factors | [0.5.2](Lamed) 
Math.leastPrimeDivisor | NUM1 function | Number | Get the least prime divisor of N1 | [0.5.2](Lamed) 
Math.euclidean | NUM1 NUM2 function | Number | Get the [Bezout coefficients](https://en.wikipedia.org/wiki/Bézout's_identity) of N1 and N2 using extended Euclidean algorithm | [0.5.2](Lamed) 
Math.bezoutCoefs | NUM1 NUM2 function | Number | Same as `Math.euclidean` | [0.5.2](Lamed) 
Math.coprimes | NUM1 NUM2 function | Boolean | Checks if N1 and N2 are coprimes | [0.5.2](Lamed).2
Math.countDistinctFactors | NUM1 function | Number | Count all distinct prime factors of N1 | [0.5.2](Lamed) 
Math.countAllFactors | NUM1 function | Number | Count all prime factors of N1 | [0.5.2](Lamed) 
Math.fEuler | NUM1 function | Number |  Return the value of [Euler's totient function](https://en.wikipedia.org/wiki/Euler's_totient_function) for NUM1 number | [0.5.1](Khaf).2
Math.fLiouville | NUM1 function | Number | [Liouville function](https://en.wikipedia.org/wiki/Liouville_function) | [0.5.2](Lamed)
Math.fLambda | NUM1 function | Number | Same as `Math.fLiouville` | [0.5.2](Lamed) 
Math.fMobius | NUM1 function | Number | Return the value of [Möbius function](https://en.wikipedia.org/wiki/Möbius_function) for NUM1 number | [0.5.1](Khaf).2
Math.fMu | NUM1 function | Number | Alias for `Math.fMobius` | [0.5.1](Khaf).2
Math.fomega | NUM1 function | Number | Same as `Math.countDistinctFactors` | [0.5.2](Lamed) 
Math.fOmega | NUM1 function | Number | Same as `Math.countAllFactors` | [0.5.2](Lamed) 
Math.fPhi | NUM1 function | Number | Alias for `Math.fEuler` | [0.5.1](Khaf).2
Math.fPi | NUM1 function | Number | Return the value of [pi function](https://en.wikipedia.org/wiki/Prime-counting_function) for NUM1 number | [0.5.1](Khaf).2
Math.fSigma | NUM1 function | Number | Alias for `Math.sumNaturalDivisors` | [0.5.1](Khaf).2
Math.fTau | NUM1 function | Number | Alias for `Math.countNaturalDivisors` | [0.5.1](Khaf).2
Math.isSquareFree | NUM1 function | Boolean | Determine if a number is square-free | [0.5.2](Lamed)
Math.isCarmichael | NUM1 function | Boolean | Checks if N1 is a Carmichael number | [0.5.2](Lamed).2
Math.modularPower | NUM1 NUM2 NUM3 function | Boolean | Raise N1 to the power of N2 modulo N3 (all numbers are integers) | [0.5.2](Lamed).2
Math.modPower | NUM1 NUM2 NUM3 function | Boolean | Alias for `Math.modularPower` | [0.5.2](Lamed).2
Math.modPow | NUM1 NUM2 NUM3 function | Boolean | Alias for `Math.modularPower` | [0.5.2](Lamed).2
Math.modularInverse | NUM1 NUM2 function | Boolean | Find the smallest multiplicative inverse of N1 modulo N2 | [0.5.2](Lamed).2
Math.modularMulInverse | NUM1 NUM2 function | Boolean | Alias for `Math.modularInverse` | [0.5.2](Lamed).2
Math.modMulInv | NUM1 NUM2 function | Boolean | Alias for `Math.modularInverse` | [0.5.2](Lamed).2


## List of obsolete Math functions

Package Function | Syntax | Output type | Purpose | Since | Latest version
---------------- | ------ | ----------- | ------- | ----- | --------------
Math.Gamma | NUM1 function | Number | Returns a [Gamma function](https://en.wikipedia.org/wiki/Gamma_function) value | [0.4.3](Tet) | [0.5.0](Yod)
Math.arcsinh | NUM1 function | Number | hyperbolic area sine | [0.5.0](Yod) | [0.5.1](Khaf).2
Math.arccosh | NUM1 function | Number | hyperbolic area cosine | [0.5.0](Yod) | [0.5.1](Khaf).2
Math.arctanh | NUM1 function | Number | hyperbolic area tangent | [0.5.0](Yod) | [0.5.1](Khaf).2
Math.arccoth | NUM1 function | Number | hyperbolic area cotangent | [0.5.0](Yod) | [0.5.1](Khaf).2
Math.sqr | NUM1 function | Number | Raise a number to the power of 2 | [0.5.1](Khaf) | [0.5.2](Lamed).2
Math.cub | NUM1 function | Number | Raise a number to the power of 3 | [0.5.1](Khaf).2 | [0.5.2](Lamed).2
Math.inv | NUM1 function | Number | Return 1/x | [0.5.1](Khaf).2 | [0.5.2](Lamed).2
Math.cbrt | NUM1 function | Number | cubic root | [0.5.1](Khaf) | [0.5.2](Lamed).2
Math.log | NUM1 NUM2 function | Number | Logarithm of N1 to base N2 | [0.4.3](Tet) | [0.5.2](Lamed).2
Math.lbin | NUM1 function | Number | Binary logarithm of N1 | [0.4.3](Tet) | [0.5.2](Lamed).2
Math.log2 | NUM1 function | Number | Binary logarithm of N1 | [0.5.1](Khaf) | [0.5.2](Lamed).2
Math.ldec | NUM1 function | Number | Decimal logarithm of N1 (to base 10) | [0.5.1](Khaf) | [0.5.2](Lamed).2
Math.log10 | NUM1 function | Number | Decimal logarithm of N1 (to base 10) | [0.5.1](Khaf) | [0.5.2](Lamed).2
Math.lhex | NUM1 function | Number | Hexadecimal logarithm of N1 (to base 16) | [0.5.1](Khaf) | [0.5.2](Lamed).2
Math.log16 | NUM1 function | Number | Hexadecimal logarithm of N1 (to base 16) | [0.5.1](Khaf) | [0.5.2](Lamed).2
Math.abs | NUM1 function | Number | Absolute value | [0.4.3](Tet) | [0.5.2](Lamed).2
Math.factorial | NUM1 function | Number | Factorial | [0.4.3](Tet) | [0.5.2](Lamed).2
Math.sign | NUM1 function | Number | Sign function (`-1` if N1 is negative, `1` if N is positive, `0` if N1 = 0) | [0.5.2](Lamed) | [0.5.2](Lamed).2
Math.sgn | NUM1 function | Number | Alias for `Math.sign` | [0.5.2](Lamed) | [0.5.2](Lamed).2
Math.round | NUM1 function | Number | round | [0.4.3](Tet) | [0.5.2](Lamed).2
Math.floor | NUM1 function | Number | floor | [0.4.3](Tet) | [0.5.2](Lamed).2
Math.ceiling | NUM1 function | Number | ceiling | [0.4.3](Tet) | [0.5.2](Lamed).2
Math.isPrime | NUM1 function | Boolean | returns `TRUE` if a number is a prime, otherwise it returns `FALSE` | [0.4.3](Tet) | [0.5.2](Lamed).2
Math.isEven | NUM1 function | Boolean | checks if a number is even | [0.4.3](Tet) | [0.5.2](Lamed).2
Math.isOdd | NUM1 function | Boolean | checks if a number is odd | [0.4.3](Tet) | [0.5.2](Lamed).2
Math.isInteger | NUM1 function | Boolean | checks if a number is integer | [0.4.3](Tet) | [0.5.2](Lamed).2
Math.isNatural | NUM1 function | Boolean | checks if a number is natural (non-negative integer) | [0.5.1](Khaf) | [0.5.2](Lamed).2
Math.! | NUM1 function | Number | Factorial | [0.4.3](Tet) | [0.5.2](Lamed).2
Math.ln | NUM1 function | Number | natural logarithm | [0.4.3](Tet) | [0.5.2](Lamed).2
Math.exp | NUM1 function | Number | Euler's number raised to the power of N1 | [0.4.3](Tet) | [0.5.2](Lamed).2
