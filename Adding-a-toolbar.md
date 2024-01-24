A toolbar is a strip across the top of the page. It could be used to note the game status on the left, the current room in the middle and display buttons on the right.

To add a toolbar, just add a `settings.toolbar` entry to your settings.js file. This should be an array, containing three elements, defining what will be to the left, in the middle and to the right, in that order.

```
settings.toolbar = [
  {content:function() { return 'Hitpoints: ' + player.hitpoints }},
  {room: true},
  {buttons:[
      { title: "Undo", icon: "fa-undo", cmd: "undo" },
      { title: "Dark mode", icon: "fa-moon", cmd: "dark" },
      { title: "Save", icon: "fa-upload", cmd: "save game ow" },
      { title: "Load", icon: "fa-download", cmd: "load game" },
      { title: "About", icon: "fa-info-circle", cmd: "about" },
  ]},
]
```

Each element in the list is a dictionary, which should have just one key-value pair in it.

If it has a "room" key set to true, the name of the room will be displayed.

If it has a "title" key set to true, the name of the game will be displayed.

If it has a "content" key set to a function, the function will be run and the returned string displayed. This could be used to display score, turn count, etc. The limitation here is the space you have available.

Lastly you can have a "buttons" array attribute, one entry for each button you want on the toolbar. Each button needs its own dictionary, with various attributes. The "title" is the tooltip that will be displayed when the player hovers over it. Icon is obviously the icon, from the "Font Awesome" set. You can either set the button to run a command as though the player typed in, using "cmd" or for full control, specific the JavaScript to run with "onclick". In the example above, each button uses "cmd", which is the recommended approach - let Quest do the work.