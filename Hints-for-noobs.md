As a noob myself, I've learnt a load of things through experimentation and through the amazing help from the group on Discord (if you aren't already on it, JOIN NOW! It's the single best thing you can do).

**Basic Design Stuff**

Start with the end in mind. What is the final puzzle that will trigger the end of the room? What are the puzzles that will lead the player to that point? Design the room keeping in mind the logical movements of the player. Build the puzzles, creating hints and walkthroughs as you go. TEST every time you make a major change, and don't be afraid to ask for testing help in Discord.

**Learn from others**

This is all open-source stuff. You can copy a room that has something you want to learn from but DON'T be a dick and copy things without first getting permission from the original author. You can ask permission in either Discord or Steam - I've found that authors are happy to let me use stuff, I think it's polite to credit them in your room Description. Also - do NOT publish a copy of someone else's room. If you do it by accident - delete it. Immediately!

**Tiny Parents**

There's a lot of things that Tiny Parents will enable. Basically you create a wee little thing and bury it inside its child (make sure the child is now static) then you can use the Tiny Parent as (for example) a key to a slot...which means you can make a slot accept a number of different items as keys. Thanks Robin for this!

The other great thing you can do with Tiny Parents is make items stack in inventory that don't usually stack. Here is a list of things that stack:

* Basketball
* Toy/Block (Letters)
* Toy/Block (Shapes)
* Toy/Train Toy
* Toy/Wooden Cart Toy
* Toy/Wooden Car Toy
* Toy/Marker
* Toy/Marker Lid
* Toy/Pyramid Toy
* Egypt/Blue Stone Gem
* Egypt/Red Stone Gem
* Egypt/White Stone Gem
* Egypt/Gold Coin
* Office/(Gold or Black) Pen
* Office/Can
* Office/Mug (Omega Logo)
* Space/Gas Container
* Misc/Metal Piece (5th one only?)
* Misc/Glass Flask

Gotchas:
* You need to have the child in the right rotational position before parenting it - otherwise the key position changes within the slot and you'll have to redo it. So - create the object, position it where you want the player to find it, make and bury the Tiny Parent, then position the TP in the slot. 
* Once the TP is buried in its child you need to ensure that anytime you want to move the child you must make sure it is the TP you are moving, not the child. That one gets me on a regular basis.
* Some stackables will stack with non-like items (eg items with a basketball TP will stack with items that have a gas canister TP). This causes a lot of confusion for players as they can no longer see both sets of items. I don't have a definitive list of which ones don't work as expected, so make sure you test thoroughly...and do it before you assign the TPs to hundreds of items then find you have to re-do it (voice of experience here).