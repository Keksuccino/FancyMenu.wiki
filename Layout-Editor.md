## 0. About
The Layout Editor is a fully functional GUI editor, modded into Minecraft, allowing you to edit menu screens like you would edit an image in the image editor of your choice.

It imitates its big editor siblings in many ways like shortcuts and menu design.

![1](https://user-images.githubusercontent.com/35544624/111091017-ee218d00-8531-11eb-9415-e0573c4a46b2.png)

## 1. Where to find the Editor
You can find the Layout Editor in the [Customization Helper](./25x-Customization-Helper#bkmrk-layouts) menu bar.

## 2. Using the Editor
Using the Layout Editor is just as simple as using Paint!

When you open the editor, you will see a menu containing (mostly) all buttons from the menu you want to edit, but don't worry, they're not real buttons, you can't accidentally click them and open another menu or something. 

### 2.1. The Menu Bar
One of the most important menus in the Layout Editor is the menu bar at the top.

![2](https://user-images.githubusercontent.com/35544624/111088667-992d4900-8528-11eb-826d-53beead1afeb.png)

#### 2.1.1. Layout
The **Layout** tab contains everything related to the current layout.<br>
You can edit its properties, like changing the menu background or the GUI scale, and **save** it.<br>
It can also be used to quickly switch between layouts without going back to the parent menu.

![layout](https://user-images.githubusercontent.com/35544624/111088668-992d4900-8528-11eb-9e7b-9802edfedea0.png)

#### 2.1.2. Edit
The **Edit** tab contains basic actions to manage your layout, like **copy/paste elements** or **undo/redo actions**!

![edit](https://user-images.githubusercontent.com/35544624/111088669-992d4900-8528-11eb-9428-57bca3e3d629.png)

#### 2.1.3. Element
The **Element** tab contains everything related to what your layout contains - the layout elements.<br>
You can add new elements to your layout here and manage **audio elements** and **deleted vanilla buttons**.

![element](https://user-images.githubusercontent.com/35544624/111088670-992d4900-8528-11eb-8b5e-896b2c5a2430.png)

### 2.2. Layout Properties
You can find the layout properties by clicking on **Layout -> Properties** in the menu bar or by rightclicking the **blank** editor background.

This will open a context menu with settings to:
- Change the menu background (Background Options)
- Define if your layout should be rendered under vanilla menu elements or above them (Rendering Order)
- Set the GUI scale to force the menu to load with a specific scale (GUI Scale)
- Set the minimum and maximum needed screen size to load the layout (Windowsize Restricts)
- And much more!

![background_rightclick](https://user-images.githubusercontent.com/35544624/111088671-99c5df80-8528-11eb-884f-10308bb2231a.png)

### 2.3. Element Properties
Every element in your layout has its own properties. You can access these properties by **rightclicking** the element.<br>
Not all types of elements have the same properties.

![element_properties](https://user-images.githubusercontent.com/35544624/111088664-97fc1c00-8528-11eb-835f-cf27ca3fa595.png)

## 3. Understanding Element Orientations
Every element in your layout has an [orientation](./25x-element-orientations).<br>
By default, this is always the `top-left` [orientation](./25x-element-orientations) for all elements you've added to a layout and always the `original` [orientation](./25x-element-orientations) for vanilla (and mod) buttons that were already part of the menu.

You can change the [orientation](./25x-element-orientations) of an element by rightclicking it and clicking on **Set Orientation**.

![set_orientation](https://user-images.githubusercontent.com/35544624/111090381-d21cec00-852f-11eb-9e3d-52e72ae83895.png)

Your element will then be moved to the origin point of your chosen [orientation](./25x-element-orientations), which shows you from where the element's position will be calculated.<br>
It depends on its [orientation](./25x-element-orientations) how an element will act when resizing the window. You can easily **test this by resizing the editor window**.

For a more in-detail description about how [orientations](./25x-element-orientations) work and how to choose the correct one, please take a look at the [Element Orientations](./25x-element-orientations) page.

## 4. Handling Stacked Elements
Sometimes, multiple elements will be on the same position, making it impossible to reach the one at the bottom.

Every element in the editor has its own "height level", let's call it "layer".<br>
You will not really recognize this until you need it.

By rightclicking an element stack and clicking on the **Choose Layer** button, you will be able to choose between every element at the position of your mouse.

![layers](https://user-images.githubusercontent.com/35544624/111090674-d4cc1100-8530-11eb-989a-0d0e96b08728.png)

## 5. Shortcuts
The Layout Editor has some very useful and well known shortcuts to quickly navigate through it.

### 5.1. CTRL + Z
This shortcut will **undo** the last thing you've changed in the layout.

### 5.2. CTRL + Y
This shortcut will **redo** the last step if you've previously used the **CTRL + ALT + Z** shortcut.

### 5.3. CTRL + S
This one will save your layout.

### 5.4. CTRL + C
Pressing this shortcut will copy the selected elements.

### 5.5. CTRL + V
This shortcut will paste copied elements to the layout. This can also be used to copy elements to a new layout.

### 5.6. DEL
When an object is focused, you can press **DEL** to quickly delete the object.

### 5.7. Arrow Keys
You can move focused objects by using the arrow keys.

### 5.8. SHIFT-Click
When pressing **SHIFT** while resizing an object, it will be resized by its aspect ratio.

### 5.9. CTRL-Click on Elements
Pressing **CTRL** while clicking on elements will allow you to select multiple elements at once (group select), to move them all together by using the **arrow keys** or changing their properties by rightclicking them.

### 5.10. CTRL + G
Toggle a grid that helps you aligning elements.