Because of issue with how games are saved, you cannot create NPCs or other items during game play; instead you need to clone existing ones. The best way to do this is to create a set of prototypes, and a function to clone the prototype at a given location.

Here is an example for a zombie and a knife. You could set up any number of prototypes, all using the same "spawn" function. Note the "mutate" function that is called when the monster is spawned. This could give them different attacks, hits, treasure drops, etc. As it has "options" passed to it, you could have this change depending on the situation - for example, in a hospital a large proportion of the zombies might be in scrubs, nurses uniforms, etc. You might want to change the alias too, if there will be several zombies at one location.

```javascript
createItem("zombie_prototype", RPG_CORPOREAL_UNDEAD(), {
  alias:'zombie',
  damage:"2d4",
  health:20,
  signalGroups:['zombies'],
  ex:"A shambling corpse.",
  mutate:function(options) {
    this.ex = processText(random.fromArray([
      "A very decayed shambling corpse, wearing the remains of a {random:Dead Pixies:Metallica:Sugababes} tee-shirt.",
      "A shambling corpse, missing an {random:eye:ear:arm}.",
    ]))
  },
})

createItem("knife_prototype", WEAPON("d4+2"), {
  offensiveBonus:1,
})

function spawn(name, loc, options = {}) {
  if (!loc) loc = player.loc
  const proto = w[name + '_prototype']
  if (!proto) return errormsg("Failed to find a prototype for " + name)
  const o = cloneObject(proto, loc)
  if (o.mutate) o.mutate(options)
  return o
}
```

To create five zombies on North Road:

```javascript
for (let i = 0; i < 5; i++) spawn('zombie', 'north_road')
```
