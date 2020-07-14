## About

FancyMenu's config is filled with various options to customize the behaviour of the mod itself, but it also has special options for specific menus like the main menu, which aren't possible with [customization files](https://github.com/Keksuccino/FancyMenu/wiki/Menu-Customization#customize-menus).

## Where to Find the Config

The config.txt file is located at ".minecraft/config/fancymenu/config.txt".<br>
<br>
If you don't know how to find the .minecraft folder, please take a look at [this minecraft wiki page](https://minecraft.gamepedia.com/.minecraft).

## Categories and its Variables

### Customization

| Variable                 | Default | Assignable values | Description                                                                                                         |
|--------------------------|---------|-------------------|---------------------------------------------------------------------------------------------------------------------|
| showcustomizationbuttons | true    | true/false        | Shows FancyMenu's customization buttons (Button Info, Menu Info, Reload) on top of every supported menu. |

### Mainmenu

| Variable                | Default | Assignable values    | Description                                                                                          |
|-------------------------|---------|----------------------|------------------------------------------------------------------------------------------------------|
| hidebranding            | true    | true/false           | Hides the branding text in the bottom-left corner of the main menu.                                  |
| hidelogo                | false   | true/false           | Hides the default minecraft logo in the main menu.                                                   |
| hiderealmsnotifications | false   | true/false           | Hides the notification indicators shown at the left side of the "Realms" button.                     |
| showmainmenufooter      | true    | true/false           | Shows the text footer (Discover more..) added by FancyMenu in the main menu.                         |

### Mainmenu Splash

| Variable       | Default | Assignable values   | Description                                                            |
|----------------|---------|---------------------|------------------------------------------------------------------------|
| hidesplashtext | false   | true/false          | If the splash text should be hidden or not.                            |
| splashrotation | -20     | The rotation value. | Sets the rotation for the splash text.                                 |
| splashoffsetx  | 0       | The X offset.       | Sets the horizontal offset based on the original splash text position. |
| splashoffsety  | 0       | The Y offset.       | Sets the vertical offset based on the original splash text position.   |

### Loading

| Variable           | Default | Assignable values   | Description                                                                                                                                    |
|--------------------|---------|---------------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| gameintroanimation | [empty] | The animation name. | Specify an animation (by the name you gave the animation in its properties) which should play as intro before the main menu is displayed. (Like all the cool games out there) |--------------------|---------|---------------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| loadingscreendarkmode | false | true/false | Enables the loadingscreen darkmode. **ONLY FOR MC 1.14 AND 1.15!** |
| showanimationloadingstatus | true | true/false | When enabled, the animation loading screen will show detailed information about the loading process. |
| allowgameintroskip | true | true/false | If the user can skip the game intro by pressing SPACE or not. |
| customgameintroskiptext | [EMPTY] | Custom skip text. | Set a custom skip text. |

### Minecraft Window

| Variable | Default | Assignable values | Description |
|-|-|-|-|
| customwindowtitle | [empty] | Custom window title. | Specify a custom minecraft window title. |
| customwindowicon | false | true/false | Enables custom minecraft window icons. |

### General

| Variable | Default | Assignable values | Description |
|-|-|-|-|
| enablesystemtray | true | true/false | If the system tray icon should be active or not. A restart is needed after changing this value. **THE SYSTEM TRAY ICON IS ONLY AVAILABLE ON WINDOWS!** |
| enablehotkeys | true | true/false | If FancyMenu's hotkeys should be enabled or not. A restart is needed after changing this value. Disabling this option will completely remove the FancyMenu section from minecraft's controls menu. |
| playmenumusic | true | true/false | Enable or disable the default minecraft menu music. |
| safemode | false | true/false | Maximizes compatibility with the operating system. Useful for certain linux distros. **DISABLES THE FILECHOOSER AND SYSTEM TRAY ICON!** |