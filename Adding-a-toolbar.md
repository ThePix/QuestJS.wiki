A toolbar is a strip across the top of the page. It can be used to note the game status on the left, the current room in the middle and display buttons on the right.

To add a toolbar, just add a `settings.toolbar` entry to your settings.js file. This should be a dictionary, containing up to three components.

```
settings.toolbar = {
  content:function() { return 'Hitpoints: ' + game.player.hitpoints },
  roomdisplay: true,
  buttons:[
    { title: "About", icon: "fa-info", cmd: "about" },
    { title: "Save", icon: "fa-info", onclick: "saveGame()" },
  ],
}
```

Include a "content" attribute to have the status displayed. This should be a function that returns a string, and could be used to display score, turn count, etc. The limitation here is the space you have available.

Set "roomdisplay" to `true` to have the name of the room shown in the middle.

Give the "buttons" an array, one entry for each button you want on the toolbar. Each button needs its own dictionary, with various attributes. The "title" is the tooptip that will be displayed when the player overs over it. Icon is obviously the icon, from the "Font Awesome" set. You can either set the button to run a command as though the player typed in, using "cmd" or for full control, specific the JavaScript to run with "onclick"; in the example this calls a function which is the recommended approach. Let the function do the work.