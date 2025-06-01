Accessible at `File > Show Modules`. This window shows all of the modules on the console and provides information about them, such as name, base address/module size, etc. It also shows a list of memory sections for that module.

![image](https://github.com/user-attachments/assets/1cd4b1f4-07f1-43f3-ae4a-97d22e6d32d6)

You can use this to know where to scan for a specific game. Most likely, the game's module name is `default.xex`. 

From there, you can select it on the left list, and copy the Base Address and either module or original size (depending on which is bigger), and paste those into the start/length fields in the main engine window