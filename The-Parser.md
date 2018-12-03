I will be drawing on Quest 5 a lot!

### No concatenated commands

There will be no facility to concatenate commands, i.e., you will not be able to do GET THE SPADE, THEN GIVE IT TO MARY. Some reasons for that are:

* It is harder to parse multiple commands
* There is a question of whether turn scripts should run between commands. If so, then the situation could change what the player wants to do - maybe taking the spade makes Mary mutate into a terrible, spade-devouring monster! If not, then it is possible to cheat situations when every turn counts, as you can effectively do a doze actions in one turn.
* It is no actual benefit to the player, in the sense that it does not save keystrokes.

### Limited to two object roles per command

So you can PUT OBJECT1 IN OBJECT2, or TIE OBJECT1 TO OBJECT2, but nothing with OBJECT3. Note that OBJECT1 or OBJECT2 could stand for multiple objects (hopefully one day!).

### Explicit OBJECT1, etc.

My current thinking is that each object needs to have some details in the command object (or dictionary), saying where to look for matching objects, where multiple objects are allowed.
