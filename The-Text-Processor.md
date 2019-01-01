The text processor is very similar to Quest 5.

### Styling

You can use "i" for italic, "b" for bold, "u" for underline and "s" strike-through, like this:

```
This text has {i:a section} in italic.
```

You can also use "colour" (or "color") and "back" to set the foreground and background colour, together with a colour.

```
This text has {colour:red:some of it} in red.
```

### random

The `random` directive will show one of the following options, picked at random:
```
{random:one:two:three}
```

### img

The `img` directive can be used to include an image. This must be in the "images" folder. You can optionally include a title (as in the example below) and "alt" text (not included in the example).

```
{img:box.png:An image of a box}
```

### command/cmd

The `command` directive (or just `cmd`) will add a hyperlink; when clicked it will pass the command to the parser.

```
{cmd:get boots}
{cmd:drop hat:drop the hat}
```

### exits and objects

You can use `exits` and `objects` to get a list of available exists and a list of objects in the current room. These are useful for the room template.

### once and notonce

Text with the "once" directive will only be seen once, the first time the text is displayed. Conversely, if "notonce" is used, the text is only seen after the first time.

### show

So far so good. At this point it deviates from Quest 5.

To show an attribute, use show. You then need the object (or "player" for the currently player object), then the attribute name, all separated by colons.

```
HP={show:player:hitpoints}
```

If the attribute is a function, it should return a string, and that will be used.

### if and else

Currently the `if` directive can only handle Boolean attributes. As with show, it needs the object name (or "player"), then the attribute name, then the string to show if true, then, optionally, the string to show it false. there is also an `else` directive which works in reverse.

### param

You can send a set of parameters to the `msg` function. These can be accessed via the `param` directive. If it is given two additional bits, it will use the first to get an item, and the second for an attribute name (which should be a string). If there is just one bit, that will be used as is:

```
  msg("Here is a {param:my_item:name}.", {my_item:"coin"});
  -> Here is a coin.
  msg("Here is some {param:my_text}.", {my_text:"interesting text"});
  -> Here is some interesting text.
```


# Customising

You can add your own text processor directives using the `addTPDirective` function. This needs a name and a function. The function should take a string array as a parameter (the input text, split on colons), and return a string.

Here is an example:

```
  tp.addDirective("fancy", function(arr, params) {
    return '<span style="font-family:Montserrat">' + arr.join(":") + "</span>"; 
  });
```

Note that the parameter `arr` is joined with colons, as this is how it was broken up. You may want to use the first one to set a value, as in this example:

```
  tp.addDirective("fancy2", function(arr, params) {
    var font = arr.shift();
    return '<span style="font-family:' + font + '">' + arr.join(":") + "</span>"; 
  });
```

You can use this to do anything. It could just insert a standard piece of text, similar to a macro. as such, this is currently the way to do "eval" in the quest 5 text processor (JavaScript can handle `eval` but it is considered insecure, so I am trying to avoid it).

```
  tp.addDirective("title", function(arr, params) {
    return TITLE; 
  });
```

### params

Currently params has only:

* tpOriginalString: The original string
* tpFirstTime: Will be true the first time this string has been done.