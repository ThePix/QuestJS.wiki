The Quest 6 map system is designed to be as easy as possible, whilst still allowing authors as much flexibility as possible.

By default, the map library is not included in a Quest 6 game (though the file is present). The first step, then, is to tell Quest to include this library. To do that, add this line to your settings.js file:

```
settings.libraries.push('map')
```

# Simple Games

For a simple game, that may be all you have to do. What counts as a simple game? As far as the map is concerned a game is simple if:

* Every location can be accessed from the room the player starts in using only the compass directions and up/down
* Every location can be laid out in a neat grid
* Every exit goes to the obvious neighbour in that direction in the grid
* Every exit has a proper returning exit

# Basic Customising

You can customise the map in various ways by setting these options in settings.js.

```
settings.mapShowNotVisited = true
settings.mapMaxRooms = 5000
settings.mapCellSize = 25
settings.mapScale = 30
settings.mapLocationColour = 'black'
settings.mapBorderColour = 'white'
settings.mapStyle = {right:'0', top:'200px', width:'300px', height:'300px', 'background-color':'#333' }
```

By default, a location is only displayed after it is visited. Setting the first of the above to true will have the whole map displayed from the start (useful when debugging!). mapMaxRooms is set to 1000 by default; if you have more rooms than that, set it to a higher number (it is just used prevent an infinite loop if something goes badly wrong). The cell size is the width and height of the squares used to represent a location in pixels, while the scale is the number of pixels from the centre of one to the centre of the next. You can also set the colour of the square and of its border.

The last is a bit more complicated as it does several settings at once, but controls the position and colour of the map itself (using CSS).






