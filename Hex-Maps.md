Quest 6 allows you to add a hex map - that is a map where each cell is a hexagon.

In my opinion, this works best for a relatively small-scale map, where each hexagon is maybe a mile across or even bigger, and you are mapping out a large wilderness area.

### Coordinate System

There are various way to draw and arrange a hex map; Quest has a specific system. Each hexagon is lying on its side, and is identified by its x and y coordinates, with x increasing as you you to the right, and rising, while y increases as you go up the map.

![hex_grid](https://user-images.githubusercontent.com/9852110/151331178-fca9c765-af30-4c58-941e-dfe14e562bc9.png)

### Setting up

By default, the map library is not included in a Quest 6 game (though the file is present). The first step, then, is to tell Quest to include this library. To do that, add this line to your settings.js file (and indeed all options that start "settings" should go in that file):

```javascript
settings.libraries.push('hex-map')
```

There are various options you can use to control the map.

```javascript
    settings.mapTextColour = 'black'
    settings.mapLabelOffset = 15
    settings.mapLabelColour = 'black'
    settings.mapHexStroke = 'grey'
    settings.mapDefaultColour = 'lightgrey'
    settings.mapSize = 5
    settings.mapXOffset1 = 12
    settings.mapXOffset2 = 25
    settings.mapYOffset = 20
```

The map size is the number of hexagons out from the centre to draw. The default then is that there will be eleven hexagons across the map. If you choose a big number, it will get trunked at the edge of the map.

The mapYOffset is the number of pixels from the centre of a hexagon to the flat side above and below it; mapXOffset1 is the number of pixels from the centre of a flat side to the end of the flat side; mapXOffset2 is the number of pixels from the centre of a hexagon to the corner on either side.

The mapDefaultColour is the default colour of a hex, while mapHexStroke is the colour of the outlines.

### Hex rooms

A hex only exists if you create a special room for it. In the image above, although the map is filled with hexes, the only ones that actually exist - that the player can get too - are the three coloured ones.

Use the `createHex` function to do that, passing it the x and y coordinates, rather than a name. Other data can be set as normal. This example also sets the colour of the hex. Note that inside `createHex` the `createRoom` function will be used; this is creating a special room, and most of what applies to a room also applies to a hex.

```javascript
createHex(4, 1, {
  desc:"The middle of the desert.",
  getCellColour:function() { return 'yellow' },
})
```

Quest will automatically create exits to adjacent hexes, if they have rooms. You can add your own too, as shown here:

```javascript
createHex(5, 1, {
  desc:"A grassy hill with a tower on it.",
  getCellColour:function() { return 'green' },
  in:new Exit('tower'),
})
```

Quest generates special names for these rooms, based on the coordinates. To ensure exits going to a hex get the name right, use the `map.coordToCellName`, as shown here. This will return the player to the correct hex.

```javascript
createRoom("tower", {
  desc:'In a tower', 
  out:new Exit(map.coordToCellName(1, -1)),
})
```

### Responding to Mouse Clicks

If the player clicks on the map, you can capture that, and have the game react as you like. This example just report which cell was clicked to the console.

```javascript
settings.mapClick = function(x, y) {
  log(x + ',' + y)
}
```