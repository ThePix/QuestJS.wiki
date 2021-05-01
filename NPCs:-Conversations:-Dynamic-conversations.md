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

The object names will be the name of the NPC, followed by "_convTopics_" followed by a number. For "nowShow" and "nowHde", it is more convenient to use the alias, rather the name. Be aware that if more than one topic has the same alias, Quest will go with the first it finds, regardless of the NPC.

### Hyperlinks or Dropdowns

Note that dynamic conversations can use either hyperlinks or drop-down menus, depending on the setting of `settings.dropdownForConv` in settings.js.

```javascript
settings.dropdownForConv = true
```

While hyperlinks might look better, a dropdown can be used without a mouse, and may be better for the visually impaired (though that needs to be confirmed). Dropdowns may be more suitable if there are a lot of options, but it really come down to personal taste.

### ... Or something else

You might prefer a list of options to appear over the side pane. This might feel more nature if the player is using the sidepanes to play your game, as everything clickable is in the same region of the screen.

This is not built in, but can be added without too much trouble, and hooks into the existing system. The first thing we need to do is hijack "talkto" for all the NPCs. That can be done by setting it on `npc_utilities`, however, the timing is important. This has to be done _after_ `npc_utilities` has been created (in lib/_npc.js), and _before_ you create any NPCs. Unless you set it up otherwise, code.js will be the first of your files to be loaded (other than settings.js), so it should be safe in there, but if you are doing something odd with regards to file load order, be aware of this restriction.

```javascript
npc_utilities.talkto = function() {
  if (!game.player.canTalk(this)) return false
  const topics = this.getTopics(this)
  game.player.conversingWithNpc = this
  if (topics.length === 0) return failedmsg(lang.no_topics, {char:game.player, item:this})
  topics.push(lang.never_mind)
  showSidePaneOptions(this, topics, function(result) {
    $('#sidepane-menu').remove()
    if (result !== lang.never_mind) {
      result.runscript()
    }
  })
  return world.SUCCESS_NO_TURNSCRIPTS;
}

function showSidePaneOptions(item, options, fn) {
  const opts = {article:DEFINITE, capital:true}
  io.input('', options, false, fn, function(options) {
    let s = '<div id="sidepane-menu"><p class="sidepane-menu-title">Talk to ' + lang.getName(item, {article:DEFINITE}) + ':</p>'
    for (let i = 0; i < options.length; i++) {
      s += '<p value="' + i + '" onclick="io.menuResponse(' + i + ')" class="sidepane-menu-option">';
      s += (typeof options[i] === 'string' ? options[i] : lang.getName(options[i], opts))
      s += '</p>';
    }
    s += '</div>'
    $('body').append(s)
  })
}
```

Finally you need to set up some styles. These have to go in style.css. Once you have the system working, you may want to modify the styles to suit your game. If the list appears in plain text underneath the inventory, the styles are wrong; check [here](https://github.com/ThePix/QuestJS/wiki/Styling) to ensure you are using a CSS file.

```javascript
#sidepane-menu {
  position: fixed;
  top: 300px;
  left: 40px;
  z-index:50;
  padding:5px;
  width:240px;
  background-color: #f9f9f9;
  border:solid #ccc 1px;
}

.sidepane-menu-title {
  font-style:italic;
  padding:5px;
}

.sidepane-menu-option {
  background-color: #faf;
  border:solid black 1px;
  cursor: pointer;
  padding:5px;
  border: black solid 1px;
  border-radius: 4px;
  background: #e1ebf2;
  margin-top: 10px;
}
```