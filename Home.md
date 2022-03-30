# Welcome to the friendlyConsole Wiki!

## Content
1. [General](#general)
2. [How to install](#how-to-install)
3. [How to use friendlyConsole functions](#how-to-use-friendlyconsole-functions)

## General
This C++ Windows library for VisualStudio allows you to use lots of (non-)console features more easily, including:
* Change console text & background color
* Set the console font and font size
* Change console title, size and position
* Get random numbers and wait for specified amount of time
* Change console cursor position and disable it (make it invisible)
* Create BEEP sounds or play WAV-files
* Open file explorer or internet browser
* Check passively for keypress

## How to install
Just copy the folder named `friedlyConsole` containing the `friendlyConsole.cpp` and `friendlyConsole.hpp` into your project folder (where your other _.cpp_ files go). Then add the two files to yout VisualStudio (VS) project by simply dragging them onto your project explorer in VS.
Include the following into the file in which you want to use the library:

`#include "friendlyConsole/friendlyConsole.hpp"`

You should make sure that precompiled headers are disabled for the `friendlyConsole.cpp` as they are not implemented in the library. To do that select the `friendlyConsole.cpp` int the project explorer window, rightclick it and select _propertys_. Then go to _C/C++_ and then to _Precompiled Headers_. There you should find the option to set _Precompiled Headers_ to _Not Use_.

## How to use friendlyConsole functions
### Change Colors
With friendlyConsole you can change the text color aud the background color and that for every character individuately.
Changeing the color is like working with a brush: First you have to choose the color and then you have to draw.
There are two ways to change color:
1. if you use `iostream` you can just "stream" out the color:<br>
`std::cout << fc::color(RED) << fc::backColor(BULE_LIGHT) << "Hello World!" << std::endl;`
2. if you don't you can just change color before printing: <br>
`fc::setColor(RED);`<br>
`fc::setBackgroundColor(BLUE);`<br>
`printf("Hello World!");`<br>
### Color variable and different colors
To store a color just use the color datatype `fc::Color`.
There are the following colors available:<br>
`BLACK`
`BLUE_DARK`
`GREEN_DARK`
`CYAN_DARK`
`RED_DARK`
`MAGENTA_DARK`
`YELLOW_DARK`
`LIGHT_GRAY`
`DARK_GRAY`
`BLUE`
`GREEN`
`CYAN`
`RED`
`MAGENTA`
`YELLOW`
`WHITE`
### Clear screen with color
You can also clear the screen with friendlyConsole:<br>
`fc::clearScreen(); // just clears the screen (Sets all to ' ')`<br>
`fc::clearScreen(BLUE); // clears the screen and sets the background everywhere to BLUE`<br>
### Set Font and Font Size
To set the console's font and font size: <br>
`fc::setFont(F_RASTERFONT);`<br>
`fc::serFontSize(8, 8);`<br>
Or for other fonts than rasterfont:<br>
`fc::setFontSize(12);`<br>
The following fonts are available: <br>
`F_RASTERFONT`
`F_CONSOLAS`
`F_COURIER_NEW`
`F_LUCIDA_CONSOLE`
`F_MS_GOTHIC`
`F_N_SIM_SUN`
`F_SIM_SUN_EXT_B`
### Set Title
Sets the Console's title<br>
`fc::setTitle("My Console");`<br>
### Cursor Control
You can set the cursor's position using the following command:<br>
`fc::setCursorPos(0,0); // sets the cursor to the top left corner`<br>
