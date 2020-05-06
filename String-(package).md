**String** is a package of functions for [PapajScript](PapajScript). This package contains functions that work with text strings. It was released on May 5, 2020. 

## List of String functions

**Note**: If you do not want to type `String.` every time, just type `@use(String)` before.

Programme Operand | Syntax | Purpose
----------------- | ------ | -------
String.bind | string1 string2 operand | Concatenates two strings with a delimiter of a space char
String.bindBy | string1 string2 string3 operand | Concatenates two strings S1 S2 with a delimiter of a S3 delimiter
String.crush | string1 string2 operand | Splits a string S1 to single chars
String.concat | string1 string2 operand | Concatenates two strings
String.dechar | string1 string2 operand | Removes all chars of S2 from a string S1
String.occurs | string1 string2 operand | Returns a count of occurences of a substring S2 in a string S1
String.position | string1 string2 operand | Returns the position of the first occurence of a substring S2 in a string S1
String.strPos | string1 string2 operand | Returns an index of the first occurence of a substring S2 in a string S1
String.splitBy | string1 string2 operand | Splits a string S1 according to a char of S2 (and a space char too, S2 must be a single char)
String.remove | string1 string2 operand | Removes the first occurence a substring S2 from a string S1


- string1 number1 operand

Programme Operand | Purpose
----------------- | -------
String.crushBy | Splits a string S1 to the parts of the same length of N1 (except for the last part, if len(S1) is not divisible by N1)
String.left | Extracts a substring from a string S1 of the first N1 letters
String.right | Extracts a substring from a string S1 of the last N1 letters
String.pad | Fills a S1 string with spaces to reach the length of N1, and the string is centered
String.padLeft | Fills a S1 string with spaces to reach the length of N1, and the string is right-justified
String.padRight | Fills a S1 string with spaces to reach the length of N1, and the string is left-justified

- string1 number1 number2 operand

Programme Operand | Purpose
----------------- | -------
String.between | Extracts a substring from a string S1 positioned between N1 and N2
String.remove | Removes a substring from a string S1, starting in N1 and being N2 chars long
String.substring | Extracts a substring from a string S1, starting in N1 and being N2 chars long

- string1 string2 number1 operand

Programme Operand | Purpose
----------------- | -------
String.nthOccur | Returns an index of the N1-th occurence of a substring S2 in a string S1
String.positionFrom | Returns the position of the next occurence of a substring S2 in a string S1, starting from N1 position
String.insert | Inserts a string S2 into the string S1 in the position N1, making the following chars shift right
String.replace | Inserts a string S2 into the string S1 in the position N1, making the following chars be replaced

- string1 operand

Programme Operand | Purpose
----------------- | -------
String.value | Converts to a number (if possible)
String.length | Gets string length
String.trimLeft | Eliminates whitespace on the left side
String.trimRight | Eliminates whitespace on the right side
String.trim | Eliminates whitespace on the both left and right sides
String.despace | Eliminates space chars
String.onespace | Eliminates combo space chars (e.g. "2   3" -> "2 3")
String.split | Splits a string according to space chars
String.run | Runs a string like it was a PS script
String.system | Execute a command being included in S1