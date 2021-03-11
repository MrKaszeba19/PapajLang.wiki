**Date** is a package of functions for [PapajScript](PapajScript). This package contains functions that manipulate entities of [DateTime](DateTime) type. It was released on March 9, 2021.

The earliest known stable [RPN Calculator](RPN-Calculator) version to work with String – [0.5.1](Khaf). 

## List of Array functions

**Note**: 
- If you do not want to type `Date.` every time, just type `@use(Date)` before. However, if you want to stop using the package, type `@unuse(Date)`.

### Currently supported functions

Package Function | Syntax | Output type | Purpose | Since
---------------- | ------ | ----------- | ------- | -----
Date.toDateTime | ENT1 function | DateTime | convert a string or number to DateTime | [0.5.1](Khaf)
Date.toTimestamp | DAT1 function | Number | convert a DateTime to [Unix epoch time](https://en.wikipedia.org/wiki/Unix_time) | [0.5.1](Khaf)
Date.now | (*no args*) function | DateTime | get a datetime of current moment | [0.5.1](Khaf)
Date.today | (*no args*) function | DateTime | get a date of current day | [0.5.1](Khaf)
Date.yesterday | (*no args*) function | DateTime | get a date of yesterday | [0.5.1](Khaf)
Date.tomorrow | (*no args*) function | DateTime | get a date of tomorrow | [0.5.1](Khaf)
Date.truncDate | DAT1 function | DateTime | Cut a datetime to day part | [0.5.1](Khaf)
Date.truncTime | DAT1 function | DateTime | Cut a datetime to time part | [0.5.1](Khaf)
Date.getYear | DAT1 function | Number | Get a year part of datetime as a number | [0.5.1](Khaf)
Date.getMonth | DAT1 function | Number | Get a month part of datetime as a number | [0.5.1](Khaf)
Date.getDay | DAT1 function | Number | Get a day part of datetime as a number | [0.5.1](Khaf)
Date.getHour | DAT1 function | Number | Get a hour part of datetime as a number (24-hour clock) | [0.5.1](Khaf)
Date.getHour24 | DAT1 function | Number | Get a hour part of datetime as a number (24-hour clock) | [0.5.1](Khaf)
Date.getHour12 | DAT1 function | Number | Get a hour part of datetime as a number (12-hour clock) | [0.5.1](Khaf)
Date.getMinute | DAT1 function | Number | Get a minute part of datetime as a number | [0.5.1](Khaf)
Date.getSecond | DAT1 function | Number | Get a second part of datetime as a number | [0.5.1](Khaf)
Date.getMillisecond | DAT1 function | Number | Get a millisecond part of datetime as a number | [0.5.1](Khaf)
Date.getWeekDay | DAT1 function | Number | Get a day of the week part of datetime as a number | [0.5.1](Khaf)
Date.getYearDay | DAT1 function | Number | Get a day of the year part of datetime as a number | [0.5.1](Khaf)
Date.setYear | DAT1 NUM1 function | DateTime | Set a year part of a datetime D1 using number N1 | [0.5.1](Khaf)
Date.setMonth | DAT1 NUM1 function | DateTime | Set a month part of a datetime D1 using number N1 | [0.5.1](Khaf)
Date.setDay | DAT1 NUM1 function | DateTime | Set a day part of a datetime D1 using number N1 | [0.5.1](Khaf)
Date.setHour | DAT1 NUM1 function | DateTime | Set a hour part of a datetime D1 using number N1 | [0.5.1](Khaf)
Date.setMinute | DAT1 NUM1 function | DateTime | Set a minute part of a datetime D1 using number N1 | [0.5.1](Khaf)
Date.setSecond | DAT1 NUM1 function | DateTime | Set a second part of a datetime D1 using number N1 | [0.5.1](Khaf)
Date.setMillisecond | DAT1 NUM1 function | DateTime | Set a millisecond part of a datetime D1 using number N1 | [0.5.1](Khaf)
Date.addYear | DAT1 NUM1 function | DateTime | Add N1 to the year part of datetime D1 (N1 may be negative) | [0.5.1](Khaf)
Date.addMonth | DAT1 NUM1 function | DateTime | Add N1 to the year part of datetime D1 (N1 may be negative) | [0.5.1](Khaf)
Date.addDay | DAT1 NUM1 function | DateTime | Add N1 to the year part of datetime D1 (N1 may be negative) | [0.5.1](Khaf)
Date.addHour | DAT1 NUM1 function | DateTime | Add N1 to the year part of datetime D1 (N1 may be negative) | [0.5.1](Khaf)
Date.addMinute | DAT1 NUM1 function | DateTime | Add N1 to the year part of datetime D1 (N1 may be negative) | [0.5.1](Khaf)
Date.addSecond | DAT1 NUM1 function | DateTime | Add N1 to the second part of datetime D1 (N1 may be negative) | [0.5.1](Khaf)
Date.addMillisecond | DAT1 NUM1 function | DateTime | Add N1 to the millisecond part of datetime D1 (N1 may be negative) | [0.5.1](Khaf)
Date.isPM | DAT1 function | Boolean | Determine whether time part of D1 is PM (`true`) or AM (`false`) | [0.5.1](Khaf)
Date.isLeapYear | NUM1 function | Boolean | Determine whether N1 value is a leap year value | [0.5.1](Khaf)
Date.isInLeapYear | DAT1 function | Boolean | Determine if D1 is in a leap year | [0.5.1](Khaf)

## Examples
- `"2005-04-02 21:37:00" Date.toDateTime -> example`
- `2147483647 Date.toDateTime`
- `Date.now`, `Date.tomorrow`, `Date.today`, `Date.yesterday`
- `2003 Date.isLeapYear` (returns `false`)
- `$example Date.isInLeapYear` (returns `false`)
- `Date.today -7 Date.addDay` returns a day week ago