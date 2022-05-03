_NOTE: This is not yet in a satisfactory state, and may be subject to change._

A quest is a task that the player is given within a game.

In any game the player clearly has something to achieve to win the game, but there may be parts to that or besides that that have a defined set of steps to reach a specific goal. This is different to a puzzle because the player is told what is necessary for the next step - though that could require solving a puzzle. Quests are often given by other characters, and might include retrieving a certain object, handing a certain object to a specific individual, or whatever.

Authors create a quest using `quest.create`. This adds the quest to an array `quest.data`. Note that this is not saved when the player saves; this means a quest can be modified when the author updates a game. However, progress in a quest is attached to the player object, so is saved. If your game allows the player to control multiple characters, each character's progress in a quest is stored separately, so two or more characters can do the same quest, but each has to do every step of it.

### Creating

The `quest.create` requires a string that is the name of the quest, an array that is each stage of the quest, and optionally a dictionary of other options.

```
quest.create('A carrot for Lara', [
  {text:'Go find a carrot.'},
  {text:'Give the carrot to Lara.'},
])
```

### Handling

There is a suite of functions to handle quests. Each requires the name of the quest (and one requires a number); they return `false` if the action failed; if successful a meta-message is printed and `true` is returned

```
quest.start(name)     // Start the quest (fails if already started)
quest.restart(name)   // Restart the quest (fails if active)
quest.complete(name)  // Complete the quest (fails if not active)
quest.fail(name)      // Fail the quest (fails if not active)
quest.moot(name)      // Moot the quest, i.e., it has become irrelevant (fails if not active)
quest.next(name)      // Move the quest on one step (fails if not active)
quest.set(name, n)    // Set the current step to n (fails if not active, or the current step is already n or more)
```

### Commands

The player can do QUESTS or Q to see a list of current quests, or QUESTS ALL or Q ALL for a list of all started quests.
