> [Logic Objects](https://github.com/xviable/escape-sim-room-editor-docs/wiki/Logic-Objects) > **Trigger**

---

# Trigger
Triggers are highly useful Logic Items that check if a certain trigger object is within their boundaries or not. This trigger item also can be players! Also triggers are used for many creative workarounds.

### Trigger Settings
IS STICKY
This means the trigger will no longer activate anymore once it was triggered for the first time.

OUTPUT VALUE
Numerical value that gets send to a lock when the trigger field gets activated.

TRIGGERS BY PLAYER
This will cause the Trigger to cause actions when a player enters or leaves the trigger area. Good for timed animations, for traps or for selective teleport!

TRIGGERS BY
Here items can be assigned which will cause the trigger to activate.

ENTER ACTIONS
Things that get activated when a Trigger Item enters the trigger area. This can also be linked to a lock, to create "pressure plates" on the floor! If you want a trigger to be active only as long as the trigger item is inside, add the desired effect (e.g. a lock) here. The trigger will then send a 1 when the object enters and a 0 if it leaves. Do not add the lock to "on leave" then! else it always gets a 1 and never a 0.

EXIT ACTIONS
Things that get activated when a Trigger Item leaves the trigger area. Here a 1 is sent when the trigger object leaves the trigger zone.

BUG WARNING: Do not use your keyboard shortcuts to manipulate Triggers. Buttons like "T" for turning an item 90° or the arrow buttons to move it will cause the game to lose all key bindings, only mouse and UI still work. Thanks to Bovine for this warning.

Triggers that target a lock will ignore the lock's password check delay.

