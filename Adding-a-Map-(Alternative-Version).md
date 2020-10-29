Quest 6 has two options built-in if you want to add a map to your game. The standard version is described [here](https://github.com/ThePix/QuestJS/wiki/Adding-A-Map); each location is draw as a shape (be default a square), with lines indicating how they link together. If is functional, but may not be that aesthetic - it does not look like a real map.

The "alt-map" is a very different approach. You create a map in your preferred drawing package, and Quest will display it on the page, with a marker indicating the player position, and controls allowing the player to zoom and scroll.

If you have a "simple" game (as defined on the other page), the other version is the easiest. However, as your game gets more complicated that system will get more and more complex. This system requires some initial effort to set up, but thereafter is probably simpler.

![quest-alt-map](https://user-images.githubusercontent.com/9852110/97443927-7e648a00-1923-11eb-9501-43618f039fc7.png)

You have a number of options with regards to your map image. I recommend GIMP if you want a pixel editor or Inkscape for vector graphics, as both have a lot of features and both are free. Alternatively, draw it on paper, and scan it into your computer. The file should be a format browsers will all handle, so PNG, JPG/JPEG or SVG are best.

### Settings

As with map, you need to tell Quest to import the library file.

```javascript
settings.libraries.push('alt-map')
```

There are then a numberof settings, most of which are required.

```javascript
settings.mapImage = 'game-alt-map/map.png'
settings.mapImageWidth = 1000
settings.mapImageHeight = 1000
settings.mapScrollSpeed = 1
settings.mapStyle = {
  right:'0',
  top:'200px',
  width:'400px',
  height:'400px',
  'background-color':'#ddd', 
  border:'3px black solid',
}
settings.mapArrowsStyle = {
  fill:'#ffff00', 
  stroke:'#000000', 
  'stroke-width':'0.264583px',
  'stroke-linecap':'butt',
  'stroke-linejoin':'miter', 
  'stroke-opacity':0.5, 
  opacity:0.5
}
settings.mapMarker = function(loc) {
  return map.polygon(loc, [
    [0,0], [-5,-25], [-7, -20], [-18, -45], [-20, -40], [-25, -42], [-10, -18], [-15, -20]
  ], 'stroke:none;fill:black;pointer-events:none;opacity:0.5')
}

```

The first three tell Quest about your image. The fourth determines how fast the map scrolls. The next two determine how the map and the scroll arrows are displayed, while the last is used to draw the marker.

### Locations

Having done that, the locations are very easy - you just need to set their x and y values. Note that the coordinates start in the top left corner of the map.

```
createRoom("street_of_the_gods", {
  desc:"The street is boring, the author really needs to put stuff in it.",
  west:new Exit('museum_of_curios'),
  mapX:400,
  mapY:450,
})

createRoom("museum_of_curios", {
  desc:"The museum is boring, the author really needs to put stuff in it.",
  east:new Exit('street_of_the_gods'),
  up:new Exit('museum_of_curios_upstairs'),
  mapX:300,
  mapY:480,
})

createRoom("museum_of_curios_upstairs", {
  desc:"The upper level of the museum is boring, the author really needs to put stuff in it.",
  down:new Exit('museum_of_curios'),
})
```
If a location has no coordinates, Quest will assume they are the same as the previous room. You do need to set the coordinates for the starting location.

### Flagging a location

To do...
