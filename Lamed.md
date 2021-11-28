**Lamed** (v.0.5.2) is an upcoming version of [RPN Calculator](RPN-Calculator). Its release date is yet to be announced. It is named after the twelfth letter of Hebrew alphabet – lamed (ל). 

## Details and features
- Name: **Lamed**
- Version Code: 0.5.2
- Version Type: [Generation 3](RPN-Calculator#gen3) build
- Release Date: *soon*
- Stable precedessor: [Khaf](Khaf) (v.0.5.1)
- Stable successor: soon
- Language: FreePascal
- Lines of code: probably more than 12,000
- Number of functions: probably more than 350 + user-defined ones
- Maximum number of instructions: *de facto* no limit (depends how many you can put in AnsiString, which has limit of either 2,147,483,647 (32 bit) or 9,223,372,036,854,775,807 chars (64 bit))
- Number of entity types: probably 13
- Number of packages: probably more than 6
- About to be tested on: 
    * systems: Windows (Win2000, Win7, Win8.1, Win10), Linux (Ubuntu 18-20, Debian 8-9)
    * architectures: i386/x86 (32 bit), amd64/x64 (64 bit)

## List of confirmed changes

- **all changes included in the updates of [0.5.1](Khaf)**
- Packages now require `@use()` to be used.
- Rebuild of console app core
- Reintroduction of flags
- for-each const loop
- [Vanilla](Vanilla) functions: `shl`, `shr`, `numsort`
- GUI Application:
    * Extended language support: Afrikaans, French, Dutch, German, Macedonian, Norwegian, Russian, Swedish
    * More advanced file management
    * Source code window and output window are resizable
- [Array](Array-(package)) package functions:
    * `cut`
    * `cutZeros`, `cutEmptyStrings`, `cutNulls`
    * `distinctNumbers`, `distinctStrings`, `distinct`
    * `reduceStdDev`
    * `first`, `last`
    * `crushBy`
    * `pad`, `padRight`, `padLeft`, `padEntities`, `padEntitiesRight`, `padEntitiesLeft`, `padSpaces`, `padSpacesRight`, `padSpacesLeft`, `padNulls`, `padNullsRight`, `padNullsLeft`, `padZeros`, `padZerosRight`, `padZerosLeft`, `padEmptyStrings`, `padEmptyStringsRight`, `padEmptyStringsLeft`
    * `randomFrom`
    * `reduceGCD`, `reduceLCM`
    * `sort`
    * `trim`, `trimLeft`, `trimRight`, `trimNulls`, `trimNullsRight`, `trimNullsLeft`, `trimEntities`, `trimEntitiesRight`, `trimEntitiesLeft`
- [Math](Math) package functions:
    * `arcsec`, `arccsc`
    * `sgn`/`sign` – sign function
    * inverse hyperbolic functions – `arsinh`, `arcosh`, `artanh`, `arcoth`, `arsech`, `arcsch`
    * `moment`, `quantile`
    * Beta distribution functions: `distBeta`, `funcBeta`, `randomBeta`, `genBeta`
    * Fisher-Snedecor (F) distribution functions: `distF`, `funcF`, `randomF`, `genF`
    * `factorize`, `primeDistribution`, `leastPrimeDivisor`
    * `randomIntRange`, `randomRealRange`
    * `euclidean` and its alias `bezoutCoefs`
    * `erf`, `erfc`
    * `fomega`, `fOmega` (and `countDistinctFactors`, `countAllFactors` as aliases)
    * `fLiouville` and `fLambda` as alias
    * `isSquareFree`
- [String](String-(package)) package functions:
    * `padChars`, `padCharsRight`, `padCharsLeft`
    * `trimChars`, `trimCharsRight`, `trimCharsLeft`
    * `quoted`, `apostrophed`, `enclosed`
    * `map`
    * `reduce`, `reduceLeft`, `reduceLeftFromFirst`, `reduceRight`, `reduceRightFromLast`
    * `filter`, `cut`
    * `first`, `last`
    * `delete`, `copies`, `divide`, `removeMatching`, `translate`
    * `compare`, `isEmpty`
- [Console](Console) package functions:
    * `delay` (for Unix)
- Directives of `@fixprecision(X)`, `@maxprecision(X)`
- Arithmetics on strings
- fix bugs and errors
    * "." bug
    * multidimensional arrays issue
    * arrays in arrays issue
    * T distribution bug

## List of planned changes
- Runtime params rebuild

soon