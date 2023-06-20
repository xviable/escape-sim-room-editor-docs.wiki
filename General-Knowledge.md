# General Knowledge
This page includes details about general topics


## Walls, Floors, Roofs
Walls and floors and roofs in the room expansion view are not customizable as of yet.
The current workaround is to make them transparent and place objects with textures in their place.

It is not possible to make two directly adjacent rooms with this mode. But you will find wall piece items in the item menu.

## Basic Controls
- Undo: Ctrl + Z
- Redo: Ctrl + Shift + z
- Copy + Paste: Ctrl + D or Ctrl + C. Either of these create a duplicate directly on top of the original, move it away to use it.
- Moving: Press down Right Mouse to look around with the camera. For moving, use WASD while the right mouse button is pressed down. Left shift lets you "run".
- Starting a test run at the camera location instead of the spawn: Ctrl + Click the test run button
- Focus on an item: F
- Slow camera movement: Ctrl + Scroll
- Ctrl wile moving an asset: The Asset will move 0,25 units and snap into place.
- If you have multiple objects that are stacked on top of each other, it is possible to select an object that is behind the closest object if you click the left mouse button. It will first select the object in front, but if you continue clicking the Left mouse button it will cycle through the other objects that are behind the closest object.
- For turning shortcuts: Check Section "Turning"

[Controls Reference](https://github.com/xviable/escape-sim-room-editor-docs/wiki/Controls)

## Other Tips and Tricks
[Fixing Item Orientation](https://github.com/xviable/escape-sim-room-editor-docs/wiki/Fixing-Item-Orientation): You can change the way items face in your inventory using Parent/Child relationships with transparent objects like Transparents and Space Stickers

Forcing lost items back into the host inventory - By Franch

Items that fall through the floor can be forced to "respawn" in the player inventory. If they are tagged as keys or notes they will respawn at 0,2,0, the natural spawn point. But if the spawn is no longer accessible, glitched key items also are not accessible. By having a slot below 0,2,0 catch them and reject them back into the player inventory this problem can be solved. Not all items can fall into a slot, but they can have a parent item that does and then is made tiny and hidden in the important object.

1) You need to be outside of Inventory when the "catch" happens - otherwise it won't go into your inventory, and will instead be on the ground at (0,2,0) which may be suitable if you put a Lost and Found there, but still requires more effort by the player to retrieve their items.

2) You can trigger a "catch" while you are still in inventory including a delayed start; however, as noted in 1 above, you need to exit inventory before the catch happens or you'll miss it. This is problematic, because you don't know how long the Player will stay in inventory.

3) Animations and locks triggered while in inventory occur in real time, rather than when you exit inventory. However, while in Inventory, you will have no visual queues as to what is occurring since your view is frozen (this is true in general, and known).

4) Although animations and locks trigger while you are still in Inventory, Triggers that are triggered by the Player do not - this is the value of using Triggers to set the timing of the respawn catch.

5) If you triggered any Trigger On Enter / On Exit actions that are dependent on the Player while in Inventory, as soon as the Player exits Inventory, those trigger actions perform simultaneously (unless you build in some extra delay logic for the second action, that also triggers on exit of Inventory).

6) Combining 4-5 above, here is a reliable way to catch a respawned item and have it show up within about a second of when the Player exits inventory (admittedly a very specific use-case!):

6a) While in Inventory, perform an action that moves the player in and out of a Trigger. E.g. with an Empty animation set to bounce, that moves the trigger up from below the floor, and then back down below the floor. With this, you have essentially buffered two actions (On Enter and On Exit) that won't occur until the Player exits inventory, since while in Inventory the player isn't technically in the level and can't trigger the Trigger yet.

6b) With the setup in 6a, for the trigger On Enter action, use a Visibility Activator to disable the Collider on the Pickable object you want to respawn and force into inventory (which also needs to be a Key/Hint, and an object that can fall into a slot). This is what initiates the falling/respawn at (0,2,0). You could disable the collider on this object earlier, but that makes the timing of the "catch" more unpredictable since the object will already be somewhere in its respawn loop when the Player exits inventory, but you can't know where.

6c) For the trigger On Exit action, use a Visibility Activator to enable the Collider on the Pickable object. This is what makes the catch possible.

6d) When you exit inventory, the buffered Collider disable/enable occur, causing the object to first fall through the floor and respawn, and then to stop falling through the floor. If your respawn slot is configured correctly at (0,2,0) the respawned item will show up in your inventory within about a second. To shorten the time, extend the size of the respawn slot far beneath the floor, so you catch it before it falls a second time.

6e) You need a slight delay between the disable/enable collider actions, but just long enough for the object to fall through the floor. One is able to trigger the activators directly using the On Enter and On Exit Trigger actions, and control the timing with the empty animation that moves the Trigger up/down. The new "Pause" on the Bounce works well for this, along with Duration 0.
0.10 seconds is a little too fast to reliably have the object fall through the floor, but 0.15 seems to work for the Pause.