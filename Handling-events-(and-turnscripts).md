Quest 6 does not have turnscripts as such. Instead you can use any object as a turnscript by giving it the right attributes. This means that if you have an object that has to do something every turn, you can make that object itself be its own turnscript. A great example would be tracking the battery of a torch; you can attach the script that does that to the torch itself, rather than a turnscript in another part of the game. If you clone an object with a turnscript, the clone will have its own turnscript, and they will run entirely separately.

Note that you cannot add a turnscript to an NPC, as they are handled by a [separate system](https://github.com/ThePix/QuestJS/wiki/NPCs:-Following-an-agenda).

The system has a few extra options that makes it rather more flexible, but we will start with a simple example. This is not attached to another object, so in effect is just like a Quest 5 turnscript.

```javascript
createItem("event0", 
  {
    eventPeriod:1,
    eventActive:true,
    eventScript:function() { msg("turnscript"); }
  }
);
```

The "eventScript" is what we want to happen every turn. We set "eventActive" to `true` to have it running, and "eventPeriod" to 1 to have it happen every turn.

In the second example, "eventPeriod" is not set, so this will only fire once. Also, "eventActive" is not set, so at the start of the game this will be skipped. However, we could set it to `true` (`w.event1.eventActive = true`) when the player does something; it will then wait three turns before firing.

```javascript
createItem("event1", 
  {
    eventCountdown:3,
    eventScript:function() { msg("test1 happened: " + this.name); }
  }
);
```

The third example will wait two turns before firing, but will then fire again every five turns after that.

```javascript
createItem("event2", 
  {
    eventCountdown:2,
    eventPeriod:5,
    eventActive:true,
    eventScript:function() { msg("test2 happened: " + this.name); }
  }
);
```

In the last example, there is an "eventCondition" attribute. The event will only fire when twelve turns have passed _and_ the player is in the given room. This is useful if you want to make sure the player witnesses the event.

```javascript
createItem("event3", 
  {
    eventCountdown:12,
    eventActive:true,
    eventCondition:function() { return game.player.loc === "hallway"; },
    eventScript:function() { msg("test3 happened: " + this.name); }
  }
);
```

The default "eventIsActive" attribute is a function that just returns the value of "eventActive", but you can override, for example to use a different attribute. Here is how you might set up the torch mentioned earlier (just the relevant attributes shown):

```javascript
    eventPeriod:1,
    eventIsActive:function() {
      return this.switchedon;
    },
    eventScript:function() {
      this.power--;
      if (this.power === 2) {
        msg("The torch flickers.");
      }
      if (this.power < 0) {
        msg("The torch flickers and dies.{once: Perhaps there is a charger in the garage?}");
        this.doSwitchoff();
      }
    },
```

# Scheduling Events

What if you have things happening to a timetable? You might be writing a detective story, and the murderer is still active; the player has to act to stop more people being murdered. There are, therefore, events scheduled to fire at various points throughout the game. What is the best way to do that?

We can tap into the [agenda system](https://github.com/ThePix/QuestJS/wiki/NPCs:-Following-an-agenda) for NPCs. We do not need a full NPC, just an AGENDA_FOLLOWER, set up like this:

```javascript
createItem("timetable", AGENDA_FOLLOWER(), {
  counter:0,
  agenda:[
    'wait',                            // wait one turn
    'run:script',                      // run the script "script" on this object
    'wait:2',                          // wait two turns
    'run:script:2',                    // run the script "script" on this object with the parameter "2"
    'waitFor:checkStuff',              // wait until the "check" script returns true
    'run:otherScript'                  // run the script "otherScript" on this object
    'wait:3',                          // wait three turns
    'waitFor:checkStuff:otherScript'   // wait until the "check" script returns true, and immediate run "otherScript"
  ],
  script:function(n) {
    this.counter += (n[0] ? parseInt(n[0]) : 1) 
  },
  otherScript:function(n) {
    msg("Counter is " + this.counter) 
  },
  checkStuff:function() { return this.flag },
})
```

The important attribute is "agenda". This is an array of steps.

Each instruction consists of a function name, followed by a number of parameters, all separated by colons. In the example above, there is a comment as well. The scripts here are trivial, but could potentially do anything; move NPCs around, change the weather, start the apocalyse...

You can set the "suspended" attribute to `true` to temporarily halt an agenda. Set back to `false` to get it going again.

NPC agendas have several options for instructions, but most are not really applicable here, and some will just not work. Those in the example above will probably do all you need, given the functions can do anything. In fact, as a general strategy, I would suggest you use "wait" to delay for a set time, then "waitFor" to ensure conditions are right, and use that to call the function. Repeat as often as you need.


### Branching

You can change the schedule at any time with `setAgenda`. The old agenda will be forgotten, and the new one started (suspended will be set to false whatever its previous state).

This allows you to change the scheduled events depending on what the player did. In this rather bland example, the "doStuffTwo" function sets a new agenda, depending on the state of the flag.

```javascript
createItem("timetable", AGENDA_FOLLOWER(), {
  counter:0,
  agenda:[
    'waitFor:checkStuffOne:doStuffOne'
    'waitFor:checkStuffTwo:doStuffTwo'
  ],
  doStuffOne:function(n) {
    // ...
  },
  doStuffTwo:function(n) {
    if (this.flagThree) {
      this.setAgenda([
        'waitFor:checkStuffThree:doStuffThree'
        'waitFor:checkStuffFour:doStuffFour'
      ])
    }
    else {
      this.setAgenda([
        'waitFor:checkStuffFive:doStuffFive'
        'waitFor:checkStuffSix:doStuffSix'
      ])
    }
  },
  checkStuffOne:function() { return this.flagOne },
  checkStuffTwo:function() { return this.flagTwo },
  checkStuffOne:function() { return this.flagOne },
  // ...
})
```

# Coordinated events

The schedule is a great way to manage the high level events, but what if you need finer control? By that I mean that the schedule can be used to determine what phase we are in the game, is it dinner time, has the party started? But sometimes you need to orchestrate events on a turn by turn basis.

Let us set up a schedule, but one phase of that will have several steps that need to interact with the player. It is starting suspended, we will assume something else will kick it off and get us going. At that point it will wait one turn, then do the starter, the main course and the desert.

```
createItem("dinner_timetable", AGENDA_FOLLOWER(), {
  suspended:true,
  agenda:[
    'wait',
    'run:stepped:starter',
    'run:stepped:main',
    'run:stepped:desert',
  ],
  stepped:function(arr) {
    const step = this[arr[0]].find(el => el.test())
    if (!step) return true
    step.func()
    return false
  },
})
```

Each course is going to be handled by the function, `w.dinner_timetable.stepped`. What this does is go through the specified array looking for a suitable step. If it finds one, it runs it, and returns `false`, so this step of the agenda continues next time. If it fails to find one, it just returns `true`, and the schedule moves on to the next one.

All the clever stuff happens in the array. Each element has a "test" and a "func" attributes, and they are arranged in priority order, where an earlier step is considered higher priority. At each turn, the system searches the list for the first outstanding event, and does that one.

Let us suppose Kyle, the master chef, is making soup for the starter.

His first step is opening a can of soup, so this is top priority. However, he only needs to do this if the can is not already open.
His second step is pouring soup into bowls. However, he only needs to do this if they do not already have soup in.
His third step is microwaving the bowls. However, he only needs to do this if they do not already have HOT soup in.
His fourth step is to put the bowls on the table - but only if not already there.

The system starts. The first step test says it is outstanding, so Kyle opens the soup. Now let us suppose the player pours the soup in the bowls. Now when we come to the steps we find that the first two steps are to be skipped, so we go straight to the third.

Now suppose the player empties the bowls down the sink. We go through the list again, first step is done, but second step is outstanding, so now that is done.

Here is how it could be implemented. Note that at each step we change an attribute that can later be used to test the current game state. It is important that these also get changed by other events going on. If the player empties the bowls, it is vital `w.bowls.state` gets set to zero.

```
  starter:[
    {
      test:function() { return !w.soup_can.opened },
      func:function() {
        w.soup_can.opened = true
        msg("Kyle opens the soup can.")
      },
    },
    {
      test:function() { return w.bowls.state === 0 },
      func:function() {
        w.bowls.state = 1
        msg("Kyle pours soup into the two bowls.")
      },
    },
    {
      test:function() { return w.bowls.state === 1 },
      func:function() {
        w.bowls.state = 2
        msg("Kyle microwaves the two bowls.")
      },
    },
    {
      test:function() { return w.bowls.state === 2 },
      func:function() {
        w.bowls.state = 3
        msg("Kyle serves the two bowls of delicious soup.")
      },
    },
  ],
```

This is a simple system. In principle, your system could go down different branches depending on what the player does. Perhaps Kyle just gives up if the player tips away the soup three times...

Note that the "stepped" function can be used with different arrays.
