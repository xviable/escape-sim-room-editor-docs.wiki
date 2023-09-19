As a noob myself, I've learnt a load of things through experimentation and through the amazing help from the group on Discord (if you aren't already on it, JOIN NOW! It's the single best thing you can do).

**Basic Design Stuff**

Start with the end in mind. What is the final puzzle that will trigger the end of the room? What are the puzzles that will lead the player to that point? Design the room keeping in mind the logical movements of the player. Build the puzzles, creating hints and walkthroughs as you go. TEST every time you make a major change, and don't be afraid to ask for testing help in Discord.

**Learn from others**

This is all open-source stuff. You can copy a room that has something you want to learn from but DON'T be a dick and copy things without first getting permission from the original author. You can ask permission in either Discord or Steam - I've found that authors are happy to let me use stuff, I think it's polite to credit them in your room Description. Also - do NOT publish a copy of someone else's room. If you do it by accident - delete it. Immediately!

**Tiny Parents**

There's a lot of things that Tiny Parents will enable. Basically you create a wee little thing and bury it inside its child (make sure the child is now static) then you can use the Tiny Parent as (for example) a key to a slot...which means you can make a slot accept a number of different items as keys. Thanks Robin for this!

The other great thing you can do with Tiny Parents is make items stack in inventory that don't usually stack. Here is a list of things that stack together (thank you again Robin!) - if you find more please let us know so we can add them to the list:

* All notes from the Leonardo map
* Blue gem & yellow 70s dart & large Christmas presents & Black omega pen & Gold omega pen & Omega red small desk plant
* Red gem & blue 70s dart & all toy colored blocks & Treasure Island planks
* White gem & small Christmas presents & blue/green space room vials & 3 pumpkins (the dark, matte, uncarved ones) & 70s plate (breaks into 4 pieces, and then the pieces form their own group) & Black omega mug (breaks into a separate group) & Victorian bolster pillow (cylinder)
* All Wild West cans
* Wild West gold bar & both blue 70s rugs
* 70s chips/crisps
* All 70s limes/slices & basketball & all markers & gas canister & Egypt scroll & Wild West handcuffs
* Pear
* Gingerbread cookie & Yellow pyramid toy
* Omega soda can & all toy letter blocks & Christmas red/blue toy cars
* Connector pin & most blue space tools & Orange 70s bowl & broken black Omega Mug & all Marker lids
* All glass flasks & wooden cart toy (no paint) & Christmas wood chippings
* Yellow wooden car toy & 70s knife & Wild West firewood
* Train toy (do not use - has a red string that falls off) & 70s fork
* Egypt coin
* Opened can of beans
* All Treasure Island cans
* Treasure Island coin
* Treasure Island green coconut
* 70s spoon
* Treasure Island forks & Treasure Island spoons & both Treasure Island pans
* 70s plate after breaking
* Babushka doll
* Leonardo metal cups
* Leonardo gold gear

NOTES:
In order to stack other items: 
* Take one of the stackable items above.
* Make it pickable, tiny and hide it inside the item you wish to use.
* Make it the parent of that item and make the original item static.
* Rename the stackable parent to match the visible item.

You would use one item from each of the above groups to create stacks in inventory, as long as you don't have anything else in the room of that group that would also stack with it accidentally (see 'Gotchas' below).

Gotchas:
* You need to have the child in the right rotational position before parenting it - otherwise the key position changes within the slot and you'll have to redo it. So - create the object, position it where you want the player to find it, make and bury the Tiny Parent, then position the TP in the slot. 
* Once the TP is buried in its child you need to ensure that anytime you want to move the child you must make sure it is the TP you are moving, not the child. That one gets me on a regular basis.
* Some stackables will stack with non-like items (eg items with a basketball TP will stack with items that have a gas canister TP). This causes a lot of confusion for players as they can no longer see both sets of items, so make sure you check the above groups and test **thoroughly**...and do it before you assign the TPs to hundreds of items then find you have to re-do it (voice of experience here).
* The item will inherit the sounds (drop, throw, orbit in inventory) and some other properties of the parent (IE: if it's breakable, or bounces), so be aware of this with items that have recognizable sounds/properties like the basketball (bouncy physics and sounds), glass flasks (sound like it breaks when thrown), etc.