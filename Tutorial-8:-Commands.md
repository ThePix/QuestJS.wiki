... Continued from [Locks](https://github.com/ThePix/QuestJS/wiki/Tutorial-7:-Locks).

Let us suppose the battery charger is a bit faulty, and the player needs to give it a kick to get it to work. We need a KICK command! This will be a very simple command, for more complicated commands, see [this page](https://github.com/ThePix/QuestJS/wiki/Creating-Commands).

There are three parts to this. First the command, then the default response and then the response for the charger.

The code for the command looks like this:

```
new Cmd('Kick', {
  regex:/^(kick) (.+)$/,
  objects:[
    {ignore:true},
    {scope:isHere}
  ]
})
```

What the code does is create a new command, giving it a name and a dictionary of data. The dictionary has two elements, "regex" and "objects". The "regex" is what Quest matches to the text the player typed. The regex has two bits in brackets, "(kick)" and "(.+)"; these are called capture groups, and Quest will save the text it matched against them.

If the player types KICK CHARGER, the first capture group will have "kick", the second will have "charger".

The "objects" tells Quest what to do with each of those. The first will always be kick, we just ignore that. The second is an object, and for an object, we need to tell Quest where to look for that object. `isHere` is a built-in function; this will look for objects in the current room first. Note that if a command fails to match an object in the scope you give, it will default to trying to find a match from all the visible objects, so you cannot assume an item is in a certain place just because you set its scope that way.

So that is our command, but we also need it to be added to the list of commands, so the full code is this (note that in this case I have set "multiple" to `true` so the player can KICK ALL):

```
commands.push(new Cmd('Kick', {
  regex:/^(kick) (.+)$/,
  objects:[
    {ignore:true},
    {scope:isHere, multiple:true},
  ]
}));
```

This needs to go at the top of the "data.js" file, above all the items and rooms.

The command needs to be followed by the default response, which again must be before all the items and rooms in "data.js". What the code does is add a new "kick" attribute to the DEFAULT_ITEM.

```
DEFAULT_ITEM.kick = function() {
  msg("You kick " + this.pronouns.objective + ", but nothing happens.");
  return false;
}
```

It is very basic; it just prints a message, then returns `false` to note that the command failed. Here is a slightly more complicated version for handling multiple objects (it will add the name of the object at the start where appropriate):

```
DEFAULT_ITEM.kick = function(isMultiple) {
  msg(prefix(this, isMultiple) + "You kick " + this.pronouns.objective + ", but nothing happens.");
  return false;
}
```