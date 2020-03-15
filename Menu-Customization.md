## About

The menu customization system allows you to customize nearly every menu in the game, even menus from other mods!


## Getting started

Customizations are applied to menus by writing them into customization files.

To make it as simple as possible, the file type of said customization files is TXT (e.g. mainmenu.txt).<br>
You can create one by **right-clicking** into a folder and click on **New -> Textfile**.

So before starting to customize a menu, its necessary to create a customization file for the menu you want to edit in **/.minecraft/config/fancymenu/customization/**.


## Customize menus

After you created a new customization file, you can start to fill it with stuff!

The basic layout of every menu customization file should be:

`type = menu`

`type-meta {`<br>
  `identifier = the.identifier.of.your.menu`<br>
`}`

`customization {`<br>
  `action = the_action_type`<br>
  `other_variable = some_value`<br>
`}`