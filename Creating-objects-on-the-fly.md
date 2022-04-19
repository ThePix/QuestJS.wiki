# Background

Secure JavaScript (i.e., JavaScript that gives the least risk to the user) cannot convert a string to a script. An obvious result is that you cannot use the `eval` function, which is in both Quest 5 and JavaScript. That is not much of a big deal most of the time. However, what is a big problem is that if you save an object during play, the only way a script canbe saved is at a string, and when that object is loaded into the game again, none of its scripts will work because they will remain as strings.

The solution to that is an entirely different approach to saving games, which is a little more restricted - you cannot have objects that change their scripts for example - but does allow an author to update her game and users to then load an old save game into the new version. This is discussed in more detail [here](https://github.com/ThePix/QuestJS/wiki/Save-Load).

However, the new save system does not allow new objects to be created.

So what are we to do if we want to create an item?

# Cloning

While you cannot create a completely new item, you can create a clone of an existing one. A shop is a great example of when this is useful. Rather than have the player buy the only bottle of milk in the shop, clone the bottle of milk, and give that to the player.

What is the difference? Well, behind the scenes a clone gets its scripts by copying them from the prototype, so there is no security risk. For authors, the difference is that you need to have a prototype set up in advance.

To clone an object, use the `cloneObject` function. This takes three parameters, the prototype, the name of the location to put the clone in and a name for the prototype. In fact the location and name are optional; if no name is given a new one is generated based on the name of the prototype (but will be unique).

```javascript
cloneObject(w.tamarind_pod_prototype, 'greenhouse_west')
```

The function returns the clone. This allows you to modify it after creation.

```javascript
const clone = cloneObject(w.tamarind_pod_prototype, 'greenhouse_west')
clone.examine = processText('The pod is {random:pale brown:brown:tan:beige}, knobbly and about {random:an inch:an inch and a half:two inches} long.')
```

Note that the text directives are handled at creation, so they are set in stone for this clone. If it was done when the text is displayed, it would change each time.

Clones are not quite exact copies; these attributes will be different:

* name: Each clone will have a unique name
* clonePrototype: Set to the prototype (if you clone a clone, this will be set to the original, not the cloned clone)
* loc: Set to the location specified when the clone was created (undefined if none was set)
* getSaveString: This attribute is used when saving the game, and is different for clones
