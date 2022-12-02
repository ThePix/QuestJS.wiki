# Creating a Whole Dungeon

So you want to create a random dungeon. This will involve spawning rooms, treasures, monsters, etc., and it will be useful to read [creating objects on the fly](https://github.com/ThePix/QuestJS/wiki/Creating-objects-on-the-fly) first. That said, somethings are best not cloned. You just need a single instance of all the stuff the player cannot pick up and tell Quest to place it in the right rooms (whether the room is a clone or not).

One of the major problems with creating random rooms is having the items in the room match the description. If the description says there are magical glyphs on the walls, we want the player to be able to examine them. There is therefore more to this than just creating random descriptions; we need to generate both items and descriptions together.

As this is a tutorial, we will do this in a fancy way so you can see a useful technique. The reason to do this is that we are likely to have a lot of these items, and they are all pretty similar. So we set up a list of them that defines the differences:

```javascript
const genericItems = [
  { name:'wall', type:'dungeon', t:'The walls are stone blocks, roughly cut.'},
  { name:'floor', type:'dungeon', t:'The floor is hard-packed earth.', synonyms:['ground']},
  { name:'ceiling', type:'dungeon', t:'The walls arch up to form a vaulted ceiling above you.'},
  { name:'slime', flag:'slime', t:'The slime is clear, but tinted green.'},
]
```

The name is how the player will refer to the item, and the second above has been augmented with "synonyms", which works as normal. The "t" attribute is the text that EXAMINE uses, and this could use text processor directive, perhaps to check attributes on the current room (but note that the text processor is run each time the player does EXAMINE, so random descriptions may not be appropriate.

The "type" indicates the type of room this applies to - any room where "room_type" is set to 'dungeon' for the above. On the other hand, "flag" indicates this should be present where that flag is set to true, so if "r_slime" is set to true for a room, the slime object will be there.

Now we need to go through the list and create each item. This is where all the fancy stuff is done, so this will get complicated. That said, you can just copy-and-paste much of it.

To keep stuff together, I am putting it all inside a dictionary called "dungeon". So far it just has three things in it, two functions and array. The array will be important later - we will be filling it with objects that can be randomly added to rooms, and to facilitate that objects will be given an "apply" function that will add them (or a clone) to that room.

The "createDungeonItem" function creates a single item, based on values in the given dictionary (which is not the same as the normal dictionary used when creating an item). The "createDungeonStuff" function iterates through three lists, and uses "createDungeonItem" to create each item, having first added a few extra values to the data, depending on the type of item.

```javascript
const dungeon = {
  clutter:[],

  createDungeonItem:function(data) {
    // create a suitable, unique name
    let name = "r_" +  verbify(data.alias)
    if (data.type) name += '_' + data.type
    if (data.flag) name += '_' + data.flag
    name = util.findUniqueName(name)

    // select a template
    const template = data.template ? data.template : TAKEABLE()
    
    // create the item
    const item = createItem(name, template, {
      scenery:data.scenery,
      text:processText(data.t),
      flag:data.flag,
      room_type:data.type,
      room_flag:data.flag,
      func:data.f,
      alias:data.alias,
      apply:data.apply,
      desc:data.desc,
      synonyms:data.synonyms,
      
      examine:function() {
        let s = this.text
        if (currentLocation && currentLocation[this.alias + 'Addendum']) s += ' ' + currentLocation[this.alias + 'Addendum']
        msg(s)
      }  
    })

    // add a custom "isLocatedAt" if required
    if (data.isLocatedAt) item.isLocatedAt = data.isLocatedAt

    // add any further values
    if (data.data) {
      for (const key in data.data) item[key] = data.data[key]
    }

    // add to clutter if necessary
    if (data.apply) dungeon.clutter.push(item)
  },


  createDungeonStuff:function() {
    for (const data of dungeon.genericItems) {
      data.template = {}
      data.scenery = true
      data.isLocatedAt = function(loc, situation) { return w[loc].room_type === this.room_type }
      const item = dungeon.createDungeonItem(data)
    }

    for (const data of dungeon.dungeonDressing) {
      data.template = {}
      data.scenery = true
      data.isLocatedAt = function(loc, situation) { return w[loc]['r_' + this.room_flag] }
      data.apply = function(room) {
        room['r_' + this.flag] = true
        if (this.func) this.func(room)
        if (this.desc) room.desc += ' ' + this.desc
      }

      const item = dungeon.createDungeonItem(data)
    }

    for (const data of dungeon.clutterItems) {
      data.template = data.template ? data.template : TAKEABLE()
      data.scenery = data.desc ? true : false
      data.apply = function(room) {
        const obj = cloneObject(this, room.name)
        if (this.desc) room.desc += '{if:' + obj.name + ':scenery: ' + this.desc + '}'
      }

      const item = dungeon.createDungeonItem(data)
    }
  },
}
```

So now we need three lists of items.

The first list is for items that are everywhere, but cannot be picked up - walls, floors, etc. These are assumed to vary, depending on the nature of the room, and this is defined by the "room_type" attribute of the location. The examples below will only be present if the "room_type" is set to "dungeon".

```javascript
/*
alias    The alias, as normal. The name will be generated from this
type     The room type this item is found in
t        The descrition to use for EXAMINE
data     Optional. A dictionary of other values to be added to the item
*/
dungeon.genericItems = [
  { alias:'wall', type:'dungeon', t:'The walls are stone blocks, roughly cut.'},
  { alias:'floor', type:'dungeon', t:'The floor is hard-packed earth.', synonyms:['ground']},
  { alias:'ceiling', type:'dungeon', t:'The walls arch up to form a vaulted ceiling above you.'},
]
```

The second list is for scenery - items that are present in occasional rooms, but cannot be picked up. These need to be mentioned in the room description, and you can do that either by giving a "desc" attribute - this will simply be appended, or an "f" function which will be passed the room, and you can do what you want.

Note that in the glyphs example, the description for the walls will have a note added. You an do this for any item from the first list, just use the alias with "Addendum" appended as the room attribute name.

```javascript

/*
alias    The alias, as normal. The name will be generated from this
flag     Any room with this flag (prepended with "r_" will have this item present
type     Optional. The room type this item might be found in
t        The description to use for EXAMINE
f        Optional. If present, when the apply function is used, this will be called, and passed the room object
desc     Optional. If present, this will get added to the room description
         You should have either a 'desc' or an 'f' to ensure the room descriptions reflects the item being there
data     Optional. A dictionary of other values to be added to the item
*/
dungeon.dungeonDressing = [
  {
    alias:'slime', flag:'slime',
    t:'The slime is clear, but tinted green.',
    desc:'There is slime running down the walls.',
  },
  {
    alias:'glyphs', flag:'glyphs',
    t:'The glyphs are written in blood....',
    f:function(room) {
      room.desc += ' There are arcane glyphs written on the walls.'
      room.wallAddendum = ' There are arcane glyphs written on them.'
    },
    data:{read:'You try to read he glyphs, but it just causes you to feel dizzy. Perhaps they are not meant for mortal minds...'},
  },
]
```

The third list is items that can be picked up.

```javascript

/*
alias    The alias, as normal. The name will be generated from this
type     The room type this item might be found in
t        The description to use for EXAMINE
template The Quest template to use; this should be the function call, and you can pass parameters as normal
desc     Optional. If present, this item will be scenery and this text will be added to the room description
         It will be inserted into a text processor directive that will handle when the text shold be seen
data     Optional. A dictionary of other values to be added to the item
*/
dungeon.clutterItems = [
  { alias:'bone', type:'dungeon', t:'Just a bone, probably human. Junk.'},
  { alias:'rusty sword', type:'dungeon', template:WEAPON('d4'), t:'An old short sweord; not ay use as a weapon now.', desc:'A rusty sword lies in the corner.'},
]
```

Now we just need to call "createDungeonStuff" to get the lists converted to actual items.

```javascript
dungeon.createDungeonStuff()
```

Now we need to see if it works. This code needs to go into `settings.setup()` (or better, a function called by it), as Quest will throw an error if you try to clone something before that.

It adds an exit to the north of a room called "practice_room", and then generates five rooms heading north. 

Each room is given something to test the features we just added. This is done by taking an item from the clutter array, and calling its "apply" function.

```javascript
    const number_of_clone_rooms = 5

    w.practice_room.north = new Exit('clone_room1', {dir:'north', origin:w.practice_room})
    endTurnUI(true)


    for (let i = 1; i <= number_of_clone_rooms; i++) {
      const clone = cloneObject(w.room_prototype, undefined, 'clone_room' + i)
      if (i === 0) {
        clone.exit_south = 'practice_room'
      }
      else {
        clone.exit_south = 'clone_room' + (i - 1)
      }
      clone.exit_msg_south = 'Back to the practice room, you trot.'
        
      if (i < number_of_clone_rooms) {
        clone.exit_north = 'clone_room' + (i + 1)
        clone.exit_msg_north = 'Further and further from the practice room, you venture.'
      }
      else {
        clone.exit_north = '_'
        clone.exit_func_north = 'paintedOnDoor'
      }
      clone.alias = dungeon.dungeonAdjectives[i] + ' ' + dungeon.dungeonNouns[i]
      clone.headingAlias = (clone.alias.match(/^[aeiou]/) ? 'An ' : 'A ') + clone.alias
      clone.desc = 'A dungeon room.')
      clone.room_type = 'dungeon'
      if (i <= dungeon.clutter.length) dungeon.clutter[i - 1].apply(clone)
    }
```

