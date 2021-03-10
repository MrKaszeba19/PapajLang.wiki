**DateTime** is an [entity](entity) type used in [PapajScript](PapajScript). It is an entity type dedicated for storing datetime values.

## History
Its debut was on November 15, 2020.

## Features
- DateTime requires [Date](Date) package to work with it.
- In order to obtain DateTime entity, you can use the `Date.toDateTime` function to either convert a string containing encoded date or convert a real number containing Unix timestamp 
- DateTime is stored as a [Unix timestamp](https://en.wikipedia.org/wiki/Unix_time). However, it stores milliseconds too.

## Examples
- `"2005-04-02 21:37:00" Date.toDateTime`
- `2147483647 Date.toDateTime`
- `Date.now`, `Date.tomorrow`, `Date.today`, `Date.yesterday`