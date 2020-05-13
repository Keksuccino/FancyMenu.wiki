## About

You can create custom buttons for menus and specify what they do.<br>
There are some very useful button actions you can attach to them to let them open links, join servers, sending commands and much more!

## Creating Custom Buttons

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