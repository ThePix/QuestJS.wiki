There are various output functions, falling into two categories. The `msg` function is the basic one, and will be used most often. Besides that there are various options for displaying different HTML elements. Then there are variations for different types of messages.

If you set TYPEWRITER in settings.js to `true`, text printed with `msg` and `msgHeading` will be printed with a delay of TYPEWRITER_DELAY milliseconds between each character, and TYPEWRITER_DELAY_LINE milliseconds for a new line to give a typewriter effect. Set to `false` to turn off. Other functions here are not affected (so are best not used; you may find things appear out of order), and showMenu and showDropdown may look funny.

### function msg(s, params, cssClass)

Print out the given text. The params and cssClass are optional (and cssClass is not used if the typewriter effect is active), so just as with Quest 5 you can do:

```
msg("There is a strange tree here.")
```

The "params" is a dictionary that will be passed to the text processor. In this example, the variable "char" is passed to the text processor, with the key "actor". The directive will use that to produce a noun-verb pair, together with the verb "to be", and capitalised.

```
msg("{nv:actor:be:true} here.", {actor:char})
```

If "char" is set to an object with the alias "crowd", the player will see "The crowd are here."

For more on how you can use that, see [here](https://github.com/ThePix/QuestJS/wiki/The-Text-Processor).


# Different HTML Options

Everything you see on a web page is contained in HTML elements. Different types of elements display in their own way.  These all take an optional "params" parameter, just as `msg` does. During testing, these are neither printed or saved.


### function msgList(arr, ordered, params)

Print out the given text, which should be an array of strings, as an HTML list, either ordered (i.e., each entry is numbered) or unordered (with bullet points).


### function msgTable(arr, headings, params)

Print out the given text, which should be an array of arrays of strings, as an HTML list. The second parameter is optional, if supplied it should be an array of strings to use as headings.


### function msgHeading(s, level, params) 

Print out the given text as a heading. Note that the text must have a number after it, indicating the types of heading, from 1 (highest) to 6 (lowest). This uses the standard H1 to H6 HTML headings. Quest uses H2 for the title of your game, and H4 for the room names.


### function msgDiv(arr, params, cssClass)

Print out the given text, which should be an array of strings, inside an HTML `div`. The params will be passed to the text processor. You can use the cssClass to format a group of paragraphs (which you format in the styles.css file). Perhaps the player has picked up a piece of paper; you could put the text in a fancy font, with a border around it.


### function msgFunction(f)

Runs the given function. This is only useful if you use the typewriter effect; it ensures the function is run at the correct point in time with regards to the text appearing on the screen. If this is used after using `msg` (perhaps several times, including with `heading`), the function will only fire after the text is on the screen.

In the example below, the `thunderClap` (which is presumably defined elsewhere) will run only after the preceding `msg` has finished printing out.

```
msg("You are in a a spooky house.")
msgFunction(thunderClap)
```

Though this is only useful with the typewriter effect it is safe to use otherwise, so the function will still run if you turn off the typewriter during development.


# Different contexts

These reflect the different types of messages to display. If you prefer to have a single, uniform style, you can modify styles.css.


### function failedmsg(s, params)
### function falsemsg(s, params)

Print out the given text, using the class "failed", allowing you to differentiate between a successful command and a failed command (one the parser understood but did not work because of the player's situation).

Exactly what counts as a failure is debatable, and most text adventures do not bother to differentiate; if that is your choice, just omit the "failed" class from the styles.css file.

The params is optional and will be passed to the text processor.

The functions return FAILED and `false` respectively. This allows a one liners like this, where we test the condition for a command, print a message and return a value all in one go.

```
  if (!container.container) return failedmsg(NOT_CONTAINER(char, container));
```



### function metamsg(s, params)

Print out the given text. This should be used for messages to the player about the game, rather than about the game world, for example in response to HELP. The params will be passed to the text processor.


### function errormsg(s)

Print out the given text. This should be used for error messages that indicate bug. If your game is free of bugs, the player will never see this.

Does not use the text processor (as the bug might be in the text processor itself!).


### function parsermsg(s)

Print out the given text. This should be used for messages that indicate the parser has failed to understand what the player is typing.

Does not use the text processor.


### function debugmsg(s) 

Print out the given text. This should be used for debugging messages when trying to work out why something is not working as it should, and will not be printed if DEBUG is `false`.

Does not use the text processor.

Arguably, you are better off using the built-in `console.log` command, which prints in the console (press F12 to see), as it will show objects and arrays nicely, and the line number.


