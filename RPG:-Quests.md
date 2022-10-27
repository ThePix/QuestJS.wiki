_NOTE: This is still a little experimental state, and may be subject to change._

A quest is a task that the player is given within a game, typically involving a number of steps to complete.

In any game the player clearly has something to achieve to win the game, but there may be parts to that, or besides that, that have a defined set of steps to reach a specific goal. This is different to a puzzle because the player is told what is necessary for the next step - though that could require solving a puzzle. Quests are often given by other characters, and might include retrieving a certain object, handing a certain object to a specific individual, or whatever.

This system is designed for games where the player might have several quests on the go at once; it is a way for both the user and the author to track progress for each. As such it seems to fit best with RPG games so is included in that library.

Authors create a quest using `quest.create`. This adds the quest to an array `quest.data`. Note that this is not saved when the player saves; this means a quest can be modified when the author updates a game. However, progress in a quest is attached to the player object, so is saved. If your game allows the player to control multiple characters, each character's progress in a quest is stored separately, so two or more characters can do the same quest, but each has to do every step of it.

### Using Quests

If you are using the RPG library, you just need to make sure the "quest" file is included in the list.

```javascript
settings.customLibraries.push({folder:'rpg', files:[
  "lang-en", "rpg", "skill", "attack", "item_templates", "npc_templates",
  "commands", "weapons", "monsters", "agenda", "spells", "quest",
]})
```

If you are not using the RPG library, the best solution is to copy the "quest.js" from the "rpg" folder to your game folder, and then add this to settings.js to have it included.

```javascript
settings.files.push('quest')
```

You will need to ensure the file that defines your quests gets loaded after that one, so I suggest having a dedicated file, say called "quests.js", and have it load later, so now it will look like this:

```javascript
settings.files.push('quest')
settings.files.push('quests')
```


### Creating

The `quest.create` requires a string that is the name of the quest, an array that is each stage of the quest, and optionally a dictionary of other options.

```
quest.create('A carrot for Lara', [
  {text:'Go find a carrot.'},
  {text:'Give the carrot to Lara.'},
])
```

### Handling

Once you have a quest created, you can use quest.get to retrieve it.

```
const q = quest.get('A carrot for Lara')
```

Once you have the Quest object, there is a suite of functions you can call on it. They all take the character is a parameter, but this is optional, and it omitted it will assume the player, which is going to be the case pretty much every time.

```
q.start(char, restart)  // Start the quest (fails if already started, unless `restart` is true)
q.complete(char)        // Complete the quest (fails if not active)
q.fail(char)            // Fail the quest (fails if not active)
q.moot(char)            // Moot the quest, i.e., it has become irrelevant (fails if not active)
q.next(char, label)     // Move the quest on one step (fails if not active)
q.state(char)           // Gets the state, an integer, for this quest
q.stage(char)           // Gets the current stage, a dictionary, for this quest if it is active, or `false` otherwise
```

### Commands

The player can do QUESTS or Q to see a list of current quests, or QUESTS ALL or Q ALL for a list of all started quests.

### Quests in action

Starting a quest is just a case of getting the Quest object, and calling the "start" function. In this example, a quest is started when the player first talks to Lara the rabbit.

```
  talk:function() {
    switch (this.talkto_count) {
      case 0 : 
        msg("You say 'Hello,' to the rabbit, 'how is it going?'")
        msg("The rabbit looks at you. 'Need carrots.' She looks plaintively at her round tummy. 'Fading away bunny!")
        quest.get('A carrot for Lara').start()
        break
      default: msg("You wonder what you can talk to the rabbit about."); break
    }
    return true
  },  
```
Note that it is safe to do this repeated for the same quest, as later calls will have no effect.

There are two ways we can handle progressing a quest to the next stage, internally and externally. Internally means the stage itself decides if the quest should be progressed; externally means something outside of the quest is doing it. You can use both in the same quest.

#### Internal progression

To do this internally, a stage needs a "test" attribute; the quest moves to the next stage when the test returns true. The example from above is expanded here to include tests.

```
quest.create('A carrot for Lara', [
  {
    text:'Go find a carrot.',
    test:function(chr) { return w.carrot.loc === chr.name},
  },
  {
    text:'Give the carrot to Lara.', 
    test:function(chr) { return w.carrot.loc === 'rabbit'},
  },
])
```

When the quest is given, the player is looking for a carrot. At the end of each turn the first "test" attribute will be run. It will return `true` if the player currently has the carrot. The quest will then move on to the second stage.

Note that it will only test this for the player; if other characters have quests too, no checking is done for them. It also only checks for the current stage. If Lara gets a carrot some other way, the quest will not complete, if though the task has been done. Nevertheless, this is the preferred solution in most cases.

#### External progression

External progression is a bit more flexible, for one thing it allows you to jump steps. To do that, you need to give a stage a label.

```
quest.create('A carrot for Lara', [
  {
    text:'Go find a carrot.',
  },
  {
    text:'Give the carrot to Lara.',
    label:'carrot given',
  },
])
```

We can then have the carrot move on the quest. Note that for the second step, we use the label. If the first step is missed somehow, giving the carrot will always end the quest (admittedly in this case you need to give the carrot, so if there was another way for Lara to get the carrot you would need to include code there for progressing the quest).

```
createItem("carrot", TAKEABLE(), {
  //loc:"practice_room",
  examine:"A large carrot.",
  afterMove:function(options) {
    if (options.toLoc === player.name) {
      quest.get('A carrot for Lara').next()
    }
    if (options.toLoc === 'rabbit') {
      quest.get('A carrot for Lara').next('carrot given')
    }
  },
})
```

Note that the label points to the current stage; the "next" function will progress the question to the stage _after_ the label. 