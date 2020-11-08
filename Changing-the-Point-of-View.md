In most games, the player controls a single character throughout the game, but occasionally, you might want the player to be able to control more one. Perhaps in the first part, the player plays the part of the villain, and in the second part, the hero who has to thwart him. Perhaps the player can swap between any of the four members of the the gang, and each has his or her own special abilities.

There is nothing special about an NPC the player can control - indeed, the only real issue here is that you must not use the PLAYER template because when the player swaps to another character, the old one will need the infrastructure of a proper NPC.

So now the player just looks like any other NPC, perhaps like this:

```
createItem("Buddy", NPC(false), { 
  loc:"lounge",
  money:10,
  properName:true,
  examine:'An orangutan!',
})
```

Before the game starts, however, we need to set who the player is. This needs to go after the above code and also after the code for the location the player starts in. If these are in different files, you may need to check which gets loaded first.

```
util.changePOV(w.Buddy)
```

This is the same function used to change the player character. Suppose we want to change to the character, Lara. You can use the name as a string instead of the object if you prefer.

```
util.changePOV("Lara")
```

