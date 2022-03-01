Most commands are very similar, except for the verb itself, with all the work done in the item. QuestJS offers a short cut to quickly create such commands.

This is somewhat language dependant, so is in lang-en.js

Here is a simple example:

```javascript
lang.createVerb('Kick')
```

This gives you a command called "Kick" that will match, for example, KICK MACHINE, and call the "kick" attribute on the item,

Sometime you might want to include other options, these can be added as a dictionary. It you want to add synonyms, include a "words" option, a string with each variation separated by a vertical bar. If the verb has an unusual "ing" form, set the "ing" option. If the item is expected to be held, set "held" to true.

```javascript
lang.createVerb('Roll', {words:'roll up|roll'})
lang.createVerb('Shake', {ing:'Shaking', held:true})
```

It the item does not have the right attribute, Quest will give a default message; "Kicking the machine is not going to achieve anything." You can set "defmsg" to a custom string, or set it to `true` and Quest will say "The machine is not something you can do that with."


### With or Using

You can create two item commands too, using the form <verb> <item1> USING <item2> (and some variations). The options are generally the same. Note that item2 is assumed to be held - you have no option to change it.

```javascript
lang.createVerbWith("Slice", {held:true, ing:'Slicing'})
```

The command in this case will be "SliceWith" but the attribute on item1 will be "slice". This allows you to use the same attribute for both. The function will be passed a dictionary, with "with" set to the second item, if applicable.

```javascript
createItem("carrot", TAKEABLE(), {
  examine:"It's a carrot!",
  slice:function(options) {
    if (options.with === undefined) {
      if (w.knife.loc !== player.name) {
        return falsemsg("Going to need a knife to do that.")
      }
    }
    else if (options.with !== w.knife) {
      return falsemsg("You can't cut a carrot with {nm:with:the}.", {with:options.with})
    }
    // do stuff
    msg('Done.')
    return true
  },
})
```
