The purpose here is to show how the QuestJS system could be adapted to a turn-based strategy game. In this example, the user takes the role of a ruler of a small kingdom in a fantasy would. Each turn she can make policy decisions, and then clicks a button to advance time. A season (three months) will pass in the game world, and the game will report back anything of note that happened during that time.

The game will have no text input - the user will interact through the toolbar and the sidepane. We will keep meta-commands on the toolbar.

When developing a game it is a good idea to test it works at every step. If there is an issue, you can then be sure it is in the bit you just did. At each stage of development, you should check the game loads and looks and does as expected at that stage. It will tell you you are in the lounge until we get some way into it!


### A Basic NPC

We will have the player interact via NPCs. To change the relationship with another country, the player will interact with its diplomat. To interact with a faction, the player will interact with its representative. To interact with a government department, the player will interact with an advisor. This means we can use much of the existing QuestJS functionality. It should also make it easier to expand the game. Want to add a new faction? Just create a new NPC.

Here is one to get us going. This is our science advisor. His location is the player (called "me" by default) so the player can interact with him. He is flagged as a department, so he will get picked up by the inventory system.

```javascript
createItem("science", {
  alias:'Science',
  dept:true,
  loc:'me',
  invShow:function() { return true},
  examine:"Science is important to any nation; it can lead to more efficient agriculure, new industries and better weapons. And no good ruler wants anyone to think his kingdom is a technologcal backwater.",
})
```

We will modify this later; this is just to get us going.


### The Toolbar

See here:
https://github.com/ThePix/QuestJS/wiki/Adding-a-toolbar

The toolbar will display basic status - the population and gold - on the left, and some buttons on the right.

```javascript
settings.toolbar = [
  {content:function() { return 'Population: ' + player.population + ' / Gold: ' + player.money }},
  {title:true},
  {buttons:[
      { title: "Dark mode", icon: "fa-moon", cmd: "dark" },
      { title: "Save", icon: "fa-upload", cmd: "save game ow" },
      { title: "Load", icon: "fa-download", cmd: "load game" },
      { title: "About", icon: "fa-info-circle", cmd: "about" },
  ]},
]
```

These all call existing commands, so will just work.


### The Side pane

This will be more complicated, but using NPCs to represent aspects of the game will make it easier.

First, turn the compass off, as it is not relevant, and the text input. We will also turn off "cmdEcho" - that is displaying the commands in the output - but only when not in development mode.

```javascript
settings.compassPane = false
settings.textInput = false
settings.cmdEcho = settings.playMode === 'dev'
```

Then set up the inventories to handle the NPCs.

```javascript
settings.inventoryPane = [
  {name:'Departments', alt:'depts', test:function(o) { return o.dept && o.invShow() } },
  {name:'Factions', alt:'factions', test:function(o) { return o.faction && o.invShow() } },
  {name:'Neigbours', alt:'nations', test:function(o) { return o.nation && o.invShow() } },
]
```

The "test" functions are all the same; they return `true` if the object is of the right type and if the function "invShow" returns `true`. The latter allows us to have a faction appear later in the game, or to disappear.

Usually inventories need a "getLoc" attribute to handle oddball items (like ropes), but as our inventories are very specific, we can be sure there will be none of them, so do not need to bother.

We need a status pane to show how the player is doing. This is the basics - we can add more later:

```javascript
settings.statusPane = "Status"
settings.statusWidthLeft = 120
settings.statusWidthRight = 40
settings.status = [
  "money",
  function() { return "<td>The people are</td><td>" + player.happiness + "</td>" },
]
```

And we also need a button the user can click to advance time. This needs its own pane.

```javascript
settings.setup = function() {
  createAdditionalPane(0, "Time", 'next-turn', function() {
    let html = '<input type="button" onclick="runCmd(\'wait'')" value="Next turn" />'
    return html
  })
}
```


### Styling

I am not going to spend long on the styling, it has a lot of potential and is very subjective. I will just make that button look more impressive, as the whole game kind of revolves around it. We called the pane "next-turn", and so that is used as the selector for each bit. The furst applies to the whole pane, which is an HTML division - we want the button centred inside that.

The second section is for the button, and makes the text red, bold and italic, and gives the button round corners, and a little higher.

The third section also sets the button style, but only in the condition "hover", i.e, when the mouse is over it. It changes the colours.

```css
#next-turn {
  text-align: center;
  padding: 5px;
}

#next-turn [type="button"] {
  color:red;
  font-style: italic;
  font-weight: bold;
  border-radius: 6px;
  height:24px;
}

#next-turn [type="button"]:hover {
  background-color: yellow;
  color: black;
}
```


### The WAIT Command, Part 1

There is only one command we need to deal with - the rest will be done via verbs. It is a biggy, however.

The "next turn" button is set to run the WAIT command. What exactly happens when the user clicks that button? As a first step, we will keep it simple; all that happens is time passes. We will add a "turn" attribute to the player, set to zero. Then (in code.js):

```javascript
const SEASONS = ['winter', 'spring', 'summer', 'autumn']
const startYear = 327

findCmd('Wait').script = function() {
 
  player.turn += 1
  const season = player.turn % 4
  msg('It is ' + SEASONS[season] + ' ' + Math.floor(startYear + player.turn / 4) + '.')
  
  return world.SUCCESS
}
```

All this is doing is incrementing time, and then converting that to a date, which is displayed.


### The WAIT Command, Part 2

The next step is to develop this to actually make a game - we want the world to change, in part based on choices the player made.

We already have three types of NPCs; "dept", "faction" and "nation". We can add a fourth, "world", which could represent the weather, population growth, or anything else the game controls rather than the player. Each of these could have any number of NPCs, and each NPC can impact the world. And the state of the world can impact each NPC.

The simplest way to handle this is for each to have a "worldImpact" function. We iterate through everything in the game; if it has a "worldImpact" function, we run it. We then need to go through the list again, but this time calling the "worldResponse" function, which must not change the world status, only the NPC status.

We will also give the player an array called "output" that any of these functions can add to, and this w

The code inside our WAIT script is now:

```javascript
  player.turn += 1
  player.output = []
  const season = player.turn % 4  
  for (const key in w) {
    const o = w[key]
    if (o.worldImpact) o.worldImpact()
  }
  for (const key in w) {
    const o = w[key]
    if (o.worldResponse) o.worldResponse()
  }
  msg('It is ' + SEASONS[season] + ' ' + Math.floor(startYear + player.turn / 4) + '.')
  if (player.output) msg(player.output.join('|'))  
  
  return world.SUCCESS
```

To test that, update our NPC:

```javascript
  worldImpact:function() { 
    log('here')
    player.output.push('Science marches on!') 
  },
