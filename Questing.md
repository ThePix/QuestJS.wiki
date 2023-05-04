This describes how to write a game. The game in question is rather unconventional, which allows us to see some interesting techniques.

# The Game

The game revolves around the player doing a series of quests, but it is actually the bits in between that will be important. The player will be based in a city, where she can develop relationships with various people, recruit henchmen, fence goods and so on. The quests will be handled simply by the player going out the city gate, and the user getting presented with a simple dialog, and then the results of the quest are given.

When I say "simply"...

In fact, those quests are what makes the game complicated. We need a way to handle them, something that will take account of the player circumstance, the user's choices and the idiosyncrasies of the quest.

# Settings

As the game revolves around quests that are done through a dialog, I think it makes sense to have all input done through the mouse, rather than text. Interactions will therefore be through the side panes and [conversations will be done with menus](https://github.com/ThePix/QuestJS/wiki/NPCs:-Conversations:-Dynamic-conversations). That said, I will keep the text input during development.

There will be a lot of data associated with the quests, and I am going to put that all in its own file to make stuff easier to find. I will want to process that data to automatically generate conversation topics, and the code for that will be in "code.js", so "quests.js" needs to be loaded before that.

I want to track how much money the player has, and also stress; they will be displayed in the status pane.

```JavaScript
settings.noTalkTo = false
settings.textInput = settings.playMode === 'dev'

settings.files = ["quests", "code", "data"]   

settings.status = [
  "stress",
  "money",
]
```

# Basic Quests

We need some dummy quests that we can use to test the dialog. Each needs a name that we will identify it with, a title the user will identify it by and a description.

We could have each quest as an object in the game world, or as attributes of the player, or as attributes on the quest-giving NPC. However, I think it is better to keep large data structures outside of the game world to avoid any issues when quest saves the game. Therefore all the quests will be in an array called `quests` which is just a constant.

```JavaScript
const quests = [
  {
    name:'inheritance',
    title:'Get inheritance from farm', 
    text:'Go to the badlands, search the farm, grab anything useful, get back.',
  },
  {
    name:'spider', 
    title:'Defeat the giant spider', 
    text:'The spider lives in a tower in the foothills. Must either kill it or persuade it to leave the area.',
  },
]
```

We do need to save some data on the player - anything that will change, and needs to get saved. Therefore we will have a list of active quests as an attribute. For testing, we want one (or both) to be assigned at the start, so add this to "settings.js".

```JavaScript
settings.setup = function() {
  player.activeQuests = ['inheritance']
}
```

# The Player

The player needs some custom attributes.

```JavaScript
createItem("me", PLAYER(), {
  loc:"market_square",
  synonyms:['me', 'myself'],
  examine: "Just a regular guy.",
  
  activeQuests:[],
  money:5,
  stress:0,
})
```

# The Dialog

Quest has the facility for dialogs built-in, as described [here](https://github.com/ThePix/QuestJS/wiki/user-Input#dialog-input), which makes it pretty easy (the examples on that page are from an embryonic version of this).

The `io.dialog` function requires a dictionary that includes an array of widgets. The first widget is missing the data attribute, we will be adding that later as it depends on what quests are available.

```JavaScript
const questWidgets = {
  title:'Go On A Quest!',
  widgets:[
    { type:'dropdownPlus', title:'Quest', name:'quest',},
    { type:'checkbox', title:'Scheduling', name:'night', data:'Go at night time?'},
    { type:'radio', title:'Prioritise', name:'priority', data:{compan:"Companions' well-being", magic:"Gaining magical power", money:"Accumulating money"}},
    { type:'radio', title:'Strategy', name:'strategy', data:{assault:"All-out assault", stealth:"Stealth (where possible)", negotiation:"Negotiation (where possible)", tactical:'Tacital', mind:'Use mind tricks'}, checked:0},
  ],
  okayScript:function(options) {
    log(options)
  },
  cancelScript:function() {
    msg('She considers starting a quest, but decides she is not quite ready yet.')
  },
}
```

The "okayScript" does nothing yet, but later will be handling the running of the chosen quest.


The script goes on the city gate exit.

```JavaScript
  north:new Exit('_', {use:function() {
    if (player.activeQuests.length === 0) return falsemsg("She has no reason to leave the city at the moment.")

    questWidgets.widgets[0].data = []
    for (const s of player.activeQuests) {
      const q = quests.find(el => el.name === s)
      questWidgets.widgets[0].data.push(q)
    }
    io.dialog(questWidgets)
    return false
  }}),
```

The script first checks if any quests are active. If there are, then each active quest is added to the first widget.

At this point you should be able to go in game and test the dialog. This is important; in any big system you need to be able to break it up into units that you can test as you go along. Knowing how to do that is quite a skill, and often there seems to be a chicken-and-egg situation. The solution, as here, is often to partly do one system (often called a "stub"), then do the next, then go back and finish the first.

