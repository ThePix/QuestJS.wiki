I call something a meta-command if it is about the game system, rather than the game world. LOOK, NORTH and GET HAT are all the game world; they are telling the player character to do something in that world. HELP and TRANSCRIPT are not like that, they are about the player herself interacting with the game system instead.


### HELP, ABOUT/CREDITS and WARNINGS

These three commands tell the player about the game - how to play it, who wrote it, what warning are relevant. They all use scripts defined in the language file, as they are mostly about outputting text.

For the HELP and ABOUT commands, you can append your own game-specific help to the end of the built-in help by setting an array of strings called `settings.additionalHelp` or `settings.additionalAbout`. For the ABOUT command, you can also give a list of people you are thanking in `settings.thanks`, again an array of strings. For WARNINGS, use `settings.warnings`, which can be a string or again an array of strings. These should be set in the settings.js file.

```javascript
settings.additionalHelp = ['HINT: To get you started, you might want to investigate the tower.']
settings.thanks = ['Kyle', 'Lara'];
settings.warnings = 'No warnings are applicable to this game.'
```

You can, alternatively, create functions from scratch for any of these. In that case, the function needs to go into a different file (I suggest code.js).  You need to find the relevant command, and then set its "script" attribution. Note that it must return `world.SUCCESS_NO_TURNSCRIPTS`.

```javascript
findCmd('MetaHelp').script = function() {
  metamsg("Help is available on a number of topics...");
  metamsg("{color:red:HELP GENERAL} or {color:red:HELP GEN}: How to play parser games");
  metamsg("{color:red:HELP GAME}: Suggestions on what to actually do");
  metamsg("{color:red:HELP NPC}: Interacting with other characters");
  metamsg("{color:red:HELP SYSTEM}: About the game system");
  metamsg("{color:red:HELP CREDITS}: Credits, obviously!");
  return world.SUCCESS_NO_TURNSCRIPTS;
}
```


### SPOKEN, INTRO and UNSPOKEN

The SPOKEN command will have Quest read aloud the text. Given you will have missed the introiductory text at this point, the INTRO command will repeat it (though that relies on games using it properly!). UNSPOKEN turns off this feature.


### VERBOSE, TERSE, BRIEF

This control when room descriptions are given. With VERBOSE, a room is described every time the player enters it, with TERSE only the first time, with BRIEF never (but the player can see descriptions with LOOK).

This is controlled in the room template, using the text processor, which defaults to this:

```javascript
settings.roomTemplate = [
  "#{cap:{hereName}}",
  "{terse:{hereDesc}}",
  "{objectsHere:You can see {objects} here.}",
  "{exitsHere:You can go {exits}.}",
],
```

I am not sure how much a player will ever use TERSE or BRIEF, but they were present in early adventure games, and it seems therefore to be required in modern games.


### TRANSCRIPT

The TRANSCRIPT or SCRIPT command can be used to handle saving the input and output in a transcript. This can be useful during beta-testing; the beta-tester plays your game recording a transcript, and then sends it to you. You can then see exactly what got tested and how he got to a situation causing a bug.

The command on its own tells the player the options for the command, and whether it is currently on. Use SCRIPT ON to turn on recording and SCRIPT OFF to turn it off. Use SCRIPT SHOW to display it. To empty the data, use SCRIPT CLEAR. 

You can add options to the SCRIPT SHOW to hide various types of text. Use M to hide meta-information, I to hide your input, P to hide parser errors (when the parser says it has no clue what you mean), E to hide programming errors and D to hide debugging messages. These can be combined, so SCRIPT SHOW ED will hide programming errors and debugging messages, and SCRIPT SHOW EDPID will show only the output game text.

Everything gets saved to memory, and will be lost if the player goes to another web page or closes the browser, but should be saved when the game is saved.

The player can add a comment to the transcript by starting text with a *.

If `settings.playMode` is set to "beta" then the transcript will be automatically going from the start (so your beta-testers do not have to remember to). You can also do ctrl-Enter to quickly open a new tab showing the transcript (a shortcut for SCRIPT SHOW).

Once you have a transcript, it is worthwhile pasting it into a word processor like MS Word or LibreOffice, and do a grammar and spell check. It will probably pick up things the Notepad++ spell check cannot.

You can use the transcript facility to record a walk-through. Start it as normal, but do SCRIPT W to copy the commands only to the clipboard ready to be pasted into a walk-through (see[here](https://github.com/ThePix/QuestJS/wiki/Walk-throughs)).


### SAVE and LOAD

The details of how a game is saved is discussed elsewhere.

Typing SAVE or LOAD tells the player about the save/load system. SAVE or LOAD with a filename will save or load the game. You can also DELETE a file, or use DIR to see a list of saved games.

### HINT

The default HINT command just says there are no hints. There are a lot of ways to set up hints, making it difficult to build something in, but we will look at some alternatives.

However you handle hints, you need to give  the existing command a new script. Here is an example for the hint command. It starts by using `findCmd` to get the named command, then sets it "script" attribute. This simple version just prints the same message whatever the player's progress.

```javascript
findCmd('MetaHint').script = function() {
  metamsg('See if you can stop the profession using the doomsday machine. Perhaps try to cut the power?')
}
```  

This version is location-based. If the current location has a "hint" attribute, that will get displayed.

```javascript
findCmd('MetaHint').script = function() {
  if (w[game.player.loc].hint) {
    metamsg(w[game.player.loc].hint);
  }
  else {
    return lang.hintScript()
  }
}
```  

This is a much more involved version that tracks the player's progress, giving hints about how to achieve the next stage (you can see it in action [here](http://textadventures.co.uk/games/view/q16v8_fowu6twsvfduz4vg/a-tutorial-for-playing-parser-based-games)).

```javascript
findCmd('MetaHint').script = function() {
  if (typeof hint.data[game.player.hintCounter].hint === 'string') {
    metamsg(hint.data[game.player.hintCounter].hint)
  }
  else if (typeof hint.data[game.player.hintCounter].hint === 'function') {
    hint.data[game.player.hintCounter].hint()
  }
  else {
    console.log(hint.data[game.player.hintCounter].name)
    console.log("hint.data[game.player.hintCounter].hint is a " + (typeof hint.data[game.player.hintCounter].hint))
  }
  return world.SUCCESS_NO_TURNSCRIPTS;
}
```

It assumes there is a "hint" dictionary, with an attribute "data" containing all the hints. It should be set up like this:

```javascript
const hint = {}

hint.data = [
  { name:'waitAtStart', hint:'Just type WAIT to get to the next stage.'},
  { name:'northToKitchen', hint:'Type NORTH to go into the kitchen.'},
]
```

Two functions are included, the first for progressing the hint, the second for testing the progress.

```javascript
hint.now = function(name) {
  const n = hint.data.findIndex(el => el.name === name)
  if (n === -1) throw "No hint found called " + name
  if (n > game.player.hintCounter) {
    game.player.hintCounter = n
    if (hint.data[n].tutorial) {
      for (let s of hint.data[n].tutorial.split('|')) tmsg(s)
    }
  }
}

hint.before = function(name) {
  const n = hint.data.findIndex(el => el.name === name)
  if (n === -1) throw "No hint found called " + name
  return (n > game.player.hintCounter) 
}
```


