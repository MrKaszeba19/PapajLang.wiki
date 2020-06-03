**Array** is a package of functions for [PapajScript](PapajScript). This package contains functions that manipulate [arrays](Array-(type)). It was released on May 15, 2020 along with the version [0.4.3](Tet).

The earliest known stable [RPN Calculator](RPN-Calculator) version to work with String – [0.4.3](Tet). 

## List of Array functions

**Note**: 
- If you do not want to type `Array.` every time, just type `@use(Array)` before. However, if you want to stop using the package, type `@unuse(Array)`.
- The arrays are indexed starting from 0, i.e. 0th element of Array means the "real-life" first one.

Package Function | Syntax | Output type | Purpose
---------------- | ------ | ----------- | -------
Array.crush | ARR1 function | set of Entity | split an array to entities
Array.getAt | ARR1 NUM1 function | Entity | get N1-th element from A1 array
Array.setAt | ARR1 NUM1 ENT1 function | Array | set E1 as N1-th element of A1 array 
Array.push | ARR1 ENT1 function | Array | add E1 to A1 array as the last element
Array.pop | ARR1 function | Entity | remove and return the last element of A1 array
Array.pushAt | ARR1 NUM1 ENT1 function | Array | add E1 to A1 array as the N1-th element
Array.popAt | ARR1 NUM1 function | Entity | remove and return the N1-th element of A1 array 
Array.shift | ARR1 function | Entity | remove and return the first element of A1 array
Array.length | ARR1 function | Number | Returns a length of A1 array
Array.toJSString | ARR1 function | String | Returns an array string in a JS style (note: it works for other types too)
Array.reduceSum | ARR1 function | Number | sum of the elements of A1
Array.reduceProduct | ARR1 function | Number | product of the elements of A1
Array.reduceAvg | ARR1 function | Number | arithmetic mean of the elements of A1
Array.reduceMean | ARR1 function | Number | arithmetic mean of the elements of A1
Array.reduceMeanGeom | ARR1 function | Number | geometric mean of the elements of A1
Array.reduceMeanHarmonic | ARR1 function | Number | harmonic mean of the elements of A1
Array.reduceMeanSq | ARR1 function | Number | square mean of the elements of A1
Array.reducePowerMean | ARR1 NUM1 function | Number | N1-th power mean of the elements of A1
Array.reduceMedian | ARR1 function | Number | median of the elements of A1
Array.reduceVariance | ARR1 function | Number | variance of the elements of A1
Array.reduceStddev | ARR1 function | Number | standard deviation of the elements of A1
Array.reduceMin | ARR1 function | Number | minimal value of the elements of A1
Array.reduceMax | ARR1 function | Number | maximal value of the elements of A1
Array.sortNumbers | ARR1 function | Array | sort array by the numerical values
Array.sortStrings | ARR1 function | Array | sort array by the string values alphabetically