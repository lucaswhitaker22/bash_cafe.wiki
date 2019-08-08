**IMPORTANT:** Feel free to contribute to this page, if you see anything missing, feel free to add.

##General Rules for Contributors

## File Organization
The main script is called bash_cafe.sh, which will be refereed to as the master script. This includes the main loop which loops once per day in game. This script should also include all global variables with comments explaining when, where and how they are used.

You will see that bash_cafe.sh refers to a number of other function libraries. These libraries are in **_/scripts/functions_** . Currently, these function libraries include:
 - menu_functions.sh
 - save_load_functions.sh
 - upgrade_functions.sh
 - weather_functions.sh
 - calculation_functions.sh

### Menu Functions
Despite its name, this library has more then just menu functions. It also includes any functions that handles some
user-interface stuff (ex. center() centers the cursor and text in the middle of the terminal) while other user-interface stuff is handled in the master script. It also includes some functions that perform the task of a menu (ex. 

### Save/Load Functions

### Upgrade Functions

### Weather Functions

### Calculation Functions
This function library should include any functions that perform arithmetic operations. For example:
 - Calculation profit
 - Calculating sale multiplier


## Reading Comments:
In both the master script and function scripts, you may see functions that are not declared in that script itself, but in one of the function libraries. This will be indicated by a comment following this format:

`#<whatever the function does> (in <the function library>)`

for example:

`#centers cursor and outputs text in middle of terminal (in menu_functions)`

Other comments may describe commands and statements. In theory, basically everything should have a comment so anyone will be able to understand what is going on.

**The comments are still a work in progress. If you add code, add necessary comments. If you see code that may be confusing to newcomers, add comments to help them out.**
