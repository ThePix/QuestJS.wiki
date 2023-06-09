There are a lot of options available to you when you create a command - so many that it may be over-whelming at first. This page presents some of the more obscure points.


#### The PARSER command

In "dev" mode, you can use the PARSER command to see debugging information from the parser. This is useful if the parser is getting the wrong command or wrong item. You can check if it thinks your command is a match at all, and then see how it scores.

#### The parser pre-processor

You can add a pre-processor to the parser - a function that will be run when the player types a command, but before anything else happens (except parser.override). This simple example just echoes the command to the console.

```javascript
settings.parserPreprocessor = function(inputText) {
  log(inputText)
  return inputText
}
```

This could be useful if you have items with full stops (periods) in their name, as usually this will cause Quest to split the text into different commands. Let us suppose a character called Dr. Jones. The user might type LOOK AT DR. JONES. The parser will see that as two commands, LOOK AT DR and JONES. One solution would be to call him Dr Jones, but alternatively, you could strip the full stops from the input text. This example also does it for "mr." and "mrs.".

```javascript
settings.parserPreprocessor = function(inputText) {
  return inputText.replace(/dr\./g, 'dr').replace(/mr\./g, 'mr').replace(/mrs\./g, 'mrs').replace(/ms\./g, 'ms')
}
```

### Using directions

In some situations, an alternative to creating a new command is to create a new direction. For example, CLIMB is better done as a new direction as, like a direction, it is one word and moves the player. This is discussed in detail [here](https://github.com/ThePix/QuestJS/wiki/Attributes-for-exits#novel-directions).


### Matching

#### The "score" attribute

There are various ways to point the parser to a command or item, but an easy one is to give the command a "score" attribute, or the item a "parserPriority" attribute, both of which should be a number. The higher the number, the more the parser will tend to pick that one. Or set it to a negative number to discourage the parser from picking it.

#### Regular Expressions

Quest uses regular expressions to match input to commands, and then fragments of the text to match items. It is a big subject, discussed [here](https://github.com/ThePix/QuestJS/wiki/Regular-Expressions).

You can give a command multiple regular expressions, using "regexes" rather than "regex". You can put some of your alternatives in dictionaries and tell Quest to rearrange the ordering. Here is a command that will let the player do USE x TO SLICE y or USE y to SLICE x. in the latter case, the regex is flagged so the objects will be reversed. You can also flag it with "reverseNotFirst", which you would have to use if you were telling an NPC to do it. You can also use a custom function, "func", which will be passed the object list, and you can manipulate it as you see fit.

```
new Cmd('SliceCarrot', {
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
})
```

There is a concrete example of this [here](https://github.com/ThePix/QuestJS/wiki/Example-of-creating-a-new-command).

#### Anti-regexes

You can give a command an array of regular expressions that it must _not_ match.

This can be helpful if you have two similar commands. One example is with GIVE where we want to match GIVE MAN BOOTS, but not GIVE BOOTS TO MAN (which is handled by the GIVE TO command).

Another is for casting spells, where you want CAST STONESKIN and CAST STONESKIN ON ME to be handled by one command, but CAST ICE SHARD AT ORC to be handled with another. The issue is that CAST STONESKIN ON ME is going to be matched by both, and the latter will win as it matches an item. the solution is to give an antiRegex.

```javascript
new Cmd('CastSpell', {
  regexes:[
    /^(?:cast|invoke) (.+)$/,
    /^(?:cast|invoke) (.+) on (?:me|myself|self)$/,
  ],
...


new Cmd('CastSpellAt', {
  antiRegexes:[
    /^(?:cast|invoke) (.+) on (?:me|myself|self)$/,
  ],
  regex:/^(?:cast|invoke) (.+) (?:at|on) (.+)$/,
...
```

#### lang.regex

The language file, lang-en.js, contains a dictionary, lang.regex, where the regular expressions for all the built-in commands are stored. This allows other language files to use the same commands.

You can add your own entries:

```javascript
lang.regex.Attack = /^(?:attack|att) (.+)$/
lang.regex.Search = /^(?:search) (.+)$/
```

This is probably only useful for libraries that might one day get translated, but is worth including in case anyone is wondering why the built-in commands have no regex entries.



### Items

#### Count

Quest will track how often that command is used on an item - as long as the command uses the default "script". The count is only incremented if the function returns `true` (or `world.SUCCESS_NO_TURNSCRIPTS`).

The count will be added as an attribute with the standard name with "_count" added. For the EXAMINE command, the count is therefore stored in "examine_count".

Note that the attribute is only added when used, so is initially `undefined`. If the command is used, but the function returns false because it fails, the value will be zero. The attribute will be set to zero, if necessary, before the function is called, but the value is not incremented until after.

Here is an example function for "talkto". The default "talkto" for NPCs checks if the player and the NPC can talk before this is called. Let us suppose we have a rabbit. The player tries to talk to the rabbit, and count will be set to zero. However, it fails because rabbits cannot talk, so the count is not incremented. But then the player casts a spell allowing talking, and again tries to talk to the rabbit. The "talkto" function notes that that is allowed, so calls the "talk" function on the rabbit seen below. At this point count is zero, so the conversation happens. Then "talkto" returns true

```javascript
  talk:function() {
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

If you want to check if something has been examined, you can use the fact that JavaScript considers both `undefined` and zero to be `false`. In this example, the code block will be executed if the rabbit has been examined (the count is 1 or more); it will not otherwise (the count is zero or `undefined`).

```javascript
  if (w.rabbit.examine_count) {
    //...
```

#### Extended Scope

At the start of each turn, Quest will determine what is in scope - anything the player can see or reach, plus the current room. When a command is checked, Quest will use this reduced list of items to check against. Occasionally you want to look further afield. To tell Quest to do that, set "extendedScope" to `true`.

For example, the MAKE command requires the user to reference an item that does not exist yet - if the user types MAKE HAT, then presumably the hat is not present. We need to tell Quest to look outside the normal scope when searching for this object.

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

### The "matchItems" function

In a sense this function is the heart of the parser - when the player enters a command, the parser goes through every command and runs this function, allowing the command itself to decide how good a match it is to the text. The command that gives the highest score is selected. As part of the process, it will also attempt to match objects to the command (if there is a decent match; otherwise it will not bother).

This function is automatically added to all your commands, but it is just possible you will want to write your own. As an example, the GIVE command uses this to allow GIVE MAN BOOTS.

The function is passed the normalised string as a parameter, but is also passed the text the user types as a second parameter in case you ever want to use that.

Note that rather than returning a value, it sets an attribute on the command itself. This allows the command's script to access the values later.

More specifically, it creates a dictionary attribute for the command called "tmp" that will exist only for the this turn. This will hold the results of the matching process.

* objectTexts - the matched object names from the player input
* objects - the matched objects (lists of lists ready to be disambiguated)
* score - a rating of how good the match is
* error - a string to report why it failed, if it did!

The objects will be an array for each object role (so PUT HAT IN BOX is two), of arrays for each object listed (so GET HAT, TEAPOT AND GUN is three), of possible object matches (so GET HAT is four if there are four hats in the room). After disambiguation, the lowest level will be resolved into a single object, but the "matchItems" function can rely on that happening elsewhere.

The score is a rating for how well this command matches, based on the score attribute of the command itself (defaults to 10); if zero or less, this is an error.

If this does give an error, it is only reported if no command is a success, and then only if this command scored highest.

In the first place, this uses the _test function to decide if the regular expressions match. If not, it sets the score to -100 and gives up.


#### Disabling a command

You might want to do this to implement your own command. The RPG library does it to disable the generic attack command, so it will not interfere with the various attack commands it has.

```javascript
findCmd("Attack").matchItems = function() { this.tmp = {score:parser.NO_MATCH} }
```

### Other Notes

#### One-word commands

Quest has a number of one-word commands that are actually handled by one command behind the scenes. They all do nothing by default, but give a little message to the player. For the most part they are there because other games have hem, and some players expect them to be understood.

```
listen
smell/sniff
jump
sing
dance
whistle
pray
```

You can change the default response by modifying the string in `lang`. This is "no_" with the verb appended. For example:

```javascript
  lang.no_smell = "{pv:char:can't:true} smell anything here.",
```

You can have a specific effect occur in a location by giving the location an attribute with the name of the verb.

```javascript
createRoom("lounge", {
  desc:'A curious room with an old settee and a tv. There is a tatty rug on the floor.',
  smell:'There is a faint musty smell, with just a hint of polish.',
}
```

You can also give a [region](https://github.com/ThePix/QuestJS/wiki/Handling-regions) an attribute in the same way.

You can have NPCs react to these strange actions. NPC reactions are discussed [here](https://github.com/ThePix/QuestJS/wiki/NPCs:-Reactions). The important point for us is that you can check the player's "_hasJust" attribute (note the underscore), which will be set to theverb for one turn.

```javascript
    {
      name:'after dance',
      test:function() {
        return player._hasJust === 'dance'
      },
      script:function(params) {
        msg("Kyle looks at you strangely.") 
      },
    },
```

You can add your own one-word commands - though whether this is easier that creating new commands is debatable.

```javascript
const cmd = findCmd("OneWord")
cmd.regexes.push(/^(act)$/)
lang.no_act = "You do a quick scene from Hamlet because... it seems a good idea?"
```

If you are adding several, the first line only needs to be done once. You can add synonyms too.

```javascript
const cmd = findCmd("OneWord")
cmd.regexes.push(/^(act)$/)
cmd.regexes.push(/^(perform)$/)
lang.no_act = "You do a quick scene from Hamlet because... it seems a good idea?"
lang.oneWordSubsts.perform = 'act'
```

Now you can add "act" attributes to your locations, and have NPCs react as well.


#### Custom parser types

The parser is built around matching commands, and then matching items within the commands. What if you want your command to match something other than items?

Every command has an "objects" attribute; an array of dictionaries. Usually this tells Quest about what sort of objects to expect - hence the name. However, you can also use it to tell Quest to expect something else altogether, using the "special" attribute.

This example is taken from the SAY command. It says the first bit will be text (the verb; SAY, SHOUT, etc.), and the second bit is also text, what is being said.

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

Then (in code.js, perhaps), add a new attribute to `parser.specialText`. This has to have two function attributes, "error" and "exec", both of which will be sent the text and the dictionary from the "objects" array. The error function either returns `false` if it is not an error - the text is acceptable - or a message otherwise (it should not print anything itself).

The "exec" function should return whatever is to be added to the list of matched items. In the example, it is the text, but you could look up a value in a dictionary and return that. If this returns `false`, nothing gets added to the list of items.

This example is from the built-in liquids system.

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

#### `verbify`

You can use the `verbify` function to convert a command name to its attribute; this will ensure consistency.

It converts to lower case and strip out all non-alphanumeric characters.



#### Aborting a concatenated command

QuestJS allows the user to put in several commands at once, like this:

> get book, then read it.e.drop book

Sometimes it is a good idea to interrupt that. Suppose reading the book inadvertently summons a demon? It is just possible the user will want to think again. Just add this line:

```
parser.abort()
```

The user will see a message saying which commands were skipped (so you might want to consider where you put the above line; I suggest it go after the message about the ravenous demon.

I appreciate this will require some careful forethought by the author; I am not entirely convinced any author will actually think to use it, but the option is there.