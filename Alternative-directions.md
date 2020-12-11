If you are setting your game on a ship or spaceship, you may want to use ship style directions, i.e., port and starboard.

There are two ways of doing this. You can either use the built-in library or do it yourself. The only real point in doing it yourself is to illustrate the technique.

### Use the built-in library

Add this line to settings.js

```javascript
settings.libraries.push('shipwise')
```

### Doing it yourself

There are two things you need to do to set this up. The first is to create a file with the data in it, then tell Quest to use the file.

First, then, the file. I suggest we call it "shipwise.js". The file needs to set `lang.exit_list` to an array setting the data for each compass direction. This array is used for a few things, such as the data for the buttons on the compass rose, so has quite a lot of data in there, including for the LOOK, WAIT and HELP buttons. There are also the symbols for each direction and the vector data too. Most of it must not be changed.

This is the content required:

```
"use strict"

lang.exit_list = [
  {name:'forward-port', abbrev:'FP', niceDir:"forward-port", type:'compass', key:103, x:-1 ,y:1, z:0, opp:'aft-starboard', symbol:'fa-arrow-left', rotate:45}, 
  {name:'forward', abbrev:'F', niceDir:"forward", type:'compass', key:104, x:0 ,y:1, z:0, opp:'aft', symbol:'fa-arrow-up'}, 
  {name:'forward-starboard', abbrev:'FS', niceDir:"forward-starboard", type:'compass', key:105, x:1 ,y:1, z:0, opp:'aft-port', symbol:'fa-arrow-up', rotate:45}, 
  {name:'in', abbrev:'In', alt:'enter|i', niceDir:"inside", type:'inout', opp:'out', symbol:'fa-sign-in-alt'}, 
  {name:'up', abbrev:'U', niceDir:"above", type:'vertical', key:107, x:0 ,y:0, z:1, opp:'down', symbol:'fa-arrow-up'},
  
  {name:'port', abbrev:'P', niceDir:"port", type:'compass', key:100, x:-1 ,y:0, z:0, opp:'starboard', symbol:'fa-arrow-left'}, 
  {name:'Look', abbrev:'Lk', type:'nocmd', key:101, symbol:'fa-eye'}, 
  {name:'starboard', abbrev:'S', niceDir:"starboard", type:'compass', key:102, x:1 ,y:0, z:0, opp:'port', symbol:'fa-arrow-right'}, 
  {name:'out', abbrev:'Out', alt:'exit|o', niceDir:"outside", type:'inout', opp:'in', symbol:'fa-sign-out-alt'}, 
  {name:'down', abbrev:'Dn', alt:'d', niceDir:"below", type:'vertical', key:109, x:0 ,y:0, z:-1, opp:'up', symbol:'fa-arrow-down'}, 

  {name:'aft-port', abbrev:'AF', niceDir:"aft-port", type:'compass', key:97, x:-1 ,y:-1, z:0, opp:'forward-starboard', symbol:'fa-arrow-down', rotate:45}, 
  {name:'aft', abbrev:'A', niceDir:"aft", type:'compass', key:98, x:0 ,y:-1, z:0, opp:'forward', symbol:'fa-arrow-down'}, 
  {name:'after-starboard', abbrev:'AS', niceDir:"after-starboard", type:'compass', key:99, x:1 ,y:-1, z:0, opp:'forward-port', symbol:'fa-arrow-right', rotate:45}, 
  {name:'Wait', abbrev:'Z', type:'nocmd', key:110, symbol:'&#9208;'}, 
  {name:'Help', abbrev:'?', type:'nocmd', symbol:'&#128712;'}, 
]
```

As you can see each direction is a dictionary; the important entries in each is the "name", the "abbrev" (abbreviation shown in the compass if you do not use symbols), "niceDir" (how it might be used when describing an NPC going or coming from that way) and "opp" (the name of the opposite direction).

You then need to tell Quest to use the file. It needs to be added before the usual libraries, so has a special way of doing this. In the settings.js file, add this line:

```
settings.customExits = 'shipwise'
```

Note that all your exits need to use these new directions, rather than the usual compass directions.

```
  port:new Exit('hallway'),
  aft:new Exit('cargo_bay'),
```

### Notes

You cannot swap between shipwise and compass directions within the same game. Or rather, you can, but it will take a significant amount of coding.

While the file does allow diagonal movement, I am not sure how natural "You can see a door forward-starboard" sounds. You may want to not use diagonals at all.

You might want to include some mechanism to help land-lubbers who do not know port from starboard.


