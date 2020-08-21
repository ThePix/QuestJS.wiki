The Cloak of Darkness is a specification for an adventure game that has been created in numerous systems, with the purpose of giving prospective authors some idea of what is involved in each system.

IFWiki says of it:

_This adventure is a tiny adventure designed to be easy to port to a given Authoring system. It is, if you will, the interactive fiction equivalent of “Hello, world!”_

There are three versions written for Quest. For Quest 3.5, see [here](http://www.firthworks.com/roger/cloak/quest/index.html) (source code [here](http://www.firthworks.com/roger/cloak/quest/source.html)); this was written in October 2003 and if you look at the source code you will see it is very different to the version of Quest that we know today.

A version for Quest 5 can be found [here](http://docs.textadventures.co.uk/quest/cloak_of_darkness.html), and I will be freely coping from that here (I wrote it, so I am allowed to!).

The Quest 6 version can be found [here](http://textadventures.co.uk/games/view/y02ja5kbyuccmbcelrooza/cloak-of-darkness).


# The Specification

The specification can be found [here](http://www.firthworks.com/roger/cloak/index.html), but for convenience I will repeat it in full:

* The Foyer of the Opera House is where the game begins. This empty room has doors to the south and west, also an unusable exit to the north. There is nobody else around.
* The Bar lies south of the Foyer, and is initially unlit. Trying to do anything other than return northwards results in a warning message about disturbing things in the dark.
* On the wall of the Cloakroom, to the west of the Foyer, is fixed a small brass hook.
* Taking an inventory of possessions reveals that the player is wearing a black velvet cloak which, upon examination, is found to be light-absorbent. The player can drop the cloak on the floor of the Cloakroom or, better, put it on the hook.
* Returning to the Bar without the cloak reveals that the room is now lit. A message is scratched in the sawdust on the floor.
* The message reads either “You have won” or “You have lost”, depending on how much it was disturbed by the player while the room was dark.
* The act of reading the message ends the game.

As you can see, there is really not much to it! And in fact, it is really a bit vague in parts; in my opinion it would be better if it stated exactly what should happen - even going so far as giving a handful of walk-throughs with the expected responses. The Quest 5 documentation discusses where it is less clear; I am adopting the same understanding here as there.

So how would one go about creating that in Quest 6?


# The settings.js file

We will start in the settings file. Here it is:

```
"use strict";

// About your game
settings.title = "Cloak of Darkness";
settings.author = "The Pixie"
settings.version = "0.1";
settings.thanks = [];

settings.panes = 'None'

settings.roomTemplate = [
  "{hereDesc}",
  "{objectsHere:You can see {objects} here.}",
]

```
The first line just says e want to use a safer version of JavaScript. Then some meta-data is set. The side panes are turned off, and then the template for the room descriptions is specified (I have chosen not to list exits).

You cannot do much at all in the settings.js file except set the settings as the game world does not exist yet and libraries have not been loaded.


# The data.js file - top

The first thing to do in data.js is set up a few things we will use later (in fact it does not matter what order things appear in this file; this is just how I have chosen to arrange them).

```
// Returns true if the cloak is present, false otherwise.
const cloakHere = function() {
  // is it held?
  if (w.cloak.isAtLoc('me')) return true        
  // is it in the same room
  if (w.cloak.isHere()) return true
  // is it on the hook and the player in that room
  if (w.cloak.isAtLoc('hook') && game.player.isAtLoc('cloakroom')) return true
  // otherwise...
  return false
}

tp.addDirective("cloakHere", function(arr, params) {
  // if the cloak is here, show the first optin, otherwise the second
  return cloakHere() ? arr[0] : arr[1]
});

lang.no_smell = function(char) {
  return "It smells slightly musty.";
}

lang.no_listen = function(char) {
  return "It is quiet as the grave...";
}

findCmd('MetaCredits').script = function() {
  metamsg('This game was created by The Pixie, following the Cloak of Darkness specification by Roger Firth. Thanks to KV for beta-testing.')
}

findCmd('MetaHelp').script = function() {
  metamsg('Just type stuff at the prompt!')
}
```

There are six sections to this. The first creates a new function that we can use later and the second section uses that function in a custom text processor directive. The third and fourth replace default responses in the `lang` object. The last two replace the default scripts for the ABOUT and HELP commands.


# The data.js file - player

The player object is pretty much the default, except the location has been changed. We also have the cloak object, a WEARABLE, set to be already worn.

    createItem("me", PLAYER(), {
      loc:"lobby",
      regex:/^(me|myself|player)$/,
      examine: "Just a regular guy.",
    })

    createItem('cloak', WEARABLE(), {
      examine:'The cloak is black... Very black... So black it seems to absorb light.',
      worn:true,
      loc:'me'
    })


# The data.js file - lobby

The lobby is the first room, and the introductory text is here as the "beforeFirstEnter" attribute (I could have done that in settings.intro, but I prefer to keep story text out of that file). The exit north is notable because you cannot go that way - the "use" attribute prints a message and returns `false`. There is also an "onSmell" attribute that will be used if the player does SMELL.

    createRoom("lobby", {
      desc:"There is something oppressive about the {cloakHere:dark:dingy} {once:room}{notOnce:foyer}; a presence in the air that almost suffocates you. It's former glory has all but faded, the walls still sport old posters from productions that ended over twenty years ago. Paint is peeling, dust is everywhere and it smells decidedly musty. You can see doors to the north, west and south.",
      beforeFirstEnter:function() {
        msg ("You hurry through the night, keen to get out of the rain. Ahead, you can see the old opera house, a brightly lit beacon of safety.")
        msg ("Moments later you are pushing though the doors into a foyer. Now that you are here it does not seem so bright. The door closes behind you with an ominous finality...")
        msg ("")
      },
      north:new Exit('lobby', { use:function() {
        msg('You try the doors out of the opera house, but they are locked. {once:{i:How did that happen?} you wonder.}')
        return false
      }}),
      west:new Exit('cloakroom'),
      south:new Exit('bar'),
      onSmell:'It smells of damp and neglect in here.',
    })

    createItem('posters', {
      examine:'The posters are ripped and peeling off the wall.',
      scenery:true,
      plural:true,
      loc:'lobby'
    })

The posters object is scenery and otherwise very simple.


# The data.js file - cloakroom

The cloakroom is only complicated in its "desc" attribute which returns a string that depends on the state of the room. The hook is also pretty simple other than the "examine" attribute.

    createRoom("cloakroom", {
      desc:function() {
        let s = "The cloakroom is {cloakHere:dimly:brightly} lit, and is little more than a cupboard. "
        if (w.cloak.isAtLoc('hook')) {
          s = s + "Your cloak is hung from the only hook."
        }
        else if (w.cloak.isAtLoc(this)) {
          s = s + "There is a single hook, which apparently was not good enough for you, to judge from the cloak on the floor."
        }
        else {
          s = s + "There is a single hook, which strikes you as strange for a cloakroom."
        }
        return s + " The only way out is back to the east. "
      },
      east:new Exit('lobby'),
    })

    createItem('hook', SURFACE(), {
      regex:/^peg$/,
      hookable:true,
      examine:function() {
        if (w.cloak.isAtLoc('hook')) {
          msg("An ornate brass hook, with a cloak hanging from it.")
        }
        else {
          msg("An ornate brass hook, ideal for hanging cloaks on.")
        }
      },
      loc:'cloakroom'
    })


# The data.js file - bar

The bar is a bit more complicated. Note that the message has a turnscript attached and is used to track the win or lose status.

    createRoom("bar", {
      desc:function() {
        if (cloakHere()) {
          return "It is too dark to see anything except the door to the north."
        }
        else {
          return "The bar is dark, and somehow brooding. It is also thick with dust. So much so that someone has scrawled a message in the dust on the floor. The only exit is north."
        }
      },
      beforeEnter:function() {
        w.message.visible = !cloakHere()
      },
      onExit:function() {
        w.message.count = 0
      },
      north:new Exit('lobby'),
      onSmell:'There is a musty smell, but behind that, something else, something that reminds you of the zoo, perhaps?',
      onListen:'Is there something moving?',
    })

    createItem('message', {
      regex:/writing|note/,
      count:0,
      disturbed:0,
      scenery:true,
      loc:'bar',
      examine:function() {
        if (this.disturbed < 3) {
          msg ("The message in the dust says 'You have won!'")
        }
        else {
          msg ("The message in the dust says 'You have lost!'")
        }
        this.finished = true
        $('#input').hide()
      },
      read:function() { this.examine() },
      eventPeriod:1,
      eventIsActive:function() { return game.player.isAtLoc('bar') && !this.finished },
      eventScript:function() { 
        this.count++
        if (this.count > 1) {
          if (this.disturbed === 0) {
            msg ("You think it might be a bad idea to disturb things in the dark.")
          }
          else {
            if (!game.player.suppress_background_sounds) {
              msg ("You can hear {random:scratching:something moving in the dark:rasping breathing}.")
            }
          }
          this.disturbed++
        }
      },
    })



# The data.js file - ubiquitous item

Some players will try to examine the walls. We do not want Quest to say there are no walls, so we will implement them. Each has a special "isAtLoc" function that will return `true` if the location is a room and it is the parser wanting to know (i.e., `situation === world.PARSER`; this means there is no need to set them all to be scenery). Add any synonyms you can think of - “carpet” for example. 

    createItem('walls', {
      examine:function() {
        if (cloakHere() && game.player.isAtLoc('bar')) {
          msg("It is too dark to see the walls.")
        }
        else {
          msg("The walls are covered in a faded red and gold wallpaper, that is showing signs of damp.")
        }    
      },
      isAtLoc:function(loc, situation) {
        if (typeof loc !== "string") loc = loc.name
        return w[loc].room && situation === world.PARSER; 
      },
    })

    createItem('ceiling', {
      examine:function() {
        if (cloakHere() && game.player.isAtLoc('bar')) {
          msg("It is too dark to see the ceiling.")
        }
        else {
          msg("The ceiling is - or was - white. Now it is a dirty grey.")
        }    
      },
      isAtLoc:function(loc, situation) {
        if (typeof loc !== "string") loc = loc.name
        return w[loc].room && situation === world.PARSER; 
      },
    })

    createItem('floor', {
      regex:/^carpet$/,
      examine:function() {
        if (cloakHere() && game.player.isAtLoc('bar')) {
          msg("It is too dark to see the floor.")
        }
        else {
          msg("A red carpet covers the floor, worn almost though in places.")
        }    
      },
      isAtLoc:function(loc, situation) {
        if (typeof loc !== "string") loc = loc.name
        return w[loc].room && situation === world.PARSER; 
      },
    })



# The data.js file - commands

There is one new command - HANG UP.

    commands.push(new Cmd('HangUp', {
      regex:/^(hang up|hang) (.+)$/,
      objects:[
        {ignore:true},
        {scope:parser.isHeld},
      ],
      script:function(objects) {
        if (!objects[0][0].isAtLoc(game.player)) {
          return failedmsg ("You're not carrying {sb:obj}.", {obj:objects[0][0]})
        }
        else if (objects[0][0].worn) {
          return failedmsg ("Not while you're wearing {sb:obj}!", {obj:objects[0][0]})
        }
        else if (!game.player.isAtLoc('cloakroom')) {
          return failedmsg ("Hang {sb:obj} where, exactly?", {obj:objects[0][0]})
        }
        else {
          objects[0][0].moveToFrom('hook')
          msg ("You hang {nm:obj:the} on the hook.", {obj:objects[0][0]})
          return world.SUCCESS
        }
      }  
    }))

There are three attributes to note here. The first is "regex"; this is a regular expression that Quest needs to match against the player's input for the command to be used. The second is "objects", an array that tells Quest how to handle each capture group in the regular expression - in this case ignore the first, and treat the second as an object, looking first for something the player is holding. It is worth noting that this allows Quest 6 to make educated guesses about what the player is talking about (suppose you are in a room with a box and a guy called Bobby who has a ball, Quest 6 will understand TELL B TO PUT B IN B to mean that Bobby should put the ball in the box).

The script checks for various situations where it would fail. If it gets to the end, the object is put on the hook.

More details on commands can be found [here](https://github.com/ThePix/QuestJS/wiki/Creating-Commands)


# The styles.css file

This is where the style of the page is set - what font to use, the colours, etc. Here is the file contents:

```
@import url('https://fonts.googleapis.com/css2?family=Lora:ital,wght@1,500&display=swap');

body {
  color: #bbb;
  background-color:#333;
  font-family: 'Lora', serif;
  margin: 0;
  height: calc(100vh);
}

#main {
  border-left: #bbb solid 1px;
  padding-left: 20px;
  border-right: #bbb solid 1px;
  padding-right: 20px;
}

#textbox {
  color: #bbb;
  background-color:#333;
  font-family: 'Lora', serif;
  font-size: 12pt;
}

.inputtext {
  color: #888;
}
```

The first line says that the browser is to download a font to be used on the page. There are then four sections that each start with an identifier (the first starts with "body"), followed by a set of attributes in curly braces. Each of these sets the style for a specific element (and elements that are contained by it).

More on this can be found [here](The-UI).