> [Logic Objects](https://github.com/xviable/escape-sim-room-editor-docs/wiki/Logic-Objects) > **Slot**

---

# Slot
Slots get triggered if you place the correct item in them. Every traditional lock with a key will have to have a slot in place. Remember if you make a door "lock", to parent the slot to the door, so that it will move with it when the door opens. Else you end up with floating keys!
It can only be occupied by one item at a time.

### Slot settings:

KEYS
Here you add each item that will be accepted as the correct key for this slot. Everything can be a key, not just actual key shaped items. Just make sure to not accidentally make your keys static.
If you want to have an animated pickable item be a key, you need to assign it as a key BEFORE turning it into an animation. Then it works, even if animated objects can not be added as keys normally.

REJECT KEYS
Items you add here will be accepted into the slot, but they will not trigger the slot to give out a signal.

OUTPUT VALUE
Numerical value that gets send to a lock when the slot gets activated.

UNLOCK SUCCESS
Determines if the slot stays usable after being activated once.

UNLOCK SUCCESS KEY
Decides what happens with the correct key after it activated the slot. MERGE means that it will become a static part of the slot, you can not pick it up anymore. PARENT means that the key will stay in the slot and move with it, but it can be picked up again. EJECT will put the key right back into the player inventory the activation process/animation.
If you have several single use keys in your room, it is advisable to simply merge them to the slot after success to avoid inventory clutter or confusion.

UNLOCK FAILED KEY
The same as with success key. Make sure to not accidentally make false keys merge, else it will prevent the slot from ever being opened.

ANIMATION TYPE
Here you can decide if you want your item to spin like a key, or to do nothing like a properly placed statue or book. Turn Duration and Turn Count determine the turning animation further. You can also make the turn be less than one! This can create lever-like effects sometimes or other interesting stuff. I use less-than-one turn effects in combination with further animation, so that for example a writing pen has a more complex animation consisting of two different movements.

TURN AXIS
Will determine how your key turns. Make sure to test this! Because the default axis makes some of the actual key assets spin sideways! And that looks quite silly.

ON PLACE
If the correct key is placed in the slot, the slot will activate/send a 1 to the items you link here.

ON REMOVE
If the correct key or an incorrect key is removed from the slot, the slot will activate/send a 1 to the items you link here.

Animated items cannot be assigned as keys. Assign them to be keys first, then animate them. This way the key properties will carry over and be retained when it becomes a pickable animation.

Some items can fall into slots if placed or dropped above them, others will fall through slots. To make items fall into slots that normally wouldn't you can give them a slotable parent and hide that inside the actual object. It will lend its slotableness to the child.


---

# Gotchas

- When a slot rejects an incorrect key the slot will send a 0 value to whatever it is connected to

