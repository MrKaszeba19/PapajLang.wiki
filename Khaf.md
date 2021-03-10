**Khaf** (v.0.5.1) is an upcoming version of [RPN Calculator](RPN-Calculator). Its release date is yet to be announced (probably in March 2021). It is named after the eleventh letter of Hebrew alphabet – khaf (כ). 

## Details and features
- Name: **Khaf**
- Version Code: 0.5.1
- Version Type: [Generation 3](RPN-Calculator#gen3) build
- Release Date: *soon* (probably March 2021)
- Stable precedessor: [Yod](Yod) (v.0.5.0)
- Stable successor: [Lamed](Lamed) (v.0.5.2)
- Language: FreePascal
- Lines of code: probably more than 7,000
- Number of functions: probably more than 350 + user-defined ones
- Maximum number of instructions: *de facto* no limit (depends how many you can put in AnsiString, which has limit of either 2,147,483,647 (32 bit) or 9,223,372,036,854,775,807 chars (64 bit))
- Number of entity types: probably 13
- Number of packages: probably more than 6
- About to be tested on: 
    * systems: Windows (Win2000, Win7, Win8.1, Win10), Linux (Ubuntu 18-20, Debian 8-9)
    * architectures: i386/x86 (32 bit), amd64/x64 (64 bit)

## List of changes
- [Array](Array-(package)) functions: 
    * `crush`
    * `destroy`
    * `filter`
    * `left`, `right`, `cutLeft`, `cutRight`, `cutBothSides`, `between`, `subarray`
    * `map`
    * `reduce`, `reduceFromFirst`
    * `reduceRight`, `reduceRightFromLast`
    * `reduceMode`
    * `join`
    * `split`, `splitByExpression`
    * `weave`, `unweave`
    * `crushBy`
    * `getTail`, `getHead`
- [String](String-(package)) functions: 
    * `cutLeft`, `cutRight`, `cutBothSides`
    * `upper`, `lower`, `uplower`
    * `getAt`, `setAt`, `compare`
    * `join` (alias for `concat`)
- [Vanilla](Vanilla) functions:
    * `frontrem`
- [Math](Math) functions:
    * `isNatural`
    * `cbrt`
    * `log2` / `lbin`
    * `log10` / `ldec`
    * `log16` / `lhex`
    * `gamma`, `gammaln`
    * Gamma distribution functions – `funcGamma`, `distGamma`, `randomGamma`, `genGamma`
    * Chi-squared distribution functions – `funcChiSq`, `distChiSq`, `randomChiSq`, `genChiSq`
    * Erlang distribution functions – `funcErlang`, `distErlang`, `randomErlang`, `genErlang`
    * Student's T distribution functions – `funcT`, `distT`, `randomT`, `genT`
- for-loops
    * `for ( item : Array ) { }`
- Syntax changes
    * `String.run` -> `String.eval`
- New variable engine with scopes
- Global variables
- Fix the bugs and faults
- Fix `elif` bug
- Directive `@stringmode` and `@stringstart`
- Strings are zero-based default (i.e. the first char has index of 0)
- Strings are C-like evaluated with `\` ASCII escape codes by default
- `mod` and `div` for larger and real numbers
- fix `trunc` and `round` problems
- fix `Math.isInteger`
- fix conflicts between Array and String functions with common names (e.g. `Array.split` vs `String.split`)
- fix ftrunc for small integers
- fix rounding numbers (to make it mathematically correct)
- fix `cmod` and `cdiv`
- optimize `Math.isPrime`
- fix `Console.textColor` for Unix systems
- Unify behavior of `Array.setAt` and `String.setAt`
- Introduction of exclamations at Array functions of `setAt`, `getAt`, `push`, `pop`, `shift`, `getTail`, `getHead`, `pushAt`, `popAt` 
- New [DateTime](DateTime) entity type
- Date/Time management – [Date](Date) package
- More functions for [Math](Math) package

## The features moved to the next stable version
**Note**: The list is unofficial and may change over time
- `callWhile`, `callFor`, `callUntil`
- Negative index of a table/string as its tail
- Student's T test (maybe)

