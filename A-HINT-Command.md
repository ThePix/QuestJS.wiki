If your game has puzzles of any sort, there is a chance the user will get stuck and might appreciate a hint. How might you create a HINT command?

There are all sorts of ways to do this. The command might note where the player is, and give an appropriate hint. You could have an attribute on the player that gets increments at each stage, and give a hint appropriate to the current stage. Both strategies are good because they only give the player a hint about the current situation, without spoilers for the future.

[Here](https://github.com/ThePix/QuestJS/wiki/A-HINT-Command:-InvisiClues) you will find an alternative approach, which we could call "InvisiClues" - a page with all the clues on it, but hidden unless the player wants to see them.

Another way, popularised by Scott Adams, is to encode the clues, and give the user the key to decode the ones she is interested in; it is described [here](https://github.com/ThePix/QuestJS/wiki/A-HINT-Command:-Decoding-With-A-Key).

