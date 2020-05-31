**PapajScript** (PS) is an interpreted language being used in [RPN Calculator](RPN-Calculator). It has been developed while working on RPN Calculator by [Paul Lipkowski](https://github.com/RooiGevaar19). That RPN Calculator became later a interpreter of PS. The PS's code aims to be compact and easily appendable.  

## History
PapajScript got its name on September 3, 2018. Prior to that day, this language had no name. Overall this language was firstly introduced in  The name change was made after claryfing the main look of the language. The version [0.4.1](Zain) (Zain) is the first release of RPN Calculator that uses the name of PapajScript as the name of the language it interpretes. 2 people gave an inspiration to name this language that way – [Popeye the Sailor](https://en.wikipedia.org/wiki/Popeye) (*Papaj* in Polish) and [John Paul II](https://en.wikipedia.org/wiki/Pope_John_Paul_II) (*Papaj* is a kind of Polish internet slang about particularly that Pope).



## Structure
Its structure is based mostly on [Reverse Polish Notation](https://en.wikipedia.org/wiki/Reverse_Polish_notation) (with a handful of exceptions), which uses a stack of [entities](Entity) when computing values. Therefore all the operations are being done on the stack. The PS's semi-stack, which is a part of PapajScript Environment, is an extended version of a classic stack, as we can get an indirect access to the entities not being on the top of the semi-stack and we can programme it like this semi-stack can simulate the behavior of a queue. The entities are put on the stack and may be used from the semi-stack, however we can also store them in the named variables.  
Everything comes around the semi-stack and the entities. The entities may be numbers, text strings, logical expressions, functions or exceptions.  

<img src="http://www.swjakub.pl/images/stories/jargrafika/inne/JPII.jpg" alt="drawing" height="128"/> 
<img src="https://i.ytimg.com/vi/mlg2VJj837U/maxresdefault.jpg" alt="drawing" height="128"/> 

## Packages of functions
- [Vanilla](Vanilla) – **the main PS package**
- [Array](Array-(package))
- [Math](Math)
- [String](String-(package))
- [Console](Console)

## Future
The future enhancements of the language include an introduction of objects and better file management. The even further perspective would be a slight improvement of syntax, creation of a IDE and also an interpreter for different environments (e.g. JVM). The PapajStudio, i.e. IDE for PapajScript, is planned to be released alongside the version [0.5.0](Yod) of RPN Calculator.

## Links
- [Entities](Entity)
- [Basic functions](Vanilla)
- [Examples of PS code](https://github.com/RooiGevaar19/RPNCalculator/tree/leviathan/rpn_console/scripts)


