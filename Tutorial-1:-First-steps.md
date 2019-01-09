So you want to create a simple game in Quest 6? Here is how.

### Editor

You need a text editor to create games. You can use Notepad on Windows, and Mac and Linux will have similar. However, I recommend [Notepad++](https://notepad-plus-plus.org/). It will allow you to have several files open at once, and will colour the JavaScript code. It has aload of other features too.


### Files

The first step is getting the files you need, and in some of them removing the test code. Because this is under development, a couple of files have code in them that is specific to a test game and needs to be removed.

So first get all the files. Go to the "Code" tab above, and either clone or download the repository. If you have Github, then clone, otherwise download the .zip file and decompress it.

Now go into the file "settings.js". Around about line 50 or so you should see these lines:

```
// This function will be called at the start of the game, so can be used
// to introduce your game.
 function setup() {
```

Delete everything after that in the file, but then add one extra line with a right curly brace, so the file ends:

```
// This function will be called at the start of the game, so can be used
// to introduce your game.
function setup() {
}
```

Now go to the "data.js" file, and delete _everything_.


### The Player and a room

We will create a very simple world, with just the player in a room, and check all is working right.

Still in  "data.js", paste this in:

```
  createItem("me",
    PLAYER,
    { loc:"lounge", alt:["me", "myself", "player"], examine: "Just a regular guy.", }
  );

  createRoom("lounge",
    { desc:"A smelly room with an old settee and a tv.", }
  );
```

We use the `createItem` function to create an item, and `createRoom` to create a room. In fact, behind the scenes these are both objects in the same list, just as in Quest, but `createItem` and `createRoom` give them some useful defaults.

There is a lot of punctuation in JavaScript and we need to get it right. We will go through it, building it up to see why it is there. The `createItem` function has a parameter list that starts and ends with parentheses. JavaScript statements end with a semi-colon:

```
  createItem();
```

Also worth pointing out that strings in JavaScript can use either single or double quotes, but you need the same at each end!

The `createItem` function (and the `createRoom`function`) can take any number of parameters, but expects the first to be the name of the object, and all the rest to be dictionaries. In this case we add a built in dictionary called "PLAYER", and then our own dictionary, which starts and ends with curly braces:

```
  createItem("me", PLAYER, {});
```

The "PLAYER" dictionary adds a whole bunch of defaults to the object, and there are a number of these defined in "templates.js". We will see more later.

Now we can add values to our dictionary to customise the object. A dictionary is a set of name-value pairs, and will become attributes in the object. You can learn about the built-in ones [here](Properties-for-items).

The name must be a string, composed of letters, digits and underscores. As it has to be a string, it does not need quote marks. The value can be anything! In this case we have three, "loc", "alt" and "examine". I am spacing it out over several lines so it is easier to see what goes where:

```
  createItem("me",
    PLAYER,
    { loc:"lounge", regex:/^me|myself|player$/, examine: "Just a regular guy.", }
  );

```

The "loc" attribute determines where the object is (the location). It should be a string, so needs to go inside quotes. The "regex" attribute is a list of alternative names, but in the form of a regular expression. It starts `/^` and ends `$/`, with each alternative separated by vertical bars (there is actually a lot more to it than that, but that is enough for us right now). The "examine" attribute is what the players sees when she examines the object. In this case it is a string, but it can be a function (i.e., script) or even an array of strings and scripts.

At this point we should have a working game. If you double-click the file "page.html" it should appear in your browser. You should be able to LOOK AT ME, and see the text "Just a regular guy."

### Trouble-shooting

We better look quickly at what to do if it does not work. You need to open the developer tools in your browser. In Chrome that is under "More tool", In Firefox it is under "Web tools". MS Edge just has Developer Tools in the tools menu.

You can use [CTRL]-[SHFT]-I as a short cut. Or [CTRL]-[SHFT]-J - though in Firefox, it looks a bit different, but you can also do [CTRL]-[SHFT]-K in Firefox. On a Mac, I guess that would be [Command]-[SHFT]-I.

Make sure you have "Console" selected. Any errors will show up here. Look at the top one and it will give you a file name and a line number (if it says JQuery, skip the top one and look at the next down). This tells you exactly where the error is.

I recommend keeping this open whenever you look at your game, so you can quickly see if there are errors. It is a lot better at pinpointing exactly where the error is than Quest 5, though it may not be obvious what it is.

Continue to [Rooms and exits](https://github.com/ThePix/QuestJS/wiki/Tutorial-2:-Rooms-and-exits)...