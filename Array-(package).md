**Array** is a package of functions for [PapajScript](PapajScript). This package contains functions that manipulate [arrays](Array-(type)). It was released on May 15, 2020 along with the version [0.4.3](Tet).

The earliest known stable [RPN Calculator](RPN-Calculator) version to work with String – [0.4.3](Tet). 

## List of Array functions

**Note**: 
- If you do not want to type `Array.` every time, just type `@use(Array)` before. However, if you want to stop using the package, type `@unuse(Array)`.
- The arrays are indexed starting from 0, i.e. 0th element of Array means the "real-life" first one.

Package Function | Syntax | Output type | Purpose | Since
---------------- | ------ | ----------- | ------- | -----
Array.crush | ARR1 function | set of Entity | split an array to entities (with preserving the array) | [0.5.1](Khaf)
Array.destroy | ARR1 function | set of Entity | remove the array and return its entities | [0.5.1](Khaf)
Array.getAt | ARR1 NUM1 function | Entity | get N1-th element from A1 array | [0.4.3](Tet)
Array.setAt | ARR1 NUM1 ENT1 function | Array | set E1 as N1-th element of A1 array | [0.4.3](Tet)
Array.push | ARR1 ENT1 function | Array | add E1 to A1 array as the last element | [0.4.3](Tet)
Array.pop | ARR1 function | Entity | remove and return the last element of A1 array | [0.4.3](Tet)
Array.pushAt | ARR1 NUM1 ENT1 function | Array | add E1 to A1 array as the N1-th element | [0.4.3](Tet)
Array.popAt | ARR1 NUM1 function | Entity | remove and return the N1-th element of A1 array | [0.4.3](Tet)
Array.shift | ARR1 function | Entity | remove and return the first element of A1 array | [0.4.3](Tet)
Array.length | ARR1 function | Number | Returns a length of A1 array | [0.4.3](Tet)
Array.toJSString | ARR1 function | String | Returns an array string in a JS style (note: it works for other types too) | [0.5.0](Yod)
Array.reduceSum | ARR1 function | Number | sum of the elements of A1 | [0.5.0](Yod)
Array.reduceProduct | ARR1 function | Number | product of the elements of A1 | [0.5.0](Yod)
Array.reduceAvg | ARR1 function | Number | arithmetic mean of the elements of A1 | [0.5.0](Yod)
Array.reduceMean | ARR1 function | Number | arithmetic mean of the elements of A1 | [0.5.0](Yod)
Array.reduceMeanGeom | ARR1 function | Number | geometric mean of the elements of A1 | [0.5.0](Yod)
Array.reduceMeanHarmonic | ARR1 function | Number | harmonic mean of the elements of A1 | [0.5.0](Yod)
Array.reduceMeanSq | ARR1 function | Number | square mean of the elements of A1 | [0.5.0](Yod)
Array.reducePowerMean | ARR1 NUM1 function | Number | N1-th power mean of the elements of A1 | [0.5.0](Yod)
Array.reduceMedian | ARR1 function | Number | median of the elements of A1 | [0.5.0](Yod)
Array.reduceVariance | ARR1 function | Number | variance of the elements of A1 | [0.5.0](Yod)
Array.reduceStddev | ARR1 function | Number | standard deviation of the elements of A1 | [0.5.0](Yod)
Array.reduceMin | ARR1 function | Number | minimal value of the elements of A1 | [0.5.0](Yod)
Array.reduceMax | ARR1 function | Number | maximal value of the elements of A1 | [0.5.0](Yod)
Array.findMin | ARR1 function | Number | array index of A1's minimal element | [0.5.0](Yod)
Array.findMax | ARR1 function | Number | array index of A1's maximal element | [0.5.0](Yod)
Array.sortNumbers | ARR1 function | Array | sort array by the numerical values | [0.5.0](Yod)
Array.sortStrings | ARR1 function | Array | sort array by the string values alphabetically | [0.5.0](Yod)
Array.map | ARR1 FUN1 function | Array | Map A1 by applying an unary function F1 on each array's element | [0.5.1](Khaf)
Array.reduce | ARR1 FUN1 ENT1 function | Entity | Reduce A1 left-to-right to single value using a binary function F1, starting with an entity E1 as initial value of an accumulator | [0.5.1](Khaf)
Array.reduceFromFirst | ARR1 FUN1 function | Entity | Reduce A1 left-to-right to single value using a binary function F1, starting with A1's first element as an initial value of an accumulator | [0.5.1](Khaf)
Array.reduceRight | ARR1 FUN1 ENT1 function | Entity | Reduce A1 right-to-left to a single value using a binary function F1, starting with an entity E1 as initial value of an accumulator | [0.5.1](Khaf)
Array.reduceRightFromLast | ARR1 FUN1 function | Entity | Reduce A1 right-to-left to a single value using a binary function F1, starting with A1's last element as an initial value of an accumulator | [0.5.1](Khaf)
Array.join | ARR1 ARR2 function | Array | Join two arrays | [0.5.1](Khaf)
Array.split | ARR1 NUM1 function | set(2) of Array |  Split an array to two separate arrays, where N1-th element becomes the first element of the latter array | [0.5.1](Khaf)