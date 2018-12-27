The settings.js file gives the creator the opportunity to modify the game to his or her liking.

# Simple Constants

The first section is a set of constants.

```
const TITLE = "A First Step...";
const PANES = 'Left';  //Can be set to Left, Right or None.
const COMPASS = true;
const STATUS_PANE = "Status";  // Set to false to turn off
const STATUS_WIDTH_LEFT = 120; // How wide the columns are in the status pane
const STATUS_WIDTH_RIGHT = 40;
const TEXT_INPUT = true;
const CURSOR = ">";
const LANG_FILENAME = "lang-en.js";  // set to the language file of your choice
const DEBUG = true;
const CMD_ECHO = true;               // echo commands to the screen
```

Hopefully these are self-explanatory.

# Other constants

The second section defines the room template and the status and inventories for the panes. Again these are constants, but now in the form of an array, with one entry per list. 

### The room template

The ROOM_TEMPLATE constant defines how the room description is displayed. It is an array, with each element of the array corresponding to one line of description.

```
const ROOM_TEMPLATE = [
  "%",
  "You can see {objects}.",
  "You can go {exits}.",
]
```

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

### The `setup` function

The last section is the `setup` function. This is run at the start of the game, after the title has been printed, but before the player has been put into the first room.

```
// This function will be called at the start of the game, so can be used
// to introduce your game.
setup = function() {
  msg('This is a test of what we can do.');
}
```

The function can be empty, but it must be present.

### Dialog

This part is option. It will not be applicable to most games and is rather more involved to set up.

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