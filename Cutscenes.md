# Making a cutscene

isn't complete yet so i'm not gonna do this rn

# In-text commands

When making dialog in Kristal, you're able to input commands directly within the string, with the format of `[command:argument]`. The available commands are as follows:

`color`: Lets you change the color of characters after the command. Accepts 3 possible arguments:
* A string representing a color name. Valid color names are `red`, `blue`, `yellow`, `green`, `white`, `black`, `purple`, `maroon`, `pink`, and `lime`.  
* `reset`, which resets text color back to normal.  
* `#ffffff` or any hex code. The `#` is optional.

`speed`: Affects how fast the speed progresses. The argument is a multiplier to default speed (`[speed:1]` resets the dialog's speed to normal).

`instant`: Makes the textbox advance immediately. Takes no arguments.

`stopinstant`: Stops the textbox from advancing immediately if `instant` was called earlier. Takes no arguments.

`wait`: Pauses the text progressing. The argument is the number of characters to wait; in other words, it pauses for as long as it would take to type x characters at the current speed.