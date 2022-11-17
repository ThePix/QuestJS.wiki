_NOTE: This is still a little experimental state, and may be subject to change._

A quest is a task that the player is given within a game, typically involving a number of steps to complete.

In any game the player clearly has something to achieve to win the game, but there may be parts to that, or besides that, that have a defined set of steps to reach a specific goal. This is different to a puzzle because the player is told what is necessary for the next step - though that could require solving a puzzle. Quests are often given by other characters, and might include retrieving a certain object, handing a certain object to a specific individual, or whatever.

This system is designed for games where the player might have several quests on the go at once; it is a way for both the user and the author to track progress for each. As such it seems to fit best with RPG games so is included in that library.

Authors create a quest using `quest.create`. This adds the quest to an array `quest.data`. Note that this is not saved when the player saves; this means a quest can be modified when the author updates a game. However, progress in a quest is attached to the player object, so is saved. If your game allows the player to control multiple characters, each character's progress in a quest is stored separately, so two or more characters can do the same quest, but each has to do every step of it.

### Using Quests

_If you are using the RPG library_

You just need to make sure the "quest" file is included in the list.

```javascript
settings.customLibraries.push({folder:'rpg', files:[
  "lang-en", "rpg", "skill", "attack", "item_templates", "npc_templates",
  "commands", "weapons", "monsters", "agenda", "spells", "quest",
]})
```

_If you are not using the RPG library_

The best solution is to copy the "quest.js" from the "rpg" folder to your game folder, and then add this to settings.js to have it included.

```javascript
settings.files.push('quest')
```

You will need to ensure the file that defines your quests gets loaded after that one, so I suggest having a dedicated file, say called "quests.js", and have it load later, so now it will look like this:

```javascript
settings.files.push('quest')
settings.files.push('quests')
```

Alternatively, you could include just this one file from the RPG library; however I think there is a significant risk of forgetting to include the file when you come to package the game ready for publication.


### Creating

Use `new Quest` to create a quest; it requires a string that is the name of the quest, and a dictionary of data, just like `createRoom` and `createItem`. The dictionary should include an array called "stages" that is each stage of the quest.

```
new Quest('A carrot for Lara', {
  [
    {text:'Go find a carrot.'},
    {text:'Give the carrot to Lara.'},
  ],
})
```


### Handling

Once you have a quest created, you can use quest.get to retrieve it.

```
const q = quest.get('A carrot for Lara')
```

Now you have the Quest object, there is a suite of functions you can call on it. They all take the character is a parameter, but this is optional, and if omitted it will assume the player, which is going to be the case pretty much every time.

```
q.start(char, restart)  // Start the quest (fails if already started, unless `restart` is true)
q.complete(char)        // Complete the quest (fails if not active)
q.fail(char)            // Fail the quest (fails if not active)
q.moot(char)            // Moot the quest, i.e., it has become irrelevant (fails if not active)
q.next(char, label)     // Move the quest on to the labelled stage, or the next step if label it omitted (fails if not active)
q.state(char)           // Gets the state, an integer, for this quest
q.stage(char)           // Gets the current stage, a dictionary, for this quest if it is active, or `false` otherwise
```


### Commands

The player can do QUESTS or Q to see a list of current quests, or QUESTS ALL or Q ALL for a list of all started quests.


### Quests in action

To get quests to work, you need a mechanism that will get them from one stage to the next. There are two approaches to that, and we can call them internal and external. You can mix and match these even within the same quest.



#### External progression

External progression is a bit more flexible, and perhaps more intuitive at first glance. It simply means we set up other things in the game world to trigger the quest to move on.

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

Note that it is safe to do this repeatedly for the same quest, as later calls will have no effect.

There are two ways we can handle progressing a quest to the next stage, internally and externally. Internally means the stage itself decides if the quest should be progressed; externally means something outside of the quest is doing it. You can use both in the same quest.

We can then have the carrot item move on the quest. Note that for the second step, we use the label. If the first step is missed somehow, giving the carrot will always end the quest (admittedly in this case you need to give the carrot, so if there was another way for Lara to get the carrot you would need to include code there for progressing the quest).


```javascript
new Quest('A carrot for Lara', {
  stages:[
    {
      text:'Go find a carrot.',
      intro:'The rabbit, who you instictive feel is called Lara, claims she will fade away unless given a carrot.',
    },
    {
      text:'Give the carrot to Lara.', 
      intro:'Now you have the carrot you better give it to Lara quickly before she fades away.',
      label:'carrot found',
    },
  ],
})
```


```
createItem("carrot", TAKEABLE(), {
  loc:"practice_room",
  examine:"A large carrot.",
  afterMove:function(options) {
    if (options.toLoc === player.name) {
      quest.get('A carrot for Lara').next('carrot found')
    }
    if (options.toLoc === 'rabbit') {
      quest.get('A carrot for Lara').success()
    }
  },
})
```

Note that the label points to the stage the quest should go to. 


#### Internal progression

With internal progression, the quest decides for itself when to start and when to move to the next stage. I prefer it because every for the quest s in the one place.

Each stage needs a "test" attribute; the quest moves to the next stage when the test returns true. You also need a "startTest" attribute to kick start it all.

```
new Quest('A carrot for Lara', {
  startTest:function() { return w.rabbit.talkto_count > 0 },
  stages:[
    {
      text:'Go find a carrot.',
      test:function(chr) { return w.carrot.loc === chr.name},
    },
    {
      text:'Give the carrot to Lara.', 
      test:function(chr) { return w.carrot.loc === 'rabbit'},
    },
  ],
})
```

After the player first talks to the rabbit, "startTest" will return `true` and the quest become active. Once it is active, at the end of each turn the "test" attribute of each stage will be checked to see if that stage has been done.

When the quest is given, the player is looking for a carrot. At the end of each turn the first "test" attribute will be run. It will return `true` if the player currently has the carrot. The quest will then move on to the second stage.

Once the quest has been progressed, the system will stop testing stages that have been completed. Also note that stages are tested from the bottom up, so if the condition for a later stage is met earlier, it will jump straight there.

Note 1: It will only test this for the player; if other characters have quests too, no checking is done for them. 

Note 2: The test for a particular stage should return `true` when the stage is completed. In the example, the first stage is to get a carrot; the "test" function returns true when the player has done that. This is unlike external progression, where you would use the label for the new stage.

Note 3: There is no going back. If the player subsequently loses the carrot, the quest will not change; it will still think the carrot has been obtained.