**Console** is a package of functions for [PapajScript](PapajScript). This package contains functions that manipulate the console output and use the system features. It was released on May 31, 2020. 

## List of Console functions for all systems

**Note**: If you do not want to type `Console.` every time, just type `@use(Console)` before. However, if you want to stop using the package, type `@unuse(Console)`.

Package Function | Syntax | Output type | Purpose
---------------- | ------ | ----------- | -------
Console.clrscr | (*no args*) function | none | Clear the console screen
Console.clearScreen | (*no args*) function | none | Clear the console screen
Console.gotoXY | NUM1 NUM2 function | none | Move the cursor to the coords of NUM1,NUM2
Console.textBackground | NUM1 function | none | Set the background color (using Pascal Crt color order)
Console.textColor | NUM1 function | none | Set the foreground color (using Pascal Crt color order)
Console.runCommand | STR1 function | String | Run a console command provided in STR1

## List of Console functions for Windows users

Package Function | Syntax | Output type | Purpose
---------------- | ------ | ----------- | -------
Console.whereX | (*no args*) function | Number | Get the X coords of the console cursor
Console.whereY | (*no args*) function | Number | Get the Y coords of the console cursor
Console.delay | NUM1 function | none | Delay the program for NUM1 milliseconds
Console.startSound | NUM1 function | none | Start playing a sound at the frequency of NUM1 Hz
Console.stopSound | (*no args*) function | none | Stop playing a sound

## List of Console functions for non-Windows users

Package Function | Syntax | Output type | Purpose
---------------- | ------ | ----------- | -------
Console.textBackgroundANSI | NUM1 function | none | Set the background color (using ANSI color order)
Console.textColorANSI | NUM1 function | none | Set the foreground color (using ANSI color order)
Console.textBackgroundRGB | NUM1 NUM2 NUM3 function | none | Set the background color (using RGB palette)
Console.textColorRGB | NUM1 NUM2 NUM3 function | none | Set the foreground color (using RGB palette)
Console.textReset | (*no args*) function | none | Reset all parameters of the text
Console.textBold | (*no args*) function | none | Turn text bold mode on
Console.textItalic | (*no args*) function | none | Turn text italic mode on
Console.textUnderline | (*no args*) function | none | Turn text underline mode on
Console.textBlink | (*no args*) function | none | Turn blinking text mode on
Console.textFastBlink | (*no args*) function | none | Turn quick blinking text mode on
Console.textInverse | (*no args*) function | none | Inverse colors foreground-background
Console.textBoldOff | (*no args*) function | none | Turn bold text mode off
Console.textItalicOff | (*no args*) function | none | Turn italic text mode off 
Console.textUnderlineOff | (*no args*) function | none | Turn underline text mode off
Console.textBlinkOff | (*no args*) function | none | Turn blinking text mode off
Console.textFastBlinkOff | (*no args*) function | none | Turn fast blinking text mode off
Console.textInverseOff | (*no args*) function | none | Turn inverse text mode off
