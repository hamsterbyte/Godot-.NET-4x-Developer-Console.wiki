# Developer Console for Godot 4.0+ .NET version 1.0b

This is an implementation of a developer console in Godot 4.0+ .NET using C#. This tool can be used to execute logic in a build that modifies the properties or mechanics of your game without having to change them in the Godot editor and rebuild the project.

This system uses *reflection* to gather all methods decorated with the [ConsoleCommand] attribute.

## License
#### MIT License
Copyright © 2023 hamsterbyte

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

[![MIT License](https://img.shields.io/badge/License-MIT-green.svg)](https://choosealicense.com/licenses/mit/)


## Features

- Useful Command Shortcuts
- Several Predefined Console Commands
- Fully Customizable Color Theme
- Works In Any Godot 4.0+ .NET Project
- Fold Output Messages
- Quick Copy Any Output Line To The Console Command Prompt
- Extensible & Well Documented
- Built-in Calculator and Math functions
- Autocomplete and Command History; Press the *up arrow* on the keyboard to copy the last command string to the command prompt
- Crosshair Mode, a GUI based system built on top of the terminal
- Console commands can accept parameters
- Supports async methods and tasks
- Supports prefixes to organize related methods into method groups
- Supports method descriptions to inform the user of their functionality
- Works in build; the system is not confined to the Godot editor

## Limitations

- The system is specifically designed for use in 2D games, but the terminal can easily be extended to support 3D. Extending the crosshair mode will be more difficult and require substantial modifications to the core mechanics of the crosshair system.
- Command parameters must be strings or primitive types (Boolean, Byte, SByte, Int16, UInt16, Int32, UInt32, Int64, UInt64, IntPtr, UIntPtr, Char, Double, and Single)
- The system technically supports any type that has a Parse() method that allows the type to be parsed from a string. You can include other types by adding an extension method to allow this functionality
   but some characters are restricted as they are used by the command intepreter to decompose the command string: **( ) ,** 