## About
As of version 1.5, FancyMenu supports multiple [button actions](https://github.com/Keksuccino/FancyMenu/wiki/Custom-Buttons#button-actions) per button.<br>
This is possible by creating a button script containing all button actions you want to run by clicking the button.

## Creating a Script
Buttons scripts are located in `.minecraft/config/fancymenu/buttonscripts`.<br>
To keep it as simple as possible, button scripts are simple text files (.TXT files), allowing you to edit them with every text editor.

Creating a button script is very easy. It's basically just writing multiple [button actions](https://github.com/Keksuccino/FancyMenu/wiki/Custom-Buttons#button-actions) as list (one action per line).

The [button action](https://github.com/Keksuccino/FancyMenu/wiki/Custom-Buttons#button-actions) and its value (if there is one for the specific button action) are going to the same line, separated by colon (':').

A working button script to rename customization files and reload the menu (to switch between layouts by button click) can look like this:

```
renamefile:config/fancymenu/customization/layout.txt;layout.temp
renamefile:config/fancymenu/customization/layout.disabled;layout.txt
renamefile:config/fancymenu/customization/layout.temp;layout.disabled
reloadmenu
```

The code above is all the script needs to work, nothing special. The part before the colon is the [button action](https://github.com/Keksuccino/FancyMenu/wiki/Custom-Buttons#button-actions), everything after the colon is its value.<br>
The `reloadmenu` [button action](https://github.com/Keksuccino/FancyMenu/wiki/Custom-Buttons#button-actions) has no value, that's why there's no colon on this line.

When you're done writing your script, just save it to the `buttonscripts` directory (mentioned above), with whatever name you like. Just be sure that it has the **TXT** file type.

After you've saved your button script, simply press the "Reload" button in the top-right corner of supported menus to load the new button script into FancyMenu and you're done.

## Using Button Scripts
After you're done with writing your script, click on the [Reload button](https://github.com/Keksuccino/FancyMenu/wiki/Customization-Helper#the-reload-button) or restart your game, to load the new button script into the game.

Button scripts can be executed by using the [`runscript`](https://github.com/Keksuccino/FancyMenu/wiki/Custom-Buttons#runscript) button action.<br>
The value for this [button action](https://github.com/Keksuccino/FancyMenu/wiki/Custom-Buttons#button-actions) is the script file name **without the file extension**. So if you've named your button script `myscript.txt`, the button action value would be `myscript`.

> **NOTE**: It's recommended to create layouts with the layout editor. You will then be guided through the whole process of creating objects, like a custom button that executes a button script.