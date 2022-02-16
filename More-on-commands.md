There are a lot of options available to you when you create a command - so many that it may be over-whelming at first. This page presents some of the more obscure points.

### Regular Expressions

Quest uses regular expressions to match input to commands, and then fragments of the text to match items. It is a big subject, discussed [here](https://github.com/ThePix/QuestJS/wiki/Regular-Expressions).

You can give a command multiple regular expressions, using "regexes" rather than "regex". You can put some of your alternatives in dictionaries and tell Quest to rearrange the ordering. Here is a command that will let the player do USE x TO SLICE y or USE y to SLICE x. in the latter case, the regex is flagged so the objects will be reversed. You can also use a custom function, "func", which will be passed the object list, and you can manipulate it as you see fit.

```
commands.unshift(new Cmd('SliceCarrot', {
  rules:[cmdRules.isHeld],
  regexes:[
    /^use (.+) to slice (.+)$/,
    /^use (.+) slice (.+)$/,
    { regex:/slice (.+) with (.+)/, mod:{reverse:true}},
  ],
  objects:[
    {scope:parser.isPresent},
    {scope:parser.isPresent},
  ],
  script:function(objects) {
    msg("You slice {nm:ob1:the} with {nm:ob2:the}.", {ob1:objects[1][0], ob2:objects[0][0]})
    // ...
  },
}))
```


### Aborting a concatenated command

QuestJS allows th user to put in several commands at once, like this:

> get book, then read it.e.drop book

Sometimes it is a good idea to interrupt that. Suppose reading the book inadvertently summons a demon? It is just possible the user will want to think again. Just add this line:

```
parser.abort()
```

The user will see a message saying which commands were skipped (so you might want to consider when you put the above line; I suggest it go after the message about the ravenous demon.

### Allowing for multiple items in a command

If the player does GET ALL, the response for each individual pick up needs to make clear what item is being processed. There are broadly two approaches; either given a long phrase that must it clear, such as "You pick up the book." or prefix a short phrase, such as "Book: Taken." Quest 6 tends to do the former, while Quest 5 generally the latter.

If you want to use the latter, then the `multi` text processor directive should be used. This will automatically insert the alias of the item when needed. Here is an example:

```
lang.take_successful = "{multi}Taken."
```


### Custom parser types

The parser is built around matching commands, and then matching items within the commands. What if you want your command to match something other than items?

Every command has an "objects" attribute; an array of dictionaries. Usually this tells Quest about what sort of objects to expect - hence the name. However, you can also use it to tell Quest to expect something else altogether, using the "special" attribute.

This example is taken from the SAY command. It says the first bit will be text (the very, SAY, SHOUT, etc.), and the second bit is also text, what is being said.

```javascript
    objects:[
      {special:'text'},
      {special:'text'},
    ]
```

You can add your own types. Let us say you want to add adverbs. This is not necessarily the best way to do it and it is debatable if it is a good idea at all, but it does illustrate the technique.

First we will add some adverbs using an attribute on settings:

```javascript
settings.adverbs = ['quickly', 'carefully', 'slowly', 'casually']
```

Then (in code.js, perhaps), add a new attribute to `parser.specialText`. This has to have two function attributes, "error" and "exec", both of which will be sent the text and the dictionary from the "objects" array. The error function either returns `false` if it is not an error - the text is acceptable - or a message otherwise.

The "exec" function should return whatever is to be added to the list if matched items. In the example, it is the text, but you could look up a value in a dictionary and return that. If this returns `false`, nothing gets added to the list of items.

```javascript
parser.specialText.adverb = {
  error:function(text) {
    if (settings.fluids.includes(text)) return false
    return processText(lang.not_a_fluid_here, {text:text})
  },
  exec:function(text) {
    return text
  },
}
```


### Count

Quest will track how often that command is used on an item - as long as the command uses the default "script". The count is only incremented if the function returns `true` (or `world.SUCCESS_NO_TURNSCRIPTS`).

The count will be added as an attribute with the standard name with "_count" added. For the EXAMINE command, the count is stored in "examine_count".

Note that the attribute is only added when used, so is initially `undefined`. If the command is used, but the function returns false because it fails, the value will be zero. The attribute will be set to zero, if necessary, before the function is called, but the value is not incremented until after.

Here is an example function for "talkto". The default "talkto" for NPCs checks if the player and the NPC can talk before this is called. Let us suppose we have a rabbit. The player tries to talk to the rabbit, and count will be set to zero. However, it fails because rabbits cannot talk, so the count is not incremented. But then the player casts a spell allowing talking, and again tries to talk to the rabbit. The "talkto" function notes that that is allowed, so calls the "talk" function on the rabbit seen below. At this point count is zero, so the conversation happens. Then "talkto" returns true

```javascript
  talk:function() {
    log(this.talkto_count)
    switch (this.talkto_count) {
      case 0 : 
        msg("You say 'Hello,' to the rabbit, 'how is it going?'");
        msg("The rabbit looks at you. 'Need carrots.' It looks plaintively at it round tummy. 'Fading away bunny!");
        break;
      default: msg("You wonder what you can talk to the rabbit about."); break;
    }
    return true
  },  
```

If you want to check if something has been examined, you can use the fact that JavaScript considers both `undefined` and zero to be `false`. In this example, the code block will be executed if the rabbit has been examined (the count is 1 or more); it will not otherwise (the count is zero or undefined).

```javascript
  if (w.rabbit.examine_count) {
    //...
```

### Extended Scope

At the start of each turn, Quest will determine what is in scope - anything the player can see or reach. When a command is checked, Quest will use this reduced list of items to check against. Occasionally you want to look further a field. To tell Quest to do that, set "extendedScope" to `true`.

The MAKE command requires the user to reference an item that does not exist yet. If the user types MAKE HAT, then presumably the hat is not present. We need to tell Quest to look outside the normal scope when searching for this object.

```javascript
  new Cmd('Make', {
    objects:[
      {scope:parser.isUnconstructed, extendedScope:true},
    ],
    script:function(objects) {
      const obj = objects[0][0]
      return obj.build({char:player, item:obj}) ? world.SUCCESS : world.FAILED
    },
  }),
```


### `verbify`

You can use the `verbify` function to convert a command name to its attribute; this will ensure consistency.

It converts to lower case and strip out all non-alphanumeric characters.