## About
As of version 1.4, FancyMenu supports creating custom GUIs, displaying them by clicking a button or overriding game menus with them.

> <b>NOTE:</b> The controls to create custom GUIs are disabled by default.<br>
You will need to enable the <b>Advanced Mode</b> in the [FancyMenu Settings](./Mod-Settings).

> <b>NOTE:</b> <b>PLEASE NOTE THAT IT'S NOT RECOMMENDED TO OVERRIDE VANILLA GUIS WITH CUSTOM ONES, YOU SHOULD [USE A LAYOUT](./Customization-Helper#22-layouts) FOR THIS INSTEAD!</b><br>

## Creating a Custom GUI
To create a new GUI, navigate to the [Custom GUIs](./24x-customization-helper#bkmrk-managing-custom-guis) tab in the [Customization Helper](./24x-customization-helper) and click on **New**.

![new-custom-gui](https://user-images.githubusercontent.com/35544624/111208704-638d6c00-85cb-11eb-81c7-047dbbf95916.png)

This will open a popup where you can set all important stuff for your new GUI.

#### Menu Identifier
This is the **unique** identifier for your menu.<br>
It is needed when you want to open your GUI with a [custom button](./24x-custom-buttons) later or when you want to override a menu with it.

#### Menu Title
The menu title is optional and will be shown at the top of your menu, just like in many vanilla menus.

#### Allow ESC
Enabling this will allow users to close your menu by pressing the **ESC** key.

## Adding Content to Custom GUIs
Custom GUIs can be filled with content just like you customize normal Minecraft menus!<br>
Just [create a new layout](./24x-customization-helper#bkmrk-layouts) for it!

## Managing Custom GUIs
You can **open** and **delete** your custom GUIs in the [Custom GUIs tab](./24x-customization-helper#bkmrk-managing-custom-guis) of the [Customization Helper](./24x-customization-helper).

## Using Custom GUIs
There are currently two ways to use custom GUIs.

The first one is using the [`opencustomgui`](./24x-custom-buttons#bkmrk-opencustomgui) button action of [custom buttons](./24x-custom-buttons).<br>
This allows you to open a custom GUI by clicking a button.

The second one is overriding an existing menu with your custom GUI.<br>
This is not recommended and should only be done when there is now way to [edit a menu using layouts](./24x-customization-helper#bkmrk-layouts).