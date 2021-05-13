There are a lot of options available to you when you create a command - so many that it may be over-whelming at first. This page presents some of the more obscure points.

### Regular Expressions

Quest uses regular expressions to match input to commands, and then fragments of the text to match items. It is a big subject, discussed [here](https://github.com/ThePix/QuestJS/wiki/Regular-Expressions).

### Aborting a concatenated command

QuestJS allows th user to put in several commands at once, like this:

> get book, then read it.e.drop book

Sometimes it is a good idea to interrupt that. Suppose reading the book inadvertently summons a demon? It is just possible the user will want to think again. Just add this line:

```
parser.abort()
```

The user will see a message saying which commands were skipped (so you might want to consider when you put the above line; I suggest it go after the message about the ravenous demon.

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
