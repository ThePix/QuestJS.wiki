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

We could have each quest as an object in the game world, or as attributes of the player, or as attributes on the quest-giving NPC. However, I think it is better to keep large data structures outside of the game world to avoid any issues when quest saves the game. Therefore all the quests will be in an array called "quests". I am first creating a dictionary called `q`, so I can keep all the quest stuff in there. Then I set the "quests" attribute of that dictionary to my quests.

```JavaScript
const q = {}

q.quests = [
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

To make it easier to find quests by their name, I am going to add a simple function to `q`. This is in "code.js".

```JavaScript
q.find = function(name) {
  const quest = q.quests.find(el => el.name === name)
  return quest
}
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
q.widgets = {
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

    q.widgets.widgets[0].data = []
    for (const s of player.activeQuests) {
      const quest = q.find(s)
      q.widgets.widgets[0].data.push(quest)
    }
    io.dialog(q.widgets)
    return false
  }}),
```

The script first checks if any quests are active. If there are, then each active quest is added to the first widget.

At this point you should be able to go in game and test the dialog. This is important; in any big system you need to be able to break it up into units that you can test as you go along. Knowing how to do that is quite a skill, and often there seems to be a chicken-and-egg situation. The solution, as here, is often to partly do one system (often called a "stub"), then do the next, then go back and finish the first.

# Running a quest

Now we want the quests to actually do something. This is where it starts to get complicated...

A quest can consist of several steps, we can call them encounters, and encounters may not be applicable, to the heart of the system is a loop that iterates over those encounters.

Before the loop, we need to find the relevant quest and also set up a dictionary that will store the cumulative results.

After the loop, we apply the results to the player.

```JavaScript
q.run = function(options) {
    const quest = q.find(options.quest)
    const results = {stress:0, money:0, artefacts:[], success:0}
    
    for (const el of quest.encounters) {
      if (el.if && !el.if(options, results)) continue
      if (el.text) msg(el.text, options)
      if (el.script) el.script(options, results)
    }

    player.money += results.money
    player.stress += results.stress
    player['quest_outcome_' + options.quest] = results.success
    for (const s of results.artefacts) w[s].loc = player.name
}
```

We need to modify the "okayScript" with the dialog widgets to use this:

```JavaScript
  okayScript:function(options) {
    q.run(options)
  },
```

Now we need to modify our quests by giving each an array attribute called "encounters". Each element of the array has either a "text" attribute or a "script" attribute that reports what happened, and in the latter case can update the results. It can also have an "if" attribute; this step will only be used if this returns true. In the example, there are two steps to cover searching the farm, one applies at night, the other during the day.

```JavaScript
  {
    name:'inheritance',
    title:'Get inheritance from farm', 
    level:1,
    encounters:[
      {
        name:'Travel to the farm',
        text:'The journey to the farm is uneventful.',
      },
      {
        name:'Search the farm (night)',
        if:function(options, results) { return options.night },
        script:function(options, results) {
          msg('She searches the farm, and finds 10 gp, but it was too dark to see much. She found a couple of the things she was supposed to...')
          results.money += 10
          results.success = 1
        },
      },
      {
        name:'Search the farm (night)',
        if:function(options, results) { return !options.night },
        script:function(options, results) {
          msg('She searches the farm, and finds 25 gp, as well as the items he asked her to get.')
          results.money += 25
          results.success = 2
        },
      },
      {
        name:'Return',
        text:'The return journey, back to the city, is uneventful.',
      },
    ],
  },
```

# Handling NPCs

Now we need to have NPCs in the world able to give quests and react when they are done. This will be done through conversation topics, and we need three per quest. The first to give the quest, the second when the player asks about it but has not finished it, and the third when the player has completed it. After that, the quest will no longer be available as a topic.


As this will be the same functionality for every quest, we can add the text to the quest, and have the topic generated automatically from that.



