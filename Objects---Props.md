# Objects / Props

## Properties

### Parent/Child
Objects offer you the option to add a "parent". Objects will show their Parent and their Children when you click them. This mechanism is used to create a hierarchy of objects and to fix objects to each other.

If you move or a parent in the Editor, all children will move in the same way. Later in game only static children or animation children will move with their parent. Draggable and pickable will in game rather behave according to physics.

If you animate a parent, all static and animated children will follow the animation. This is useful to animate things that else could not have an animation due to being a Button or a Slot etc.

Parenting can also be used to scale/deform items in a way that their natural axis would not allow. Because if you deform a parent, the child will be changed as well in the same axis. If you delete the parent connection, the child's deformation will partly go away, but the original form is not regained in most cases. So it will be necessary to keep and hide the deformed parent in your room, preferably static and hidden below the floor.

Parenting can cause issues with animations, scaling and pickables. Items may be warped when you try to manipulate them in the editor or when they move in game or they expand in your inventory. The cause is that parents can impart their traits of being scaled unto their children, even if the changes happen before the child is added. To fix this remove the parent-child connection and use Empties to parent/connect the items.

### Physics
Most items have the option to change their physics status.
STATIC: They will not be interactable for players and do not highlight when looked at in game. They are not affected by gravity.
PICKABLE: Can be picked up into the player inventory. Can be placed freely or even thrown. Will be affected by the laws of physics.
DRAGGABLE: Items will be draggable by the player and follow the laws of gravity. Try to make big clutter items in your rooms either be static or draggable, to prevent inventory overspill.

### Is Obstacle
The checkbox IS OBSTACLE determines if players are able to walk through it. Make sure to check that your chests, closets, doors and other means of storage are obstacles! Else players can just walk right into them and pick up their contents.

Important to know is that the natural obstacle box of many items is not big enough. So people will still be able to pick items from your locked chests in some cases. The way to prevent this from happening is to add additional LOGICAL OBJECT OBSTACLES around a chest e.g., to keep your players at a greater distance.

## Scaling, Moving and Turning
Scaling can be used to mirror items, if they are pulled beyond their thinnest point.

If you press T items will turn on one axis 90°. Just T is the green axis, shift+T is blue axis and alt+T is the red axis. Thanks to Zek for this.

If you align items via turning and moving you can on top of your screen switch between "global view", using the axis system of the room, or "local view", showing you the turning axis and moving directions based on the orientation of the object you selected. This is immensely helpful designs that require several items to not follow the main room axis.

Weird scaling issues of buttons or animations or even pickables that blow up in your inventory can be the result of parenting issues. Scaled parents can affect the scale of their "children". To prevent that make all the objects be the children of an Empty. Or find other ways to not directly assign the affected object to the scaled object.

You can move objects and animations by 0.25 if you hold ctrl while moving. Thanks to Wolff for this!

DO NOT TRY TO T SPIN TRIGGER FIELDS, this causes you to lose your button bindings.