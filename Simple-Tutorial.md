So you want to create a simple game in Quest 6? Here is how.

# Editor

You need a text editor to create games. You can use Notepad on Windows, and Mac and Linux will have similar. However, I recommend [Notepad++](https://notepad-plus-plus.org/).


# Files

The first step is getting the files you need, and in some of them removing the test code. Because this is under development, a couple of files have code in them that is specific to a test game, and there are a few files you do not need.

So first get all the files. Go to the "Code" tab above, and either clone or download the repository. If you have Github, then clone, otherwise download the .zip file and decompress it.

You should then delete these files (if they are already missing, that is fine):

```
quest.js
README.md
rpg.aslx
QToQJS.rb
YamlToQJS.rb
data.xml
quest.xml
town.yml
```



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

# The Player and a room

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

The `createItem` function (and the `createRoom`function`) can take any number of parameters, but expects the firstto be the name of the object, and all the rest to be dictionaries. In this case we add a built in dictionary called "PLAYER", and then our own dictionary, which starts and ends with curly braces:

```
  createItem("me", PLAYER, {});
```

The "PLAYER" dictionary adds a whole bunch of defaults to the object, and there are a number of these defined in "templates.js". We will see more later.

Now we can add values to our dictionary to customise the object. A dictionary is a set of name-value pairs, and will become attributes in the object. You can learn about the built-in ones [here](Properties-for-items).

The name must be a string, composed of letters, digits and underscores. As it has to be a string, it does not need quote marks. The value can be anything! In this case we have three, "loc", "alt" and "examine". I am spacing it out over several lines so it is easier to see what goes where:

```
  createItem("me",
    PLAYER,
    { loc:"lounge", alt:["me", "myself", "player"], examine: "Just a regular guy.", }
  );

```

The "loc" attribute determines where the object is (the location). It should be a string, so needs to go inside quotes. The "alt" attribute is a list of alternative names. Each name goes in quotes, and is separated by commas, with square brackets at the start and end of the list. The "examine" attribute is what the players sees when she examines the object. In this case it is a string, but it can be a function (i.e., script) or even an array of strings and scripts.

At this point we should have a working game. If you double-click the file "page.html" it should appear in your browser. You should be able to LOOK AT ME, and see the text "Just a regular guy."

# Trouble-shooting

We better look quickly at what to do if it does not work. You need to open the developer tools in your browser. In Chrome that is under "More tool", but you can use [CTRL]-[SHFT]-I as a short cut. Make sure you have "Console" selected. Any errors will show up here. Look at the top one and it will give you a file name and a line number (if it says JQuery, skip the top one and look at the next down). This tells you exactly where the error is.

# Room descriptions and objects

If you look back at the room, you will see it has a "desc" attribute; the description the player sees when entering the room. Again, this can be a string, a function or an array of both. If it is just a string, we can fake objects in the room. Change it to this:

```
createRoom("lounge", {
  desc:'A smelly room with an [old settee:couch:sofa] and a [tv:telly].',
});
```

Now go back to your browser, refresh/reload the page, and try to look at the TV. You will get a message:

> It's just scenery.

# A second room

Add another room to the "data.js" file:

```
createRoom("kitchen", {
  desc:'A clean room.',
  west:"lounge",
  afterEnterFirst:function() {
    msg("A fresh smell here!");
  },
});
```

The first thing to point out is that this has been spread out even more, so each name-value pair gets its own line. JavaScript does not care, just do what makes it clearest for yourself.

We have an exit, heading to the lounge (which is denoted as a string, note). We also need to create an exit going the other way:

```
createRoom("lounge",
  { east:"kitchen", desc:"A smelly room with an [old settee:couch:sofa] and a [tv:telly].", }
);
```

Now if you reload the page, you can move from one room to the other.

# Scripts

You may have noticed that the kitchen has a script (or technically a function) that fires when the player first enters the room. It was defined like this

```
  afterEnterFirst:function() {
    msg("A fresh smell here!");
  },
```

Again, this is a name-value pair in the dictionary, with the name "afterEnterFirst", followed by a colon, as usual. Then we have the "function" keyword, followed by the parameters in curved brackets. There are no parameters, but we still need the brackets. The code itself goes inside the curly braces, and has a single line, the `msg` function is used to print some text.

There are five attributes that can be given scripts:

```
  beforeEnter
  beforeEnterFirst
  afterEnter
  afterEnterFirst
  onExit
```

You can also have a function fire when the player uses an exit. Let us create a third room:

```
createRoom("garden", {
  desc:'A wild and over-grown garden.',
  south:function(room) {
    msg("You head back inside.");
    setRoom('kitchen');
  },
});
```

In this room the south exit is a function that prints a message before setting the room. But now we need a way into the garden. Edit the kitchen like this, to illustrate the third type of exit, an `Exit` object.

```
createRoom("kitchen", {
  desc:'A clean room.',
  west:"lounge",
  north:new Exit("garden", { locked:true, lockedmsg:"It seems to be locked." }),
  afterEnterFirst:function() {
    msg("A fresh smell here!");
  }
});
```

An `Exit` object should be used whenever you want the exit to change. In this case the exit will sometimes be locked and sometimes unlocked. For now, just true changing the "locked" attribute between `true`and `false` to confirm it works - we will look at unlocking it in the game later.

# Items

Now create a simple item:

```
createItem("coin",
  TAKABLE,
  { loc:"lounge", examine: "A gold coin."  }
);
```

We have given it a name, "coin", then given it some default values from TAKABLE, which allows the player to pick it, then, in our own dictionary, customised it, specifically giving it a location and description. This is about as asic as it gets!

It is another two items:

```
createItem("glass_cabinet",
  CONTAINER,
  { loc:"lounge", alias:"glass cabinet", examine:"A cabinet with a glass front", transparent:true, }
);

createItem("ornate_doll",
  TAKABLE,
  { loc:"glass_cabinet", alias:"ornate doll", examine:"A fancy doll, eighteenth century." }
);
```

Note that the name cannot include spaces, so we give the proper name in the alias attribute. The doll's location is the name of the cabinet, not the alias.

You can use more than one template. These books useboth TAKABLE and WEARABLE:

```
createItem("boots", 
  TAKABLE,
  WEARABLE,
  { loc:"lounge", pronouns:PRONOUNS.plural, examine:"Some old boots.", }
);
```

They also have the "pronouns" attribute set to the special constant PRONOUNS.plural so Quest will refer to them in the plural.

Here is an NPC item:

```
createItem("Mary",
  NPC_OBJECT(true),
  { loc:"lounge", examine:"An attractive young lady.", properName:true, }
);
```

Note that NPC_OBJECT is actually a function that returns a dictionary, rather than a straight dictionary. It should be sent `true` for a female NPC, `false` for male. Also, "properName" is set to `true`, so Mary never gets "a" or "the" before her name.

Th