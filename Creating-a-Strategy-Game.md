The purpose here is to show how the QuestJS system could be adapted to a turn-based strategy game. In this example, the user takes the role of a ruler of a small kingdom in a fantasy would. Each turn she can make policy decisions, and then click a button to advance time. A season (three months) will pass in the game world, and the game will report back anything of note that happened during that time.

The game will have no text input - the user will interact through the toolbar and the sidepane. We will keep meta-commands on the toolbar.

This is not a very efficient way to create such a game; button clicks will generate text commands that will then get parsed. But it will be fast enough. Any delay will be while calculating what happens each season, and will be as fast as any other system using JavaScript in the browser.

When developing a game it is a good idea to test it works at every step. If there is an issue, you can then be sure it is in the bit you just did. At each stage of development, you should check the game loads and looks and does as expected at that stage. It will tell you you are in the lounge until we get some way into it!


### The nation

In the data.js file, we need a couple of objects to get us going. We will expand on these later, but creating simple versions will help while setting up. The first represents the player's nation, and will be used to store any value that can change.

```javascript
createItem("home", {
  turn:0,
  population:100,
  food:100,
  tech:1,
  money:100,
  happiness:'contented',
})

const home = w.home
```

We will refer to this in code a lot, so we assign it to its own global variable in the last line.

### A Basic NPC

We will have the player interact via NPCs. To change the relationship with another country, the player will interact with its diplomat. To interact with a faction, the player will interact with its representative. To interact with a government department, the player will interact with an advisor. This means we can use much of the existing QuestJS functionality. It should also make it easier to expand the game - want to add a new faction? Just create a new NPC.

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

# The User Interface

### Basic settings

With this two objects created, we will modify settings.js, mostly to modify the user interface (UI). These first few a very simple.

```javascript
settings.compassPane = false
settings.textInput = false
settings.cmdEcho = settings.playMode === 'dev'
settings.suppressTitle = true
settings.roomTemplate = []

settings.seasons = ['winter', 'spring', 'summer', 'autumn']
settings.startYear = 327
```

First, turn the compass off, as it is not relevant, and also the text input. We will also turn off "cmdEcho" - that is displaying the commands in the output - but only when not in development mode. We also turn off the title appearing in the output. The roomTemplate is what is shown when the player enters a room, so just set that to an empty array so Quest does not say we are in a messy lounge.

The last two settings create some constants we can use later...


```javascript
settings.roomTemplate = [
  "{hereDesc}",
]
```

### The Toolbar

The toolbar will display the date on the left, and some buttons on the right.

```javascript
settings.toolbar = [
  {content:function() { return 'It is ' + settings.seasons[home.turn % 4] + ', ' + Math.floor(settings.startYear + home.turn / 4)  }},
  {title:true},
  {buttons:[
      { title: "Dark mode", icon: "fa-moon", cmd: "dark" },
      { title: "Save", icon: "fa-upload", cmd: "save game ow" },
      { title: "Load", icon: "fa-download", cmd: "load game" },
      { title: "About", icon: "fa-info-circle", cmd: "about" },
  ]},
]
```
These all call existing commands, so will just work. More on the toolbar [here](https://github.com/ThePix/QuestJS/wiki/Adding-a-toolbar).


### Inventories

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

### Status

We need a status pane to show how the player is doing. This is the basics - we can add more later:

```javascript
settings.statusPane = "Status"
settings.statusWidthLeft = 120
settings.statusWidthRight = 40
settings.status = [
  function() { return "<td>Population</td><td>" + home.population + "</td>" },
  function() { return "<td>Treasury</td><td>" + home.money + "</td>" },
  function() { return "<td>Food</td><td>" + home.food + "</td>" },
  function() { return "<td>Attitude</td><td>" + home.happiness + "</td>" },
]
```

### Next turn button

And we also need a button the user can click to advance time. This needs its own pane.

```javascript
settings.setup = function() {
  createAdditionalPane(0, "Time", 'next-turn', function() {
    let html = '<input type="button" onclick="runCmd(\'wait'')" value="Next turn" />'
    return html
  })

  msg("Welcome...")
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

# Game play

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
