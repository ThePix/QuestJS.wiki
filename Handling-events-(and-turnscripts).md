Quest 6 does not have turnscripts as such. Instead you can use any object (except NPCs) as a turnscript by giving it the right attributes. This means that if you have an object that has to do something every turn, you can make that object itself be its own turnscript. A great example would be tracking the battery of a torch; you can attach the script that does that to the torch itself, rather than a turnscript in another part of the game. If you clone an object with a turnscript, the clone will have its own turnscript, and they will run entirely separately.

Note that you cannot add a turnscript to an NPC, as they are handled by a [separate system](https://github.com/ThePix/QuestJS/wiki/NPCs:-Following-an-agenda).

The system has a few extra options that makes it rather more flexible, but we will start with a simple example. This is not attached to another object, so in effect is just like a Quest 5 turnscript.

```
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
```
createItem("event1", 
  {
    eventCountdown:3,
    eventScript:function() { msg("test1 happened: " + this.name); }
  }
);
```
The third example will wait two turns before firing, but will then fire again every five turns after that.
```
createItem("event2", 
  {
    eventCountdown:2,
    eventPeriod:5,
    eventActive:true,
    eventScript:function() { msg("test2 happened: " + this.name); }
  }
);
```
In the last example, there is an "eventCondition" attribute. The event will only fire when twelve turns have passed AND the player is in the given room. This is useful if you want to make sure the player witnesses the event.
```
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

```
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


