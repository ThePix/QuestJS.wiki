You can give your NPC the illusion of autonomy by given him or her an agenda; a list of instructions to follow.

The agenda attribute is, then, an array of strings. Each string is an instruction, most taking one turn.
```
    agenda:[
      "giveText:Arthur stands up and stretches.", 
      "giveText:'I'm going to find Lara, and show her the garden,' says Arthur.:'Whatever!'", 
      "walkTo:Lara:'Hi, Lara,' says Arthur. 'Come look at the garden.'",
      "joinedBy:Lara:'Sure,' says Lara.",
      "walkTo:garden:'Look at all the beautiful flowers,' says Arthur.",
    ],
```
Each instruction consists of a function name, followed by a number of parameters, all separated by colons. In the example above, the first two use the `giveText` function, which just prints each of the following parameters (so the second will print two messages) - as long as the player is in the same room as the NPC.

The third line uses the `walkTo` function, so the NPC will move to the destination one room per turn. In this case the parameter is another NPC, so the destination will be the room she is in. You can also use "player" or the name of the room. In the turn that the NPC arrives at the destination, the other parameters will be printed out (using `giveText`, so the same rules apply).

The fourth line has another NPC join this one. Hereafter they will act as a group (use `disband` to have them break up). Again, the other parameters get printed using `giveText`.

The last line again uses `walkTo` to have the two NPCs head to another destination.

### Pause and suspend

You can stop an NPC using the `pause` function of the NPC. If the NPC is in a group, this will pause the group. The NPC (or group) will be paused for one turn only. The built-in commands will all pause an NPC if applicable (if the player talks to the NPC or tells the NPC to do something).

You can set the "suspended" attribute to `true` to temporarily halt an agenda. If the NPC is part of a group, you need to do this on the leader. The agenda will resume when you set the "suspended" attribute to `false`.

In this example, the NPC starts asleep ("suspended" set to `true`); talking to him will wake him up, at which point he will follow the agenda.

```
createItem("Arthur",
  NPC(false),
  { 
    loc:"garden",
    examine:function() {
      if (this.suspended) {
        msg("Arthur is asleep.");
      }
      else {
        msg("Arthur is awake.");
      }
    },
    suspended:true,
    properName:true,
    agenda:[
      "giveText:Arthur stands up and stretches.", 
      "giveText:'I'm going to find Lara, and show her the garden,' says Arthur.:'Whatever!'", 
      "walkTo:Lara:'Hi, Lara,' says Arthur. 'Come look at the garden.'",
      "joinedBy:Lara:'Sure,' says Lara.",
      "walkTo:garden:'Look at all the beautiful flowers,' says Arthur.",
    ],
    talkto:function() {
      msg("'Hey, wake up,' you say to Arthur.");
      this.suspended = false;
      this.pause();
      return true;
    }
  }
);
```

Note that the talkto attribute sets "suspended" to false so the agenda will run, but it also pauses the NPC, so he does nothing this turn.