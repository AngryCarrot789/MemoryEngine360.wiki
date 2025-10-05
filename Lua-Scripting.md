Accessible in the tools menu (`Tools > Scripting`), this is an alternative to the Task Sequencer for those who prefer coding rather than visual programming. Currently, only integer and floating point numbers can be read and written.

This is still WIP; features like save/save as and open file are missing.

![](https://github.com/user-attachments/assets/a67005d8-0057-4e51-8ff2-692c2c7921c0)

# Reading and Writing values
First you must connect to a console. At the moment, each script requires its own dedicated connection. Click the 3rd button on the bottom-left of the screen to open the connection dialog.

The `engine` table contains the functions for network operations.

## `engine.readnumber(address : string|number, type : string) : number`
This function takes either a number parameter, or a string formatted as hex ('0x' prefix is not required).

The second parameter is the data type, which can be `byte`, `short`, `int`, `long`, `float` or `double`. 

The return value is the number.

## `engine.writenumber(address : string|number, type : string, value : number)`
The first 2 parameters are the same as `engine.readnumber`.

The third parameter is the numeric value.

---

Both of these functions will throw an exception when the address or type or value is invalid. They will also throw if not connected to a console.
