_By default, this feature is turned off, as this allows Quest to tell the player that she is not going to get anywhere using TALK TO. To turn it on, go to the setting.js file, and add this:_

```javascript
settings.noTalkTo = false
```

A dynamic conversation uses items as conversation topics, with the topics getting displayed and hidden as the game progresses. We do not have to do anything to an NPC except ensure he or she has no "talkto" attribute (besides the default one).

What we need is some topics...

```javascript
createItem("Mary_The_Garden", TOPIC(true), {
  loc:"Mary",
  alias:"What's the deal with the garden?",
  nowShow:["Mary_The_Garden_Again"],
  script:function() {
    msg("You ask Mary about the garden, but she's not talking.")
  },
})

createItem("Mary_The_Garden_Again", TOPIC(false), {
  loc:"Mary",
  alias:"Seriously, what's the deal with the garden?",
  script:function() {
    msg("You ask Mary about the garden, but she's STILL not talking.")
  },
})

createItem("Mary_The_Weather", TOPIC(true), {
  loc:"Mary",
  alias:"The weather",
  script:function() {
    msg("You talk to Mary about the weather.")
  },
})
```

Each topic is an item with the TOPIC template. The template should be sent `true` if it is visible from the start. Its "loc" attribution has to be set to the name of the NPC, and the "alias" attribute to what the player will see in the menu of conversation choices. The script function will be run if the player chooses that option (an extra option will be added allowing the player to choose none of the above).

The "nowShow" attribute is an array of topic names that should become available after this topic has been used. Conversely, "nowHide" can be used to hide other topics (these are not limited to the NPC; topics for other NPCs can also be shown and hidden). By default a topic is hidden after use, set "hideAfter" to `false` to stop that.

A topic will only be offered to the player if its location is the NPC, and the "isTopicVisible" function is used to determine that. By default this is whether the `loc` attribute is equal to the NPC name, "showTopic" is `true` and "hideTopic" is `false`, but you can add further conditions to determine exactly when a topic is available by giving it a custom "isTopicVisible" function.

In the example below, the second line has four conditions, the first three are the defaults just described; the fourth further checks if the NPC is at s specific locations; the topic will only be displayed if she is.

```javascript
    isTopicVisible:function(char) {
      return this.showTopic && !this.hideTopic && char === this.loc && char.isAtLoc("kitchen");
    },
```

You can set a conversation topic to expire after so many turns, by giving it a "countdown" attribute. The countdown starts from when "showTopic" is true. This is useful for responses to earlier conversations; if a character asks the player's opinion on something, it is a bit weird if the player does not answer until the next day. Clearly some care is required to ensure the game does not become unwinnable.


### Preamble (greeting)

You can give a character a "greeting" function; this will fire before the user is invited to select a topic - but not if there are no topics or the player cannot speak.

This is probably most useful to give a greeting the first time the player talks to this NPC. This is readily accomplished by checking how many times the player has spoken to the NPC; if "talktoCount" is one, this is the first time.


```javascript
  greeting: function() {
    if (this.talktoCount === 1) {
      msg("'Excuse me, can I have a word,' you say to Lara.")
    }
  }
```

An alternative approach to greetings is to give an NPC a single starting topic that is the greeting, and have that then show a set of additional topics.

### `show()` and `hide()`

To have a topic become available, use `show()`, to hide it, use `hide()`.

```
w.Lara_ask_about_flowers.show()
w.Kyle_destoyed_flowers.hide()
```

### Shared topics

Sometimes you have a topic that you want two or more NPCs to have, and it does not really matter which one the player talks to. You can accomplish this by using a custom "belongsTo" function. Let us say the player could ask Toby about the weather as well as Mary

```javascript
createItem("Mary_The_Weather", TOPIC(true), {
  belongsTo:function(loc) { return loc === "Mary" || loc === "Toby" },
  alias:"The weather",
  script:function(npc) {
    msg("You talk to " + npc.alias + " about the weather.")
  },
})
```

Or perhaps it should be available for the one NPC designated as meteorologist, but who that is might change.

```javascript
createItem("Mary_The_Weather", TOPIC(true), {
  belongsTo:function(loc) { return loc === game.player.meteorologist },
  alias:"The weather",
  script:function(npc) {
    msg("You talk to " + npc.alias + " about the weather.")
  },
})
```

### Count

Every topic has a "count" attribute that can be used to determine how many times the user has seen it.


### Topics as an attribute

You might prefer to create topics as an attribute of the character they belong to. This keeps them together, and it a little less typing. Behind the scenes Quest will use the attribute to create the usual topic objects, so the end result is the same, and in fact there is no reason you could not create some topics one way and some the other way.

```javascript
  convTopics:[
    {
      showTopic:true,
      alias:"What's the deal with the garden?",
      nowShow:["Seriously, what's the deal with the garden?"],
      script:function() {
        msg("You ask Mary about the garden, but she's not talking.")
      },
    },
    {
      alias:"Seriously, what's the deal with the garden?",
      script:function() {
        msg("You ask Mary about the garden, but she's STILL not talking.")
      },
    },
    {
      showTopic:true,
      alias:"The weather",
      script:function() {
        msg("You talk to Mary about the weather.")
      },
    },
  ],
```

If you want the topic to be visible from the start, set "showTopic" to `true`. Note hat the "loc" is set automatically.

The object names will be the name of the NPC, followed by "_convTopics_" followed by a number.

For "nowShow" and "nowHide", it is therefore more convenient to use the alias, rather the name, but be aware that if more than one topic has the same alias, Quest will go with the first it finds, _regardless of the NPC_.


### Accessing topic by alias

To show or hide a topic in code, you can use the "findTopic", "showTopic" and "hideTopic" attributes of the _character_, which take the alias, rather than the name. You can add a second attribute, a number indicating which topic with that alias to show or hide.

This example will show the third topic called "Carrots" for Lara.

```
w.Lara.showTopic('Carrots', 3)
```

Using the alias is a little more brittle than using the name; if you later realise you missed an apostrophe, say, you will need to make sure you update not just the topic, but every reference to it.

Note that if Quest fails to find a topic it will assume this is a bug, and will show an error.

### Hyperlinks or Dropdowns or ...

Quest 6 has various menu options. By default, dynamic conversations use hyperlinks with `showMenu`, but you can use any of them as specified in setting.js.

```javascript
settings.funcForDynamicConv = 'showMenuNumbersOnly'
```

The various options are discussed [here](https://github.com/ThePix/QuestJS/wiki/user-Input).

Note that the setting needs the name as a string, as the function does not exist when settings.js is loaded.

### ... Or something else

If you want to create your own custom menu system, create a function that takes three parameters, the title, a list of options and a callback function. This example is just the default renamed. I suggest this is done in code.js.

```
function myCustomMenuFunction(title, options, fn) {
  const opts = {article:DEFINITE, capital:true, noLinks:true}
  io.input(title, options, false, fn, function(options) {
    for (let i = 0; i < options.length; i++) {
      let s = '<a class="menu-option" onclick="io.menuResponse(' + i + ')">';
      s += (typeof options[i] === 'string' ? options[i] : lang.getName(options[i], opts))
      s += '</a>';
      msg(s);
    }
  })
}
```

You then need to add the name to the list in `io`. This will need to be done after the function above has been defined; I suggest immediately after the function in code.js.

```
io.menuFunctions['myCustomMenuFunction'] = myCustomMenuFunction
```

Now in settings.js you can set your function:

```
settings.funcForDynamicConv = 'myCustomMenuFunction'
```