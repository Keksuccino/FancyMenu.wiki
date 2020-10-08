## About
The menu exclusion system allows you to exclude specific menus (or groups of menus) from FancyMenu's customization system.<br>
This can be very helpful when you notice that a menu from a mod is acting weird, when FancyMenu is installed, because the two mods aren't fully compatible.

## Understanding Exclusion Modes
The exclusion system has two modes to exclude a menu.

### Soft Exclusion
The `soft` exclusion mode only excludes the menu from the button customization system. This means, you can still customize the menu and add new objects to it (even custom buttons), but you will not be able to customize the default buttons of a menu. If a menu is excluded from the button customization system, you will not see it's default buttons in the [layout editor](https://github.com/Keksuccino/FancyMenu/wiki/Layout-Editor).

In the most cases, soft exclusion will be enough to fix incompatibility issues for mod menus.

### Full Exclusion
The `full` exclusion mode completely excludes the menu from the whole customization system.<br>
This means, you will not be able to load any type of layout in this menu.

If full exclusion is still not enough to fix the incompatibility issues with the other mod, please open an [issue ticket](https://github.com/Keksuccino/FancyMenu/issues).

## Exclude a Menu

### Via Customization Helper (Ingame)
The easiest way to exclude a menu is by using the **[Exclude Menu](https://github.com/Keksuccino/FancyMenu/wiki/Customization-Helper#exclude-menu)** option in the [customization helper](https://github.com/Keksuccino/FancyMenu/wiki/Customization-Helper).

### Manually Exclude a Menu
But in case of a critical mod incompatibility that causes the game to crash when opening a menu, you can try to manually exclude a menu.

The exclusion config file is located at `.minecraft/config/fancymenu/excludedmenus.txt`.<br>
This file contains all excluded menus.

To add a new menu to this config, you have to add a new section to it.

All exclusion sections should look like this:

```
this.is.a.menu.Identifier {
  mode = full
  startswith = true
}
```
Exclusion sections always start with `<menu identifier> {` and end with `}`.

### Menu Identifier
The text before the `{` is the [menu identifier](https://github.com/Keksuccino/FancyMenu/wiki/FancyMenu-Slang#menu-identifier) of the menu you want to exclude.

### Mode
The `mode` variable can either be `soft` or `full` and is used to set the [exclusion mode](https://github.com/Keksuccino/FancyMenu/wiki/Exclude-Menus#understanding-exclusion-modes).

### Starts With
The `startswith` variable can be `true` or `false`. When set to `true`, it will exclude every menu with a menu identifier that start with the given identifier from the first line of your section. This is useful to exclude groups of menus that start with the same identifier part (like all menus from a specific mod). When `startswith` is set to `false`, it will only exclude a menu with the exact identifier you defined in the first line.

> **NOTE:** Don't forget to [reload the customization system](https://github.com/Keksuccino/FancyMenu/wiki/Customization-Helper#the-reload-button) after editing the exclusion config.