> [Logic Objects](https://github.com/xviable/escape-sim-room-editor-docs/wiki/Logic-Objects) > **Display**

---

# Display
A display shows an image or grid of images from a configured sprite sheet. The display shows a particular image when fed an input from a lock.


<img src="https://user-images.githubusercontent.com/2043673/193337470-1df89d2f-1c79-49fc-9595-b9e7086ffb18.png" width="700">

## Properties

**Target Lock**: The lock that will define what images to be shown. As the values sent to the lock changes the display changes to images based on the numbers on the lock. If 0 is sent to the lock, it will display the first image in the sprite sheet. The "password" on the lock will show a preview on the display in the room editor.

**Columns**: The number of columns of images to be shown on the display.

**Rows**: The number of rows of images to be shown on the display.

**Padding**: The amount of horizontal and vertical padding between the shown images.

**Sprite Sheet Columns**: The number of columns in the linked sprite sheet. The display will slice the images evenly from the sprite sheet based on this number.

**Sprite Sheet Rows**: The number of rows in the linked sprite sheet. The display will slice the images evenly from the sprite sheet based on this number.

**Sprite Sheet**: An image containing rows / columns of images to be shown.

