In this approach to mapping, you create a map in your preferred drawing package, and Quest will display it on the page, with a marker indicating the player position, and controls allowing the player to zoom and scroll.

![quest-alt-map](https://user-images.githubusercontent.com/9852110/97443927-7e648a00-1923-11eb-9501-43618f039fc7.png)

### The Map Image

The first thing you need is the image.

You have a number of options; I recommend [GIMP](https://www.gimp.org/) if you want a pixel editor or [Inkscape](https://inkscape.org/) for vector graphics, as both have a lot of features and both are free; they are both available on Windows, macOS and Linux. Alternatively, draw it on paper, and scan it into your computer. The file should be a format browsers will all handle, so PNG, JPG/JPEG or SVG are best.

I suggest a lot of space around your map, as the player will sometimes be visiting the outer lying locations. You might want to divide the image into thirds, both horizontally and vertically, and do all your drawing in the central block. I would recommend making your image at least 1000 pixels on each side.

You might want to get a fancy background, like the ancient paper in the image above. Make sure the image is royalty free and has no watermarks, and is of a high enough resolution. Have the background on one layer, and draw on another layer, so you can erase mistakes. For the above, I used a GIMP paintbrush that varied the pen and dark brown rather than black to make it more like it was hand-drawn.

### Settings

You need to tell Quest to import the library file.

```javascript
settings.libraries.push('image-map')
```

There are then a number of settings. The most import is the "mapImages" attribute. This is an array of dictionaries, with each element of the array corresponding to a map image. In this example, two map images are used. Each needs a filename (with path and extension), the width and height of the image in pixels, and the name.

```javascript
settings.mapImages = [
  {
    name:'Halmuth',
    file:'game-alt-map/halmuth.png',
    width:1000,
    height:1000,
  },
  {
    name:'Small scale',
    file:'game-alt-map/country.png',
    width:1000,
    height:1000,
  },
]
```

These are optional settings to customise it:

```javascript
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

The first determines how fast the map scrolls. The next two determine how the map itself and the scroll arrows are displayed, while the last is used to draw the marker.

### Locations

Having done that, the locations are very easy - you just need to set their x and y values. Note that the coordinates start in the top left corner of the map.

```javascript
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

If a location has no coordinates, Quest will assume they are the same as the previous room. You MUST set the coordinates for the starting location.

You can also set the "mapRegion" attribute if this is the first location on a different map. This should be the name you gave the map in `settings.mapImages`. If you do not set this for the starting location, Quest will use the first one in the list.

### Flagging a location

You can flag points on the map to let the player know it is somewhere to go. For example, if the player is given a quest to get the Eye of Dathmir, you could flag on the map of the land what city she needs to go to, and then on the city map flag which building to search.

These locations are set in an array called `settings.mapPointsOfInterest`. If the point is not on the first map, you need to set the mapRegion. You also need to set the coordinates, the fill colour and, of course, the text.

```javascript
settings.mapPointsOfInterest = [
  {mapX:620, mapY:470, fill:'red', text:'Eye of Dathmi'},
  {mapX:140, mapY:830, mapRegion:'Small scale', fill:'red', text:'Eye of Dathmi'},
]
```

That will be here for the entire game. You might want it only to appear once the player has been asked to get the thing, and to disappear once she has it. This can be done by adding an "isActive" attribute, a function that returns `true` only when the marker should appear. Remember that only objects in the world are saved, so the quest state has to be stored on such an object; in this example on the eye itself.

```javascript
settings.mapPointsOfInterest = [
  {
    mapX:620, mapY:470, fill:'red',
    text:'Eye of Dathmi',
    isActive:function() { return w.eye_of_dathmir.questActive },
  },
  {
    mapX:140, mapY:830, mapRegion:'Small scale', fill:'red',
    text:'Eye of Dathmi',
    isActive:function() { return w.eye_of_dathmir.questActive },
  },
]
```


