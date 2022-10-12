> [Logic Objects](https://github.com/xviable/escape-sim-room-editor-docs/wiki/Logic-Objects) > **Lock**

---

# Lock
Locks are a logic object that, when sent its configured password, will "unlock" and can send an output to another logic object or other objects with specific "Behavior" <!-- TODO: Set a link to behaviors page --> properties set. Locks are used to trigger events (opening chests, winning, animations, etc) when certain requirements are met.

Locks accept input from Dials, Turnables, Buttons, Slots, Triggers and _other Locks._ 


<img src="https://user-images.githubusercontent.com/2043673/193336705-26e33b39-45cc-4461-802e-4f0e1376e59c.png" width="700">

### Properties

**TYPE** _(Inplace | Continuous | Fixed)_
Fixed: Each password number is assigned to one specific source. So having a lock with 3 password digits that are each linked to a different button will get the input "0-1-0" if the second button gets pressed. If the Password was set to be "0 -1 - 0" the lock will then open. That means send out a signal that can acitivate things. Else it will stay locked until the other two buttons are pressed. It works the same with number spinners and dials, just that instead of 0 and 1 they can send other number values that need to be entered as passwords for the lock. A three digit number lock might have the password "4 - 5 - 2" for example. More on that in the Turnable section.

Continuous: Whatever signal is sent to the lock, no matter where it comes from, changes the value next in line. The password digits are not assigned to specific sources. Here is only matters that the required password digits are entered in the correct sequence, not from where they come. The lock will check the password after as many digits have been entered as the password has parts. It checks every number combination from then on. Here it matters that a combination is entered in the correct order. So entering 9,8,1,2,3 (with the password being 1,2,3) will open the lock.
NEEDED FOR KEYPADS OR OTHER RIDDLES THAT REQUIRE INPUTS IN A SPECIFIC ORDER. Use custom output values on your buttons/slots/etc for this.

Inplace: Works in the same way as continuous with the difference that all lock values will be turned to 0 when as many digit were entered as there are password parts. In the example of the "1 - 2 - 3" code where someone accidentally enters the wrong password "1 - 2 - 4" and tries to correct it by later adding a 3, the lock receives the password input "3 - 0 - 0". It loops around too, but resets all further number inputs to 0.

Oops, some of these images are swapped.
<table>
  <tr>
    <img src="https://github.com/xviable/escape-sim-room-editor-docs/blob/main/images/inplace-lock.gif?raw=true" height="125">
    <img src="https://github.com/xviable/escape-sim-room-editor-docs/blob/main/images/continuous-lock.gif?raw=true" height="125">
    <img src="https://github.com/xviable/escape-sim-room-editor-docs/blob/main/images/fixed-lock.gif?raw=true" height="125">
  </tr>
</table>


PASSWORD
Locks need a password, which can consist of one input or several more. To create a new password digit, fill out the empty box. A new empty box for the next digit will appear.
If you want your lock to open to 3 number spinners that you want to show the numbers "1 - 2 - 3" for unlock, you need to enter in the first box "1", in the second box "2" and the third "3". Link each spinner to the lock digit it is supposed to refer to (if you are using the Inplace type of lock, which you should for a normal number lock).
If you want Buttons, Slots, Triggers contribute to a lock, keep in mind that they only can send 0 or 1 to the password digits.

OUTPUT VALUE
The numerical value the lock sends out to another lock when it gets unlocked.

LOGIC TYPE
This determines how the lock handles input. For an example with a 2 button input for a 2 digit password:
AND: Both buttons must be pressed for the lock to open.
OR: Any of the buttons can be pressed for the lock to open. So pressing one after the other triggers the lock twice.
XOR: Just ONE button can be pressed down to cause the lock to unlock. If two buttons are pressed, the lock is locked.

NEGATE
Any input that is NOT the correct password will make the lock unlock. This is used for logic gate setups.

DISABLE ON UNLOCK
This box determines if a lock is reusable or no longer can be interacted with once the password conditions were met for the first time.

CHECK PASSWORD DELAY
Can be set to determine how much time has to pass before the lock checks if the input numbers match the set password.

ON UNLOCK
If the password conditions are met, things that you add here will get activated by the lock. The targets can be animations, effects or more locks.

ON LOCK
If the password conditions are no longer met, things that are added here will get activated. It can activate animations, but apparently this can not be used to send a 1/0 value to another lock.

### Common uses for a lock
1. Used to make a lock in game have actual functionality
2. To trigger an animation when something specific happens
3. To make a display show something
4. To trigger the finish/victory screen

### Gotchas
- Locks that get relocked will turn their status to "0" and send a "passive" 0 to connected locks. That means it will change the input on the connected lock but not cause the lock to check if the password conditions are met
- Remember that Dials and Turnables are able to give input that ranges from 0 to whatever you set, while Button, Slots, Triggers and other Locks only can send one specific number and 0.