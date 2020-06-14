## About

You can make animations by yourself and display them as menu backgrounds or gif-like animations in menus.

_Just think of all the memes you could put in menus with this!_


## Getting started

Every animation has to be in its own folder located at **/.minecraft/config/fancymenu/animations/**.

To make an animation gets recognized as this by the system, it needs to have a properties file located in its root directory. So if you've named your animation folder "myanimation", the properties file should be located at "/config/fancymenu/animations/myanimation/properties.txt".<br>
**This file always needs to be named "properties.txt"!**

Similar to customization files, the file type of animation property files is "TXT".

All frames of your animation have to be in a folder named "animation" inside your root animation folder (same path as the properties.txt file).<br>
These frames needs to be named like 1.png, 2.png, 3.png and so on, to get displayed in the correct order.<br>

Valid file types for frames are **PNG** and **JPEG/JPG**.


## Animation Intros

If you want to play some "intro" frames before the actual animation starts, just create a folder in your root animation directory, name it "intro" and put all your intro frames in it (exactly like how you've put your animation frames in the "animation" folder). Intros only play ONE single time at the beginning of an animation, even if the animation is in loop mode. You can replay the intro everytime the animation gets reloaded by adding `replayanimation = true` to your animation properties file.


## Adding Audio

You don't just want a boring animation? Fine! How about **adding some audio** to it? If you want to have audio files played along with your animation, just create an "audio" folder in your animation root directory and put your WAV sound files in it! The audio file for the main animation must be named "mainaudio.wav" and the audio for the intro must be named "introaudio.wav".

## Setting up the animation

After you prepared your animation folder with a properties.txt file, a folder named "animation" (filled with your animation frames) and an optional folder named "intro" with your intro frames (if you want to include one in your animation), you're almost done, but you need to fill your properties.txt file with some important stuff, before your animation is ready.

The basic layout of every animation properties file should be:

`name = friendly_mushroom`<br>
`loop = true`<br>
`fps = 24`<br>
`width = 1920`<br>
`height = 1080`<br>
`x = 0`<br>
`y = 0`<br>
`replayintro = true`<br>

All animation variables are used in the above example.

The most important variable of this file is the `name` variable.<br>
This is the name of your animation. You need this to **identify your animation** in the **customization system** (and maybe other stuff in the future).

The `loop` variable is used to specify if the animation is looped like a GIF or just plays one time and stops on the last frame.<br>
If `loop` is set to `false`, the last frame of the animation is displayed permanently after it finished playing.

`replayintro` is used to determine if the animation should replay its intro everytime it gets loaded (along with a menu) or if it should only play one time and then never again.

Other variables like `width` or `fps` are pretty much self-explaining, so I save you some time and will not write about every single one in detail.

## Using the animation

If you're done with preparing and setting-up your animation, you can use it in the customization system for actions like `animatebackground` or `addanimation`. To identify your animations, use the `name` you specified in your animation properties file.

**NOTE:** Don't forget to **restart your game** after you've edited an animation or added a new one, because animations are only loaded when the game starts.