Traditionally, text adventures are in the second person (_You see the house_, etc). The reason for this is that the very first game was like that, and that set the precedent. Most novels, however, are written in the third person (he sees the house), with the first person (I see the house) rather less popular. What if you want to use the third person in your game? Or first person

It is very easy, just set the pronouns attribute:

```
createItem("player", PLAYER(), {
  loc:"your_room",
  alias:'Lara',
  properName:true,
  pronouns:lang.pronouns.female,
})
```

And then modify the roomTemplate:

```
settings.roomTemplate = [
  "#{cap:{hereName}}",
  "{terse:{hereDesc}}",
  "{objectsHere:Lara can see {objects} here.}",
]
```

Everything else should just work!