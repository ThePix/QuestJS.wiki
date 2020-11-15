You can customise the UI in two places. The first is "styles.css", which has the CSS styles for the game. That is the colours, the fonts and stuff like that.

The "styles.css" file is discussed [here](Styling).

The second is the "settings.js" file, which controls whether the various elements are displayed and the actual text that will appear there (and other things unrelated to the interface.


### Side Pane

```
settings.panes = 'Left'
settings.compass = true
symbolsForCompass = true
settings.statusPane = "Status"
settings.statusWidthLeft = 120
settings.statusWidthRight = 40
settings.status = [
  function() { return "<td>Health points:</td><td>" + game.player.hitpoints + "</td>"; },
]
settings.inventories = [
  {name:'Items Held', alt:'itemsHeld', test:util.isHeldNotWorn, getLoc:function() { return game.player.name; } },
  {name:'Items Worn', alt:'itemsWorn', test:util.isWorn, getLoc:function() { return game.player.name; } },
  {name:'Items Here', alt:'itemsHere', test:util.isHere, getLoc:function() { return game.player.loc; } },
]
```

The `panes` value can be set to "left", "right" or "none". If set to anything else, the panes will be hidden, but still get drawn. Setting the value to "none" stops them getting drawn at all, so will be faster (though doubtful anyone will notice).

The `compassPane` value turns the compass on or off. Set `symbolsForCompass` to true to have arrows, etc. instead of characters in the compass rose.

The `statusPane` value sets the name of the status pane. Set to `false` to turn it off. The status values will be set out in a table to keep values neatly aligned, use `statusWidthLeft` and `statusWidthRight` to adjust the column widths.

The "status" value is an array of functions, where each function should return an HTML string defining two TD elements, the name and the value (this will get inserted into a TR, so the `<tr>` tags should not be included).

The "inventoryPane" value is an array of dictionaries. Set to an empty array to turn off inventories.

Note that the default help command will modify its text based on these settings, so it will be automatically customised for your game.


### Main Pane

These are pretty self-explanatory.

```
settings.textInput = true       // player types commands
settings.cursor = ">"           // prompt for the commands
settings.cmdEcho = true         // input commands are repeated on screen
settings.typewriter = false     // if true there is a delay between each character when text is printed
settings.typewriterDelay = 25
```

This less so:

```
settings.roomTemplate = [
  "{hereDesc}",
  "{objectsHere:You can see {objects} here.}",
  "{exitsHere:You can go {exits}.}",
]
```

This defines what the player sees on entering a room (or typing LOOK). Each entry in the array will be a paragraph of text, and they all use the text processor. The first line gives the description for the room (the text processor directive `hereDesc` should not be used in any other context). The second line is a list of objects here, the third line a list of possible exits (but the text processor directives mean that these are only used if there is something to list).

This alternative adds the room name as a heading, allows TERSE/BRIEF and VERBOSE to control the room description, and has no exit list.

```
settings.roomTemplate = [
  "#{cap:{hereName}}",
  "{terse:{hereDesc}}",
  "{objectsHere:You can see {objects} here.}",
]
```

Other options in the "settings.js" file are discussed [here](Settings).

### Further UI Options

You can add a function called `settings.customUI` to add additional features to the page. This example adds another `div` that shows the player's health graphically. This could be positioned using CSS in the styles.css file (you cannot position using JavaScript in this function as it is called before the page has been fully created). This needs to go in setting.js so it is set up before the UI is created (in io.js).


```
settings.customUI = function() {
  document.writeln('<div id="rightpanel" class="sidepanes sidepanesRight">');
  document.writeln('<div id="rightstatus">');
  document.writeln('<table align="center">');
  document.writeln('<tr><td><b>Health</b></td></tr>');
  document.writeln('<tr><td style="border: thin solid black;background:white;text-align:left;\"><span id="hits-indicator" style="background-color:green;padding-right:100px;"></span></td></tr>');
  document.writeln('</table>');
  document.writeln('</div>');
  document.writeln('</div>');
};
```

What it does is use `document.writeln` to add additional HTML to the page. It adds a new DIV element containing all the things we want. It uses the existing CSS classes "sidepanes" and "sidepanesRight", the latter styles it like the standard side panes, the latter positions it on the right.

You can add a function, `settings.updateCustomUI`, to have Quest update you UI each turn, for example, to set the value of the player's health in the indicator.

```
settings.updateCustomUI = function() {
  $('#hits-indicator').css('padding-right', 120 * game.player.health / game.player.maxHealth);
};
```


### Other Miscellaneous Options

You can use `settings.afterLoad` to have something happen after a game is saved or loaded. This can be useful if your custom UI needs updating.