The settings.js file gives the creator the opportunity to modify the game to his or her liking.

### Constants

The first section is a set of constants.

```
const TITLE = "A First Step...";
const PANES = 'Left';  //Can be set to Left, Right or None.
const COMPASS = true;
const TEXT_INPUT = true;
const CURSOR = ">";
const LANG_FILENAME = "lang-en.js";  // set to the language file of your choice
const PRE_RELEASE = true;  // Some extra testing is done on start up when this is true
```

Hopefully these are self-explanatory.

### Inventories

The second section defines the inventories for the panes. Again this is a constant, but it takes the form of an array, with one entry per list. Here is a simple example:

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