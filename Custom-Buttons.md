## About

You can create custom buttons for menus and specify what they do.<br>
There are some very useful button actions you can attach to it to let it open links, join servers, sending commands and much more!

## Creating Custom Buttons

> **NOTE:** You can create custom buttons in the [layout creator](https://github.com/Keksuccino/FancyMenu/wiki/Menu-Customization#using-the-layout-creator) if you don't want to write everything on your own!
<br>

To create a custom button, you have to create a [customization file](https://github.com/Keksuccino/FancyMenu/wiki/Menu-Customization) first!

In your customization file, create a new customization section for the [`addbutton`](https://github.com/Keksuccino/FancyMenu/wiki/Menu-Customization#addbutton) customization action.

A functional customization section to add a custom button to a menu can look like this:

```
customization {
  action = createbutton
  label = My Button
  buttonaction = openlink
  value = https://google.com
  backgroundnormal = textures/mytexture.png
  backgroundhovered = textures/mytexture2.png
  hideforseconds = 2.6
}
```

The most important part in the example above is the `buttonaction` variable.<br>
This variable specifies which action the button should do when it's getting clicked.

The `value` variable specifies the content of the `buttonaction`. This may be nothing for specific button actions like `quitgame` and is mandatory for button actions like `sendmessage` to define the message to send.

## Button Actions

### openlink
Open a link in your default browser.

| Value needed? | Value content | Examples                  |
|---------------|---------------|---------------------------|
| Yes           | The link      | value = https://google.de |

### sendmessage
Send a message or a command to the chat.

| Value needed? | Value content       | Examples                                               |
|---------------|---------------------|--------------------------------------------------------|
| Yes           | The message/command | value = Hi everyone! :)<br>----<br>value = /time set 0 |

### quitgame
Quit minecraft.

| Value needed? | Value content | Examples |
|---------------|---------------|----------|
| No            | /             | /        |

### joinserver
Join a minecraft server.

| Value needed? | Value content | Examples                                                   |
|---------------|---------------|------------------------------------------------------------|
| Yes           | The server IP | value = 127.0.0.1:25565<br>----<br>value = play.hivemc.com |

### loadworld
Load a minecraft world (from the client's playable minecraft worlds).

| Value needed? | Value content         | Examples                                       |
|---------------|-----------------------|------------------------------------------------|
| Yes           | The world **folder** name | value = My World<br>----<br>value = cool_world |

### openfile
Open a file or folder.

| Value needed? | Value content               | Examples                                                    |
|---------------|-----------------------------|-------------------------------------------------------------|
| Yes           | The path to the file/folder | value = mydata/info.txt<br>----<br>value = images/minecraft |

### prevbackground
Switch to the previous menu background animation.

| Value needed? | Value content | Examples |
|---------------|---------------|----------|
| No            | /             | /        |

### nextbackground
Switch to the next menu background animation.

| Value needed? | Value content | Examples |
|---------------|---------------|----------|
| No            | /             | /        |

### opencustomgui
Open one of your [custom GUIs](https://github.com/Keksuccino/FancyMenu/wiki/Custom-GUIs).

| Value needed? | Value content | Examples |
|---------------|---------------|----------|
| Yes           | The custom GUI identifier | value = mycoolmenu |

### opengui
Open an existing GUI by its menu identifier.

| Value needed? | Value content | Examples |
|---------------|---------------|----------|
| Yes           | The menu identifier (Get it by clicking on the "Menu Info" button in menus) | value = the.menu.identifier |