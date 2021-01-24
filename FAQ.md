## About
Here you can find frequently asked questions about FancyMenu.<br>
Please read this before asking anything.

## Frequently Asked Questions

### What is FancyMenu?
FancyMenu is a forge-based minecraft mod to [customize](https://github.com/Keksuccino/FancyMenu/wiki/Menu-Customization) the look and feel of menus in the game, including adding new elements to menus.

### How to get rid of the customization buttons at the top of menus?
You can toggle its visibility by pressing **CTRL + C** (by default; changeable in MC settings) or by changing "showcustomizationbuttons" in the [config](https://github.com/Keksuccino/FancyMenu/wiki/Mod-Configuration) to "false".

If the hotkey isn't working, it could be a hotkey conflict.<br>
It that case, please check the controls settings and change the hotkey.

### How can I customize menus?
If you're new to FancyMenu, please take a look at the [wiki](https://github.com/Keksuccino/FancyMenu/wiki/). It will help you to understand how FancyMenu works and how to make your menus awesome!

### What does term X mean?
If you don't know what's the meaning of one of FancyMenu's special terms, you can check out the [FancyMenu Slang](https://github.com/Keksuccino/FancyMenu/wiki/FancyMenu-Slang) page.

### Can I use FancyMenu in my modpack?
Yes! You can freely use FancyMenu without any special requirements!

### Why is my audio not working?
There are 3 things that could cause your audio to not play correctly in FancyMenu.

**1. The audio is not compatible with FancyMenu.**<br>
Please be sure that your audio has:
- A sample rate of 48KHz
- A bit rate of 16bit
- And is a valid **WAV** file that works outside of MC

**2. Your volume is too low.**<br>
Maybe your MC **master** volume is too low for you to hear the audio.

**3. One of your other mods is incompatible with FancyMenu and causes audio issues.**<br>
In that case, please open a GitHub issue.

### Resizing the minecraft window or changing the scale destroys my layout, what can I do?
You're probably using different/wrong orientations for your elements. Always use the same orientation for elements that should stay in the same position to each other. Take a look at the [wiki](https://github.com/Keksuccino/FancyMenu/wiki/Menu-Customization) if you want to learn more about orientations.

So if you want to, let's say, have all buttons centered in the middle of the screen with always the same space between each other, the best orientation for all of these buttons would be the "mid-centered" orientation. (All buttons need to have this orientation!)

### What's a good place to ask for help about FancyMenu?
I'm very active in [discord](https://discord.gg/UzmeWkD) and will give my best to help you with your problem!

### Menus of another mod are acting weird with FancyMenu installed, what can I do?
This means, the other mod is not fully compatible with FancyMenu.<br>
In this case, please [disable customizations](https://github.com/Keksuccino/FancyMenu/wiki/Customization-Helper#customization-onoff) for this menu.

### The mod is crashing my game! What's wrong?
I'm sorry to hear that! I always try to make FancyMenu as stable as possible, but if you encounter an error or crash, please [open a bug report ticket](https://github.com/Keksuccino/FancyMenu/issues) with detailed informations about what happened and I will give my best to help you and fix the bug!

- **If using other mods:**<br>
One of your other mods could be incompatible with FancyMenu, so please don't forget to check out the [list of incompatible mods](https://github.com/Keksuccino/FancyMenu/wiki/Incompatibility-List) too!

### I have a nice idea, how can I suggest it to you?
That's great! If you have an idea for FancyMenu, please [open a feature request](https://github.com/Keksuccino/FancyMenu/issues)!

### Where can I share my cool menu with the community?
You can share your creations in [r/fancymenu](https://www.reddit.com/r/FancyMenu/) or via [discord](https://discord.gg/UzmeWkD)!

### Will you backport the mod to MC version X?
It's possible that I backport FancyMenu to more older versions in the future, but asking me will not make the porting-process any faster.<br>
You will know it when you see the download on the CurseForge page.

### Why isn’t it possible to remove the mojang copyright text in the main menu?
I will not touch copyright notices for obvious reasons.<br>

You can change its position via the [mod config](https://github.com/Keksuccino/FancyMenu/wiki/Mod-Configuration#mainmenu), but it's not possible to remove it.

### The menu I want to edit doesn’t show my customizations, what’s wrong?
If customizations or config options does not affect a menu, it is possible that a mod is overriding the specific menu, which could make it incompatible with FancyMenu. In that case, check the menu identifier of the menu (you can find it by clicking on the "Menu Info" button) and [open a bug report ticket](https://github.com/Keksuccino/FancyMenu/issues) with your problem. Please include the menu identifier in your report. Thank you!

### Where can I check if my other mods are compatible with FancyMenu?
There is a [list of incompatible mods](https://github.com/Keksuccino/FancyMenu/wiki/Incompatibility-List) in the wiki you can check out!<br>
Of course, this list is not completed, but it's a good start to find why something is not working as expected!

### Why can't I customize buttons of Optifine menus?
Optifine menus are not fully supported by FancyMenu. You can use all customization actions on these menus, but button modifications are disabled because this would break the menu's functionality.

This also includes the video settings menu when Optifine is installed, because Optifine overrides this menu.