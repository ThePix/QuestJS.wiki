_By default, this feature is turned off, as this allows Quest to tell the player that she is not going to get anywhere using TALK TO. To turn it on, go to the setting.js file, and add this:_

```javascript
settings.noTalkTo = false
```

The simple TALK TO system gives the player the options of either talking to an NPC or not. There is no choice in what they will talk about.

This is very simple, just give the character a "talkto" attribute. For example:

```javascript
createItem("Mary", NPC(true),{ 
  loc:"lounge",
  examine:"An attractive young lady.",
  properName:true,
  talkto:"You say 'Hello,' to Mary, and she replies in kind.",
});
```

Note that "properName" is set to `true`, so Quest knows not to put "the" or "a" before her name.

This is a bit dull, if the player repeatedly does TALK TO MARY, they will just be saying hello to each other all the time.


We can make the "talkto" attribute a function, and have it print something different every time (at least, as many as you are willing to write). Quest will automatically do the counting in the "talktoCount" attribute, so the function can just use that with a `switch`. Here is an example:

```javascript
createItem("Mary",  NPC(true), { 
  loc:"lounge",
  examine:"An attractive young lady.",
  properName:true,
  talkto:function() {
    switch (this.talktoCount) {
      case 0 : msg("You say 'Hello,' to Mary, and she replies in kind."); break;
      case 1 : msg("You ask Mary how to get upstairs. 'You know,' she replies, 'I have no idea.'"); break;
      case 2 : msg("'Where do you sleep?' you ask Mary."); msg("'What's \"sleep\"?'"); break;
      default: msg("You wonder what you can talk to Mary about."); break;
    }
  },
});
```

_Note that JavaScript `switch` statements need a `break` at the end of every case (otherwise the next one also get done)._


### Allowing the player to answer

This technique only really works if the command line is turned off, and the player is interacting through the side pane. We can set it up so that if the NPC asks a question, a set of responses appears as options for one turn only.
