The settings.js file gives the creator the opportunity to modify the game to his or her liking.

### Simple Constants

The first section is a set of constants.

```
const TITLE = "A First Step...";
const AUTHOR = "The Pixie"
const VERSION = "1.1";
const THANKS = ["Kyle", "Lara"];
```
Basic info about your game.

```
// UI options
const PANES = 'Left'; 
const COMPASS = true;
const DIVIDER = "div.png";
const STATUS_PANE = "Status";
const STATUS_WIDTH_LEFT = 120;
const STATUS_WIDTH_RIGHT = 40;
```
The `PANES` value can be set to "Left", "Right" or "None". If set to anything else, the panes will be hidden, and still get drawn. Setting the value to "None" stops them getting draw at all, so will be faster (though doubtful anyone will notice).

The `COMPASS` value turns the compass on or off. The `DIVIDER` is the name of an image file in the `images` folder. This will be inserted between each component of the panes.

The `STATUS_PANE` value sets the name of the status pane. Set to `false` to turn it off. The status values will be set out in a table to keep values neatly aligned, use `STATUS_WIDTH_LEFT` and `STATUS_WIDTH_RIGHT` to adjust the column widths.

```
const USE_DROPDOWN_FOR_CONV = true;
const FAILS_COUNT_AS_TURNS = false;
const LOOK_COUNTS_AS_TURN = false;
```
If `USE_DROPDOWN_FOR_CONV` is `true`, conversation topic  for NPCs will bve preseted in a dropdown box, which can be navigated with the arrow keys. Otherwise a series of hyperlinks will be displayed.

I think if the player fails to do something, say trying to go through an exit when there is no exit, that does not count as a turns script. If you disagree, set `FAILS_COUNT_AS_TURNS` to `true`. I also think that looking at the room should not take a turn (but looking an object should); if you think LOOK should take a turn, set `LOOK_COUNTS_AS_TURN` to `true`.

```
const TEXT_INPUT = true;
const CURSOR = ">";
const CMD_ECHO = true;
const TYPEWRITER = 70;
```

The `TEXT_INPUT` value determines if the command bar is present, i.e., the player can type commands. If so, then `CURSOR` is used as the cursor. If `CMD_ECHO` is true, the text the player typed is displayed. By default, this will be in a different colour to other text. I think that help make clear what is new text, especially useful if something happens when a player leaves a new room, as that will be displayed above the room name. You can change the style of the "inputtext" class in style.css if you prefer otherwise.

The `TYPEWRITER` value gives a delay of this many miliseconds between each character appearing, to give a typewriter effect. This applies to text printed with `msg` and `heading`, but not the other msg functions. The character being printed will be in a larger font; this can be modified by changing the ".typewriter" class in styles.css. Set `TYPEWRITER` to false if you prefer not to have a delay.

```
const CONVERT_NUMBERS_IN_PARSER = false;
```
If you use COUNTABLEs, you might want to set this to true to allow the player to type GET FIVE BRICKS. It makes the parser convert the word "FIVE" to the digit "5" (and any number from 0 to 20), which the COUNTABLE system can then handle.

If set to false, the player will have to type the digits, not the word for the number. However, you may not want that if you have items with numbers in their names (though there are ways around that using the items "regex" attribute). Commands will process faster if this is set to false (say around 20% faster, though on my system they take around 2 ms, so not noticeable anyway).

```
const LANG_FILENAME = "lang-en.js";
```
Sets the language file (which must be in the "lang" directory).

```
const DEBUG = true;
```
No debugging messages (`debugmsg`) will be displayed if this is false.
```
const PARSER_DEBUG = false;
```
If this is true, the parser will give a message showing how it understood the command the player typed.
```
const SPLIT_LINES_ON = "<br>";
```
Text you send to `msg` will be broken into separate lines, separated on this. This example uses (what is effectively) the Quest 5 separator.

```
const SAVE_DISABLED = false;
```
You can disable saving the game. One reason to do that is so you can create objects on the fly. Another is to alienate players...

```
const SECONDS_PER_TURN = 60;
const DATE_TIME_START = new Date('December 25, 2018 13:24:00');
const DATE_TIME_LOCALE = 'en-GB';
const DATE_TIME_OPTIONS = {
  weekday:"long",
  hour:"2-digit",
  minute:"2-digit",
  hour12: true
};
```
These all relate to tracking time, so can be ignored if that is not something you want to do. `SECONDS_PER_TURN` controls how much time passes each turn; in this case 1 minute per turn. You can modify `game.elapsedTime` on a case-by-case basis for fine control. `DATE_TIME_START` is the moment the game starts. Note carefully the format, as it will complain if it cannot understand it. The `DATE_TIME_LOCALE` indicates how the date and time will be displayed (different calendars and numbering systems). Finally `DATE_TIME_OPTIONS` controls what is displayed. The example shown will give "Thursday 1:24 pm".

Here is a second example, where each turn is only half a minute. Note that the start date and time is the moment the game was downloaded by the player, and it uses 24 hour clock.

```
const SECONDS_PER_TURN = 30;
const DATE_TIME_START = Date.now;
const DATE_TIME_LOCALE = 'en-GB';
const DATE_TIME_OPTIONS = {
  hour:"2-digit",
  minute:"2-digit",
  second:"2-digit",
};
```

For all the options see [here](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/toLocaleString).

Use the `getDateTime()` function to get the current game time as a string.

Note that Quest 6 cam handle dates about a quarter of a million years into the future or past, beyond that it will become less and less accurate (but may get confused by changes to the calender, for example at the missing days of 1752!).

```
let EXITS
```

Leave this blank to use the default for your language. But you can override the default here, as this example show:
```
let EXITS = [
  {name:'northwest', abbrev:'NW'}, 
  {name:'forward', abbrev:'F'}, 
  {name:'northeast', abbrev:'NE'}, 
  {name:'in', abbrev:'In', alt:'enter'}, 
  {name:'up', abbrev:'U'},
  
  {name:'port', abbrev:'P'}, 
  {name:'Look', abbrev:'Lk', nocmd:true}, 
  {name:'starboard', abbrev:'S'}, 
  {name:'out', abbrev:'Out', alt:'exit'}, 
  {name:'down', abbrev:'Dn', alt:'d'}, 

  {name:'southwest', abbrev:'SW'}, 
  {name:'aft', abbrev:'A'}, 
  {name:'southeast', abbrev:'SE'}, 
  {name:'Wait', abbrev:'Z', nocmd:true}, 
  {name:'Help', abbrev:'?', nocmd:true}, 
];
```

### Room template

```
const ROOM_TEMPLATE = [
  "%",
  "You can see {objects} here.",
  "You can go {exits}.",
];
```
The ROOM_TEMPLATE constant defines how the room description is displayed. It is an array, with each element of the array corresponding to one line of description.

In this example, the description itself, denoted by a string with just a percentage sign in it, will be displayed first. The list of objects and exits use text processor directives. Here is an alternative with exits and objects on a single line:

```
const ROOM_TEMPLATE = [
  "%",
  "Mary could go {exits}; she could see {objects}.",
]
```


### Status pane

Values in the status pane are laid out in a table with two columns (to keep values aligned; the table lines are not displayed). The width of the columns is set in STATUS_WIDTH_LEFT and STATUS_WIDTH_RIGHT (but this is only used if at least one string entry from the STATUS array is actually used).

Let us look at the `STATUS`array first. Each entry will give a line in the status pane, and can either be a string or a function.

```
var STATUS = [
  "hitpoints",
  function() { return "<td>Spell points:</td><td>" + player.spellpoints + "</td>"; },
  function() { return '<td rowspan="2">' + player.status + "</td>"; },
];
```

In this example the first is a string. If the current player object has an attribute with that name, Quest will display the name (with a capital at the start), followed by the value. If the attribute does not exist, this will be skipped.

The other two examples are functions. These are considerably more complicated, but give you complete control. Each function must return an HTML string that defines one or two table cells.

The STATUS array can be modified during play to show more or less values. If you do change it, you may need to modify it when the player loads a save game (if we get that far).


### Inventory Panes

Here is a simple example for inventories:

```
const INVENTORIES = [
  {name:'You are carrying', alt:'itemsHeld', verbs:'heldVerbs', test:isHeld },
  {name:'You can see', alt:'itemsHere', verbs:'hereVerbs', test:isHere },
];
```

This gives two lists, with the titles "You are carrying" and "You can see". Each entry takes the form of a dictionary, a set of name-value pairs, separated by commas, with curly braces at start and end.

There are four name-value pairs for each. The `name` is simply what the player will see as a title. The `alt` is the name the UI uses, and can only include letters and numbers. As long as it is unique, it can be anything. The `verbs` is the name of the attribute on an item that will list the verbs for that location. If an item is held, Quest will look at the "heldVerbs" attribute to get "Examine" and "Drop" or whatever. Finally `test` is a function that returns `true` if the item is in that location (one of the scope functions).

Here is another example, which uses the three defaults but also adds a custom list. In that instance the `test` function is defined right there. It takes a single parameter, the item, and returns true if that item's location is the spell book.

```
const INVENTORIES = [
  {name:'Items Held', alt:'itemsHeld', verbs:'heldVerbs', test:isHeld },
  {name:'Items Worn', alt:'itemsWorn', verbs:'wornVerbs', test:isWorn },
  {name:'Spells known', alt:'spells', verbs:'spellVerbs', 
    test:function(item) {
      return item.loc == "spellbook";
    }
  },
  {name:'Items Here', alt:'itemsHere', verbs:'hereVerbs', test:isHere },
];
```

### The `intro` function

Use this to display text at the start to introduce your game. The player will be able to see the text repeated using the INTRO command (the idea is the blind players can turn on SPOKEN and then reply the introduction; it is not possible to have the game spoken from the start).

The function can be empty, but it must be present.

### The `setup` function

The last section is the `setup` function. This is run at the start of the game, after the title has been printed, but before the player has been put into the first room. You can use this to set up variables.

The function can be empty, but it must be present.

### Dialog

This part is optional. It will not be applicable to most games and is rather more involved to set up.

Occasionally we want to allow the player to customise her character before starting the game. We can do that here, using a JQuery dialog. I am just going to provide an example, and a relatively simple one at that. Note that the creator can set `DISABLED ` to true while testing, and have some default values set. If you have a large number of fields, the best way is to use a single dialog box, with tabs or buttons so the player can move between them.

```
const DISABLED = false;
var professions = [
  {name:"Agricultural labourer", bonus:"strength"},
  {name:"Software engineer", bonus:"intelligence"},
  {name:"Exotic dancer", bonus:"agility"},
  {name:"Salesman", bonus:"charisma"},
];

$(function() {
  if (DISABLED) {
    var p = getPlayer();
    p.job = professions[0];
    p.isFemale = true;
    p.fullname = "Mary Tester";
    return; 
  }
  var diag = $("#dialog");
  diag.prop("title", "Who are you?");
  var s;
  s = '<p>Name: <input id="namefield" type="text" value="Gal Axy" /></p>';
  s += '<p>Male: <input type="radio" id="male" name="sex" value="male">&nbsp;&nbsp;&nbsp;&nbsp;';
  s += 'Female<input type="radio" id="female" name="sex" value="female" checked></p>';
  s += '<p>Job:<select id="job">'
  for (var i = 0; i < professions.length; i++) {
    s += '<option value="' + professions[i].name + '">' + professions[i].name + '</option>';
  }
  s += '</select></p>';
  
  diag.html(s);
  diag.dialog({
    modal:true,
    dialogClass: "no-close",
    width: 400,
    height: 300,
    buttons: [
      {
        text: "OK",
        click: function() {
          $(this).dialog("close");
          var p = getPlayer();
          job = $("#job").val();
          p.job = professions.find(function(el) { return el.name == job; });
          p.isFemale = $("#female").is(':checked');
          p.fullname = $("#namefield").val();
          if (TEXT_INPUT) { $('#textbox').focus(); }
        }
      }
    ]
  });
});
```