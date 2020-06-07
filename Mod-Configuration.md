## About

FancyMenu's config is filled with various options to customize the behaviour of the mod itself, but it also has special options for specific menus like the main menu, which aren't possible with [customization files](https://github.com/Keksuccino/FancyMenu/wiki/Menu-Customization#customize-menus).

## Where to Find the Config

The config.txt file is located in _.minecraft/config/fancymenu/config.txt_.<br>
<br>
You can find the _.minecraft_ folder by searching for "%appdata%" in the windows search bar and clicking on the first result.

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

### General

| Variable | Default | Assignable values | Description |
|-|-|-|-|
| enablesystemtray | true | true/false | If the system tray icon should be active or not. A restart is needed after changing this value. **If this option is deactivated, it's not possible to use the file chooser in the layout creator.** |
| enablehotkeys | true | true/false | If FancyMenu's hotkeys should be enabled or not. A restart is needed after changing this value. Disabling this option will completely remove the FancyMenu section from minecraft's controls menu. |
| playmenumusic | true | true/false | Enable or disable the default minecraft menu music. |