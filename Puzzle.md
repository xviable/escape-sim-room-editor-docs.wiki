> [Logic Objects](https://github.com/xviable/escape-sim-room-editor-docs/wiki/Logic-Objects) > **Puzzle**

---

# Puzzle

The puzzle logic object allows you to mark players' progress, manage available walkthrough sections, and trigger events for other players in versus mode.

## How to set up puzzles

For every puzzle in your room, do the following:
- place one puzzle object
- connect all previous puzzles that are required to solve this puzzle as puzzle conditions
- optional: create a walkthrough section (optional), then connect it under hints
- optional: create in-game hints and catch-up effects for versus mode (e.g. to show outlines of objects where they must be placed, or to remove obstacles), then connect these as competitor targets

## Effects of puzzles

### In Single player mode
- on solving all puzzles listed as conditions, connected walkthrough section is made available
- on solving the puzzle, a sound will play
- on solving the puzzle, all its walkthrough sections will be hidden (unless other active puzzles also list them)
- the competitor targets will be triggered (bug)

### In co-op mode
- same as single-player mode
- a message will be shown to all players "<PLAYER NAME> has solved <PUZZLE NAME>"

### In versus mode
- on solving the puzzle, a sound will play
- a message will be shown to all players: "<PLAYER NAME> has solved <PUZZLE NAME>"
- on solving the puzzle, all its walkthrough sections will become visible for competitors that have not solved the puzzle yet, and have fulfilled their conditions
- on solving the puzzle, all its competitor targets will be triggered for all players (competitors and for active player)


## Settings

**PUZZLE NAME** The name displayed when a puzzle is solved. Leave empty to show no message.
**MUTE SOUND** When checked, no sound will be played when a puzzle is solved
**HINTS** Connects any number of walkthrough sections (use + to add more) - see effects of puzzles above for behaviour in different play modes
**PUZZLE CONDITIONS** Connect to all puzzles that must be solved for this puzzles to be available or solvable
**COMPETITOR TARGETS** A signal (1) is sent to these targets by the puzzle when it's solved. In co-op, they are triggered for opponents. In single player, they are triggered for the triggering player

## Helpful Hints

To avoid triggering competitor targets for the active player (who has already solved the puzzle), route the signal from the puzzle through a lock (password 0,1). Connect the puzzle to pin 2, and connect the event that triggers the puzzle to pin 1.

A puzzle with no condition will reveal its hints at the beginning of the room. If you want to reveal them after other events (for example, when entering a room), use an additional puzzle as condition. Mute that puzzle's sound and leave its name empty, and trigger it when the real puzzle is reached.
Note that this dummy puzzle will still appear in the puzzle count for versus mode.
