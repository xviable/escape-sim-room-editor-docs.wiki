> [Object Behaviours](https://github.com/xviable/escape-sim-room-editor-docs/wiki/Object-Behaviours) > **Dial**
---

# Dial
Dials are the most obscure object class as of now. They are rarely used because they are a bit buggy and Turnables basically do the same job. But for some riddles you might need to try your luck with them! They have some unique features. It e.g. allows a turning puzzle piece that does not "snap" into position.

![image](https://user-images.githubusercontent.com/2043673/194778982-0fa935ba-9ba1-477c-9ed9-fdfb254d1277.png)

## Properties
WORLD AXIS
This determines the axis around which the turnable spins. There is no player axis, because the player is supposed to grab a part of the dial and spin it manually in the needed direction. The handling is a bit wonky.

VALUE COUNT
The number of section the dial is split into. Do not enter a 0 here, else the game will try to divide by 0, which leads to errors that will clutter your playerlog.

**Value Output Range**
- Specifies which range of numbers are assigned to each section. It's almost always best to keep these the same (i.e. both would be 12 for a clock face)
- If you have a dial with the VALUE COUNT 4, it has 4 sections to which you can turn your wheels. The OUTPUT those sections give depends on the **Value Output Range**. This is going to be a bit weird, so do not be alarmed if you feel confused at first. Let's take our 4-section turn-able wheel. The top section output (with me applying a forward spin axis) is 0. The following section outputs will be determined by what you enter as "Range". If you have 4 sections from your VALUE COUNT of 4 and then enter 8 as the OUTPUT RANGE, the output of the sectors will look like this:

![image](https://user-images.githubusercontent.com/2043673/194778150-4a5b6870-48e3-4283-b26a-42b4b1252d79.png)

Having a Value Output Range of 12 will give outputs 0, 3, 6, 9.
If you choose numbers that are not equally divertible between the sectors, they will be ignored and the next lower number assumed that works. So e.g. having a Value Output Range of 13 for our 4-sector Dial will still result in the same output as the Value Output Range 12 one. Only Value Output Range 16 will start changing the output values again.
This is really weird stuff, so if you want to use dials, just enter the same numbers for both Value Count and Value Output Range. This should work for nearly all things you plan to do with dials.

SNAP TO POSITION
Seems to be bugged at the moment, but is supposed to work similar as with the turnables.

LOCKS
The lock(s) this dial connects to.


Dials will only output when they are stopped and let go off.

Whenever you can avoid dials, use Turnables instead.

## Helpful Tips
Dials will only output when they are stopped and let go off.

Whenever you can avoid dials, use Turnables instead.