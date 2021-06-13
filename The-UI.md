You can customise the UI in two places. The first is "styles.css", which has the CSS styles for the game. That is the colours, the fonts and stuff like that.

The "styles.css" file is discussed [here](Styling).

The second is the "settings.js" file, which controls whether the various elements are displayed and the actual text that will appear there (and other things unrelated to the interface. Other options in the "settings.js" file are discussed [here](Settings).

### Main Pane

These are pretty self-explanatory.

```javascript
settings.textInput = true       // user types commands
settings.cursor = ">"           // prompt for the commands
settings.cmdEcho = true         // input commands are repeated on screen
settings.typewriter = false     // if true there is a delay between each character when text is printed
settings.typewriterDelay = 25
settings.funcForDisambigMeny = 'showMenuWithNumbers'  // style for the disambiguation menu (a string)
```

This less so:

```javascript
settings.roomTemplate = [
  "{hereDesc}",
  "{objectsHere:You can see {objects} here.}",
  "{exitsHere:You can go {exits}.}",
]
```

This defines what the user sees when the polayer enters a room (or typing LOOK). Each entry in the array will be a paragraph of text, and they all use the text processor. The first line gives the description for the room (the text processor directive `hereDesc` should not be used in any other context). The second line is a list of objects here, the third line a list of possible exits (but the text processor directives mean that these are only used if there is something to list).

This alternative adds the room name as a heading, allows TERSE/BRIEF and VERBOSE to control the room description, and has no exit list.

```javascript
settings.roomTemplate = [
  "#{cap:{hereName}}",
  "{terse:{hereDesc}}",
  "{objectsHere:You can see {objects} here.}",
]
```

You can do a lot with this. How about displaying the "todo" attribute of the location, to flag it still nereds work, using the "todo" class, but not when in "play" mode:

```javascript
settings.roomTemplate = [
  "#{cap:{hereName}}",
  "{terse:{hereDesc}}",
  "{objectsHere:She can see {objects} here.}",
  "{ifNot:settings:playMode:play:{ifExists:currentLocation:todo:{class:todo:{show:currentLocation:todo}}}}",
]
```

If you decide to turn off text input for your game, it can be useful to have it open during development so you can access debugging commands. Rather than leave it to later, you can have it conditionally depend on the play mode. When the play mode is "dev", `settings.textInput` will be true, otherwise it will be false.

```
settings.textInput = settings.playMode === 'dev'
```


### Side Pane

```javascript
settings.panes = 'left'
settings.compass = true
settings.symbolsForCompass = true
settings.inventoryPane = [
  {name:'Items Held', alt:'itemsHeld', test:settings.isHeldNotWorn, getLoc:function() { return game.player.name; } },
  {name:'Items Worn', alt:'itemsWorn', test:settings.isWorn, getLoc:function() { return game.player.name; } },
  {name:'Items Here', alt:'itemsHere', test:settings.isHere, getLoc:function() { return game.player.loc; } },
]
settings.panesCollapseAt = 700
settings.mapAndImageCollapseAt = 1200
```

The `panes` value can be set to "left", "right" or "none". If set to anything else, the UI will not get drawn properly (and an error message will appear in the console telling you). Setting the value to "none" stops them getting drawn at all, so will be faster (though doubtful anyone will notice).

The `compassPane` value turns the compass on or off. Set `symbolsForCompass` to true to have arrows, etc. instead of characters in the compass rose.

The "inventoryPane" value is an array of dictionaries. Set to an empty array to turn off inventories.

The example below sets it up a bit differently. This is for a _Star Trek_ game. The player can hold stuff, but everything else is done through crew members on the bridge. There is also an inventory for talking to someone on the main screen. An "onView" function is created first (and it _must_ be done first).

```
settings.onView = function(item) { return w.ship.onView === item.name }
settings.inventoryPane = [
  {name:'Items Held', alt:'itemsHeld', test:settings.isHeldNotWorn, getLoc:function() { return game.player.name; } },
  {name:'People Here', alt:'itemsHere', test:settings.isHere, getLoc:function() { return game.player.loc; } },
  {name:'On Viewscreen', alt:'itemsView', test:settings.onView },
]
```

The "getLoc" function is required in some cases where the location is not static - for example, the room the player is in changes. It is not required in this example.

Note that the default help command will modify its text based on these settings, so it will be automatically customised for your game.

The side pane will disappear when the screen width is less than `settings.panesCollapseAt`; this is for mobile users. However, you will want to set this to zero if you have no text input to ensure the side pane is always there. The map and/or image windows will disappear when the screen width is less than `settings.mapAndImageCollapseAt`.

### Status Attributes

Adding status attributes is quite unlike Quest 5. Rather than flag an attribute of the game or player as a status attribute, we set up an array of functions; each function can display anything from the game.

```javascript
settings.statusPane = "Status"
settings.statusWidthLeft = 120
settings.statusWidthRight = 40
settings.status = [
  function() { return "<td>Health points:</td><td>" + game.player.hitpoints + "</td>"; },
]
```

The `settings.statusPane` value sets the name of the status pane; if set to `false` the status pane will be turned off.

The status values will be set out in a table to keep values neatly aligned, use `settings.statusWidthLeft` and `settings.statusWidthRight` to adjust the column widths. Unless you have changed the width of the side pane, these should add up to 160.

The `settings.status` value is an array of functions, where each function should return an HTML string defining two TD elements, the name and the value (this will get inserted into a TR, so the `<tr>` tags should not be included). The HTML, then, might look like this:

```javascript
<td>Health points:</td><td>14</td>
```

Although this is more complicated than the Quest 5 version, it is far more flexible, and if you want to do something that is not just a simple number it will be more straightforward. For example, you might want to report the player status as a phrase, without a label. Just return the value in a single table cell set to span two columns.

```javascript
  function() { return '<td colspan="2">' + game.player.status + "</td>" },
```
This example will show both the current hits and maximum hits.

```javascript
  function() { return "<td>Health points:</td><td>" + game.player.hitpoints + "/" + game.player.maxhitpoints + "</td>" },
```

You could even change the background colour to red when hits go below 20%.

```javascript
  function() { return '<td>Health points:</td><td' + (game.player.hitpoint / game.player.maxhitpoints < 0.2 ? ' style="background:red"' : '') + '>' + game.player.hitpoints + "/" + game.player.maxhitpoints + "</td>" },
```

This is getting more complicated, and it might be better to move the work to the player object. Give the player a "getHitsStatus" attribute:

```javascript
  getHitsStatus:function() {
    let s = '<td>Health points:</td><td'
    if (game.player.hitpoint / game.player.maxhitpoints < 0.2) s += ' style="background:red"'
    s += '>' + game.player.hitpoints + "/" + game.player.maxhitpoints + "</td>"
    return s
  }
```

Call that in the status array:

```javascript
settings.status = [
  function() { return game.player.getHitsStatus() },
]
```


This example adds a dollar sign before and a "k" after the value.

```javascript
  function() { return "<td>Bonus:</td><td>$" + game.player.bonus + "k</td>" },
```

Or better, use the `displayMoney` function.

```javascript
  function() { return "<td>Bonus:</td><td>" + displayMoney(game.player.bonus) + "</td>" },
```


_Note:_ The status pane does not use the text processor


### Further UI Options

You can add a function called `settings.customUI` to add additional features to the page. This example adds another `div` that shows the player's health graphically. This could be positioned using CSS in the styles.css file (you cannot position using JavaScript in this function as it is called before the page has been fully created). This needs to go in setting.js so it is set up before the UI is created (in io.js).

```javascript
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

You can add a function, `settings.updateCustomUI`, to have Quest update your UI each turn, for example, to set the value of the player's health in the indicator.

```javascript
settings.updateCustomUI = function() {
  $('#hits-indicator').css('padding-right', 120 * game.player.health / game.player.maxHealth);
};
```


### A note about how UI components are updated

An important difference in approach between Quest 5 and 6 is that Quest 6 assumes one "source of truth", rather than assuming everything gets updated.

To illustrate that, let us suppose we are tracking the user's score. This is a simple integer attribute of the player. However, we also want it be displayed on the screen. The Quest 5 approach is to maintain a second value somewhere, and this is what gets shown on the screen. The implication, then, is that when we update UI components, we send them the values they are to display. We want the score to be updated, so we send the new value to the display.

Quest 6 takes a different approach; it shows the attribute itself, not a copy if it. The reason for that is that we can be sure it is right. However, this means UI components are set up very differently. We do not send the value of score to the UI component whenever it changes or whenever the UI needs updating. Instead, we hand it a function when we create the component. When the component needs to be updated, it calls the function to find the current score.

Part of the reason for doing it this way is that change scripts are not possible, but I think it also gives us a lot more flexibility in what we display.
