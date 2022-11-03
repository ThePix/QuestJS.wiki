There are a lot of options for authors wanting to write a CYOA-style game, such as Squiffy and Twine, so why use QuestJS? What QuestJS offers is a world model. If you are creating a simple game, QuestJS is not the best tool. If you plan to include an inventory and want to track where objects are, then QuestJS is a great alternative.


By default, the CYOA library is not included in a Quest 6 game (though the file is present). The first step, then, is to tell Quest to include this library. To do that, add this line to your settings.js file (and indeed all options that start "settings" should go in that file):

```javascript
settings.libraries.push('cyoa')
```

### Creating Choices

Here is a very quick game to illustrate how to use QuestJS in this way. As we have a world model, we have a player object that moves around within it. The "loc" attribute should be set to the first choice.


```javascript
"use strict"

createItem("me", PLAYER(), {
  loc:"lounge",
})
```

Here is our first choice. Use the "createChoice" function to create your choices (behind the scenes it uses "createRoom"). The "desc" attribute is the text the player will see.

```javascript
createChoice("lounge", {
  desc:"The lounge is boring, you wonder where to go.",
  c1:new Option("Go to dining room"),
  c2:new Option("kitchen", {alias:'Go the other way'}),
  c3:new Option("Just leave"),
})
```

The "c1", "c2" and "c3" attributes are the options that will be presented (behind the scenes, these are actually Exit objects). There will be presented to the player in numerical order, whatever order you put them in here. You are limited to nine (and frankly more than five choices is probably too many for the user).

In "c2" you can see that an "alias" attribute is set; the name will be set to "kitchen". For "c1", the alias will be set to "Go to dining room", while the name will be derived from that by stripping out all non-alphanumeric characters (and that includes accented characters), and turning into lower case, so in the case "gotodiningroom". Every name must be unique, so you cannot have another room called "Goto Dining Room" as that would have the same name attribute.

You can also add options using the "options" array. They will be assigned "c1", "c2", etc in order.

```javascript
createChoice("Go to dining room", {
  desc:"You walk into the dining room. Much better!",
  options:[
    new Option("kitchen", {alias:'Go the other way'}),
    new Option("Just leave"),
  ]
})
```

