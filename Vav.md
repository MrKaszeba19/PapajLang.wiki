**Vav** (v.0.4.0) is a version of [RPN Calculator](RPN-Calculator). It was released on April 26, 2018. The changes included core improvements for console app, blocks of instructions, parsing script files, string and numbers management, more stack commands and other various abilities. It is named after the sixth letter of Hebrew alphabet – vav (ו).

## Details and features
- Name: **Vav**
- Version Code: 0.4.0
- Version Type: [Generation 2 build](RPN-Calculator#gen2)
- Release Date: April 26, 2018
- Stable precedessor: [Hey](Hey) (v.0.3.1)
- Stable successor: [Zain](Zain) (v.0.4.1)
- Language: FreePascal
- Lines of code: 2,526
- Number of functions: 118
- Maximum number of instructions: *de facto* no limit (depends how many you can put in AnsiString, which has limit of either 2,147,483,647 (32 bit) or 9,223,372,036,854,775,807 chars (64 bit))
- Number of entity types: 2
- Number of packages: *de facto* 1 ([Vanilla](Vanilla), but there was no Packages prior to [v0.4.3](Tet))
- Works on: Windows, Linux

## Changes
- core improvements for console app, e.g. parsing script files
- introduction of [entities](Entity) and their first types – [Number](Number) and [String](String-(type))
- string and numbers management
- blocks of instructions
- more stack commands
- floor N1
- ceiling N1
- strbetween S1 N1 N2
- strremove S1 S2
- dechar S1 S2
- strremove S1 N1
- strinsert S1 S2 N1
- strparse S1
- bind S1 S2
- bindby S1 S2 S3
- crushby S1 N1
- @casesensitive

## Code

You can check the Vav's code [here](https://github.com/RooiGevaar19/RPNCalculator/tree/v040). 