**Loop** is a syntax structure of [PapajScript](PapajScript), that allows executing an instruction (or a set of them) multiple times. The first loops were introduced on January 12, 2018, along with the update for [RPN Calculator](RPN-Calculator) [0.3.0](Dalet).

## First loops

The first ever introduced loop is *times-loop*, which has 2 syntaxes
Name | Syntax | Purpose | Since | Last supported version
---- | ------ | ------- | ----- | ----------------------
times-loop | `Xn I1` | Do I1 n times (n >= 1) | [0.3.0](Dalet) | [0.4.1](Zain)
times-loop | `N1 times I1` | Do I1 N1 times | [0.3.1](Hey) | *supported today* 

## Currently supported loops

### Syntaxes

Name | Syntax | Purpose | Since
---- | ------ | ------- | -----
times-loop | `N1 times I1` | Do I1 N1 times | [0.3.1](Hey)
while-loop | `while ( B1 ) I1` | While B1 is true, do I1 | [0.5.0](Yod)
do-while-loop | `do <instruction> while ( <condition> ) ` | Repeat doing I1 while B1 is true | [0.5.0](Yod)
do-until-loop | `do <instruction> until ( <condition> ) ` | Repeat doing I1 until B1 is true | [0.5.0](Yod)
for-loop | `for ( I1 ; B1 ; I2 ) I3` | Start a loop with I1 and while B1 is true, do I3 and then I2 | [0.5.0](Yod)
for-each-loop | `for ( E1 : A1 ) I1` | For each element E1 from array A1 do I1 | [0.5.1](Khaf)

### Examples

