## About

FancyMenu's config is filled with various options to customize the behaviour of the mod itself, but it also has special options for specific menus like the main menu, which aren't possible with [customization files](https://github.com/Keksuccino/FancyMenu/wiki/Menu-Customization#customize-menus).

## Where to Find the Config

The config.txt file is located in _.minecraft/config/fancymenu/config.txt_.<br>
<br>
You can find the _.minecraft_ folder by searching for "%appdata%" in the windows search bar and clicking on the first result.

## Categorys and its Variables

### Customization

| Variable                 | Default | Assignable values | Description                                                                                                         |
|--------------------------|---------|-------------------|---------------------------------------------------------------------------------------------------------------------|
| showcustomizationbuttons | true    | true/false        | If "true", the customization buttons (Button Info, Menu Info, Reload) will be shown on top of every supported menu. |

### Mainmenu

| Variable                | Default | Assignable values    | Description                                                                                          |
|-------------------------|---------|----------------------|------------------------------------------------------------------------------------------------------|
| hidebranding            | true    | true/false           | Hides the branding text in the bottom-left corner of the main menu.                                  |
| hidelogo                | false   | true/false           | Hides the default minecraft logo in the main menu.                                                   |
| hidesplashtext          | false   | true/false           | Hides the yellow splash text in the main menu.                                                       |
| hiderealmsnotifications | false   | true/false           | Hides the notification indicators shown at the left side of the "Realms" button.                     |
| showmainmenufooter      | true    | true/false           | Shows the text footer (Discover more..) added by FancyMenu in the main menu.                         |
| buttonfadein            | true    | true/false           | Shows a custom fade-in animation for the main menu buttons.                                          |
| mainmenufadeinframe     | 1       | The animation frame. | The animation frame at which the buttons should start fading in, if "buttonfadein" is set to "true". |



