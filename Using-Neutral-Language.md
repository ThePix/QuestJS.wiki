Often when creating a text adventure you will find you do not know what you are talking about! This is often the case with a command. Let us suppose we have an ATTACK command. In the command’s script, you have an object the player wants to attack, but what is it? It could be any item in your game!

You need your command to work - and to read properly - whether the player did ATTACK ZOMBIE, ATTACK CROWD or ATTACK MARY (we are assuming the script has already decided this _is_ something you can attack). If the response is “You attack it. It looks angry.” for all three, the player will not be impressed. We need to make our response language neutral.


### Attributes

To help you, Quest has a number of attributes and functions built-in. However, you do need to set up your objects correctly. The important attributes here are "properName" and "pronouns". You need to set "properName" to true to prevent "the" or "a" being prepended to a name (eg, for Mary). The "pronouns" attribute should be set to one of:

```
lang.pronouns.thirdperson
lang.pronouns.massnoun
lang.pronouns.male
lang.pronouns.female
lang.pronouns.plural
lang.pronouns.firstperson
lang.pronouns.secondperson
```
 
This defaults to `lang.pronouns.thirdperson` for most items, to `lang.pronouns.secondperson` for the player and either `lang.pronouns.male` or `lang.pronouns.female` for NPCs, so you only actually need to do it for the exceptions.
    

### Responses

We can set the response to:

```
"You attack " + object.pronouns.subjective + "; " + object.pronouns.objective + " look angry.”
```

Now if the player attacks the crowd, she will see "You attack them; they look angry."

### Names

When you want to refer to an object’s name, use the "byname" function, which will sort out exactly what it should be called, according to the options you give it. The most important option is "article", which can be "DEFINITE", to have "the" added, or INDEFINITE, to have "a" added - but only if appropriate for the object.

To illustrate, here are three objects.

Name|teapot|shoes|Zoe
---|---|---|---
Alias|||Zoë
pronouns|thirdperson|plural|female
byname|teapot|shoes|Zoë
INDEFINITE|a teapot|some shoes|Zoë
DEFINITE|the teapot|the shoes|Zoë

So back to attacking the crowd and Mary, we can now do this:

```
"You can see " + object.byname({article:INDEFINITE}) + "."
-> You can see a crowd.
-> You can see Mary.

"You attack " + object.byname({article:DEFINITE}) + ". " + object.gender + " look angry."
-> You attack the crowd. they look angry.
-> You attack Mary. she look angry.
```

### Capitalisation

We need a capital at the start of the second sentence. We can use the `sentenceCase` function.

```
"You attack " + object.byname({article:DEFINITE}) + ". " + sentenceCase(object.gender) + " look angry."
-> You attack the crowd. They look angry.
-> You attack Mary. Sshe look angry.
```

### Conjugation

We also need to conjugate the verb so it is of the correct form. Quest has the `lang.conjugate` function for that, it takes the object that is doing the verb, followed by the verb as a string (use "be" for the verb "to be", by the way).

```
"You attack " + object.byname({article:DEFINITE}) + ". " + sentenceCase(object.gender) + " " + lang.conjugate(object, look) + " angry."
-> You attack the crowd. They look angry.
-> You attack Mary. She looks angry.
```

Because we often want to start a sentence with the object doing the verb, Quest has a `lang.pronounVerb` that will get the gender of the object, capitalise it and add the conjugated verb. Setting the third parameter to `true` capitalises the phrase for us.

```
"You attack " + object.byname({article:DEFINITE}) + ". " + lang.pronounVerb(object, "look", true) + " angry."
```

### Using Text Processor Directives

Having said all that, a better way is to use the text processor. So why did I bother writing all that? Well, the text processor uses those same constructs in the background, and I think it is easier to understand the directives if we work our way to them slowly.

Here is what it looks like:

```
"You attack {nm:object:the}. {pv:object:look:true} angry."
```

The first directive is "nm", which inserts the object's name, with the option "the". The second directive is "pv", which inserts the pronoun and verb, and requires the object, the verb (in the infinitive form). Both of these optionally take "true" as a last parameter if we want it capitalised.

More details [here](https://github.com/ThePix/QuestJS/wiki/The-Text-Processor#param); there are a lot of directives available to hopefully cover all eventualities.


### Using Text Processor Directives Again

For this to work, you need to send the text processor some parameters - it needs to know what the object is. This is done as a dictionary of name-value pairs, and can be done in the `msg` command. There is only one entry in this case, but you can have as many as you like:

```
msg("You attack {nm:object:the}. {pv:object:look:true} angry.", {object:object})
```

Sometimes it is more convenient to set up the params at the start of the command script, so it can be used in several responses. Numerous built-in commands do this:

```
const tpParams = {object:object}
msg("You attack {nm:object:the}. {pv:object:look:true} angry.", tpParams)
```
