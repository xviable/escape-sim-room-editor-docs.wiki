> [Logic Objects](https://github.com/xviable/escape-sim-room-editor-docs/wiki/Logic-Objects) > **Activator**
---

Used to activate and/or deactivate certain props or properties of a prop. To activate the function of a Activator Component target it with a: Button, Animation, or Lock, and trigger it with a signal from one of those logic props. If none of the Targeting checkmarks is checked the Activator Component goes through the list of Targeting Objects but does nothing to the objects. Disabling a property of a prop while it is in a player inventory or in a slot will make the player drop the prop on the player's current location and disable the Targeted properties of the prop.

![image](https://user-images.githubusercontent.com/2043673/194778942-eafdd538-e3ff-4d90-9354-b5a4602e79c2.png)

- Activation Type - Disable/Enable/Toggle
- Targeting Object - Defines whether the Activator Component should enable/disable/toggle the entire prop. This includes disabling the props Renderer and Collider as well as all of the Child prop objects, but the Renderer and Collider states are not changed and are considered to be active if not disabled by this one or another Activator Component for the purposes of using another Activator Component to change them
- Targeting Renderer - Defines whether the Activator Component should enable/disable/toggle the rendering components of a prop. When the rendering components of a prop are disabled you can not see the prop but it’s physics properties remain unchanged.
- Targeting Collider - Defines whether the Activator Component should enable/disable/toggle the collider (physics collision) components of a prop. Disabling Colliders on a prop that is not static results in the prop falling through the floor. Disabling Colliders on a prop that is static means it will not interact with other props using physics, e.g. you can throw other props through it. Does not deactivate the Obstacle property.
- Active On Start - Defines whether the Activator Component should activate on the first frame of starting the level.
- Target Objects - List of props you want to enable/disable/toggle once the Activator Component is activated.