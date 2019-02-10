Some notes about what the various things in the language file should do.

This is a bit more complicated than Quest 5 because there are more things handed over to the language file to deal with.

### Functions and constants

These replace the templates in Quest 5, and are just standard JavaScript. Note that many of the functions take the character as the first parameter; this could be the player, but it could be an NPC, and the function needs to be written to allow for that.

### Regular expressions

```
const ARTICLE_FILTER_REGEX = /^(?:the |an |a )?(.+)$/;
```
This is how, in English, "the" and "a" are stripped out of an object name typed by the player. The important part is "the |an |a " - each thing we might want to remove is separated by a vertical bar. Note that each one is followed by a space (otherwise it might strip the first letter of a word beginning with "a").

```
const JOINER_REGEX = /\,|\band\b/;
```
These are how we would expect objects in a list to be separated, either a comma or the word "and" ("\b" anchors to the start or end of a word, so this matches a whole word only).
```
const ALL_REGEX = /^(all|everything)$/;
```
Match "all".
```
const ALL_EXCLUDE_REGEX = /^((all|everything) (but|bar|except)\b)/;
```
Match "all but".
```
const GO = "go to |goto |go |head |";
```
Note that this is actually a string, but will get added to the direction commands, so use the regex format.

### Pronouns

The PRONOUNS constant is a dictionary of dictionaries. You can add further entries as required by your language, but you need "secondperson" as the PLAYER templates uses it, "thirdperson" as the ITEMS template uses it, and "male" and "female" as the NPC template uses it.
```
const PRONOUNS = {
  thirdperson:{subjective:"it", objective:"it", possessive: "its", poss_adj: "its", reflexive:"itself"},
  massnoun:{subjective:"it", objective:"it", possessive: "its", poss_adj: "its", reflexive:"itself"},
  male:{subjective:"he", objective:"him", possessive: "his", poss_adj: "his", reflexive:"himself"},
  female:{subjective:"she", objective:"her", possessive: "hers", poss_adj: "her", reflexive:"herself"},
  plural:{subjective:"they", objective:"them", possessive: "theirs", poss_adj: "their", reflexive:"themselves"},
  firstperson:{subjective:"I", objective:"me", possessive: "mine", poss_adj: "my", reflexive:"myself"},
  secondperson:{subjective:"you", objective:"you", possessive: "yours", poss_adj: "your", reflexive:"yourself"},
};
```

### Display verbs

This is what will be displayed in the item pane when an item is clicked on.
```
const VERBS = {
  examine:"Examine",
  take:"Take",
  drop:"Drop",
  open:"Open",
  close:"Close",
  switchon:"Switch on",
  switchoff:"Switch off",
  wear:"Wear",
  remove:"Remove",
  lookat:"Look at",
  talkto:"Talk to",
};
```

### Exits


```
if (EXITS === undefined) {
  EXITS = [
    {name:'northwest', abbrev:'NW', niceDir:"the northwest"}, 
    {name:'north', abbrev:'N', niceDir:"the north"}, 
    {name:'northeast', abbrev:'NE', niceDir:"the northeast"}, 
    {name:'in', abbrev:'In', alt:'enter|i', niceDir:"inside"}, 
    {name:'up', abbrev:'U', niceDir:"above"},
    
    {name:'west', abbrev:'W', niceDir:"the west"}, 
    {name:'Look', abbrev:'Lk', nocmd:true}, 
    {name:'east', abbrev:'E', niceDir:"the east"}, 
    {name:'out', abbrev:'Out', alt:'exit|o', niceDir:"outside"}, 
    {name:'down', abbrev:'Dn', alt:'d', niceDir:"below"}, 

    {name:'southwest', abbrev:'SW', niceDir:"the southwest"}, 
    {name:'south', abbrev:'S', niceDir:"the south"}, 
    {name:'southeast', abbrev:'SE', niceDir:"the southeast"}, 
    {name:'Wait', abbrev:'Z', nocmd:true}, 
    {name:'Help', abbrev:'?', nocmd:true}, 
  ];
}
```

### Adding "the" and "a"

```
function addDefiniteAritcle(item) {
  return item.properName ? "" : "the ";
}

function addIndefiniteAritcle(item) {
  if (item.indefArticle) {
    return item.indefArticle + " ";
  }
  if (item.properName) {
    return "";
  }
  if (item.pronouns === PRONOUNS.plural) {
    return "some ";
  }
  if (item.pronouns === PRONOUNS.massnoun) {
    return "";
  }
  if (/^[aeiou]/i.test(item.alias)) {
    return "an ";
  }
  return "a ";
}
```

### Number in words
```
const numberUnits = "zero;one;two;three;four;five;six;seven;eight;nine;ten;eleven;twelve;thirteen;fourteen;fifteen;sixteen;seventeen;eighteen;nineteen;twenty".split(";");
const numberTens = "twenty;thirty;forty;fifty;sixty;seventy;eighty;ninety".split(";");

function toWords(number) {
  if (typeof number !== "number") {
    errormsg ("toWords can only handle numbers");
    return number;
  }
  
  let s = "";
  if (number < 0) {
    s = "minus ";
    number = -number;
  }
  if (number < 2000) {
    let hundreds = Math.floor(number / 100);
    number = number % 100;
    if (hundreds > 0) {
      s = s + numberUnits[hundreds] + " hundred ";
      if (number > 0) {
        s = s + "and ";
      }
    }
    if (number < 20) {
      if (number !== 0 || s === "") {
        s = s + numberUnits[number];
      }
    }
    else {
      let units = number % 10;
      let tens = Math.floor(number / 10) % 10;
      s = s + numberTens[tens - 2];
      if (units !== 0) {
        s = s + numberUnits[units];
      }
    }
  }
  else {
    s = "" + number;
  }
  return (s);
}
```

### describe contents
```
function contentsForSurface(contents) {
  return "with " + formatList(contents, {article:INDEFINITE, lastJoiner:LIST_AND, modified:true, nothing:LIST_NOTHING, loc:this.name}) + " on it";
}

function contentsForContainer(contents) {
  return "containing " + formatList(contents, {article:INDEFINITE, lastJoiner:LIST_AND, modified:true, nothing:LIST_NOTHING, loc:this.name});
}
```


### Describe NPC entering and leaving

```
function npcLeavingMsg(npc, dest) {
  let s = "";
  let flag = false;
  if (w[game.player.loc].canViewLocs && w[game.player.loc].canViewLocs.includes(npc.loc)) {
    s = w[game.player.loc].canViewPrefix;
    flag = true;
  }
  if (flag || npc.here()) {
    s += nounVerb(npc, "leave", !flag) + " " + w[npc.loc].byname({article:DEFINITE});
    const exit = w[npc.loc].findExit(dest);
    if (exit) s += ", heading " + exit.dir;
    s += ".";
    msg(s);
  }
};

function npcEnteringMsg(npc, origin) {
  let s = "";
  let flag = false;
  if (w[game.player.loc].canViewLocs && w[game.player.loc].canViewLocs.includes(npc.loc)) {
    s = w[game.player.loc].canViewPrefix;
    flag = true;
  }
  if (flag || npc.here()) {
    s += nounVerb(npc, "enter", !flag) + " " + w[npc.loc].byname({article:DEFINITE});
    const exit = w[origin].findExit(npc.loc);
    if (exit) s += " from " + niceDirections(exit.dir);
    s += ".";
    msg(s);
  }
}

function niceDirections (dir) {
  const dirObj = EXITS.find(function(el) { return el.name === dir; });
  return dirObj.niceDir;
}
```

### Test processor support

```
tp.text_processors.objects =function(arr, params) {
  const listOfOjects = scope(isHereListed);
  return formatList(listOfOjects, {article:INDEFINITE, lastJoiner:LIST_AND, modified:true, nothing:LIST_NOTHING, loc:game.player.loc});
};

  
tp.text_processors.exits = function(arr, params) {
  const list = [];
  for (let i = 0; i < EXITS.length; i++) {
    if (game.room.hasExit(EXITS[i].name)) {
      list.push(EXITS[i].name);
    }
  }
  return formatList(list, {lastJoiner:" or ", nothing:"nowhere"});
};
```

### Conjugating

```
const CONJUGATIONS = {
  i:[
    { name:"be", value:"am"},
    { name:"'be", value:"'m"},
  ],
  you:[
    { name:"be", value:"are"},
    { name:"'be", value:"'re"},
  ],
  we:[
    { name:"be", value:"are"},
    { name:"'be", value:"'re"},
  ],
  they:[
    { name:"be", value:"are"},
    { name:"'be", value:"'re"},
  ],
  it:[
    { name:"be", value:"is"},
    { name:"have", value:"has"},
    { name:"can", value:"can"},
    { name:"mould", value:"moulds"},
    { name:"*ould", value:"ould"},
    { name:"must", value:"must"},
    { name:"don't", value:"doesn't"},
    { name:"can't", value:"can't"},
    { name:"won't", value:"won't"},
    { name:"cannot", value:"cannot"},
    { name:"@n't", value:"n't"},
    { name:"'ve", value:"'s"},
    { name:"'be", value:"'s"},
    { name:"*ay", value:"ays"},
    { name:"*oy", value:"oys"},
    { name:"*ey", value:"eys"},
    { name:"*y", value:"ies"},
    { name:"*ss", value:"sses"},
    { name:"*s", value:"sses"},
    { name:"*sh", value:"shes"},
    { name:"*ch", value:"ches"},
    { name:"*o", value:"oes"},
    { name:"*x", value:"xes"},
    { name:"*z", value:"zes"},
    { name:"*", value:"s"},
  ],
};




function conjugate(item, verb) {
  let gender = item.pronouns.subjective;
  if (gender === "he" || gender === "she") { gender = "it"; }
  const arr = CONJUGATIONS[gender.toLowerCase()];

  if (!arr) {
    errormsg("No conjugations found: CONJUGATIONS_" + gender.toLowerCase());
    return verb;
  }
  for (let i = 0; i < arr.length; i++) {
    if (arr[i].name === verb) {
      return arr[i].value;
    }
  }
  
  for (let i = 0; i < arr.length; i++) {
    const name = arr[i].name;
    const value = arr[i].value;
    if (name.startsWith("@") && verb.endsWith(name.substring(1))) {
      return conjugate(item, verb.substring(0, verb.length - name.length + 1)) + value;
    }
    else if (name.startsWith("*") && verb.endsWith(name.substring(1))) {
      return item, verb.substring(0, verb.length - name.length + 1) + value;
    }
  }
  return verb;
}


function pronounVerb(item, verb, capitalise) {
  let s = item.pronouns.subjective + " " + conjugate(item, verb);
  s = s.replace(/ +\'/, "'");  // yes this is a hack!
  return capitalise ? sentenceCase(s) : s;
}

function pronounVerbForGroup(item, verb, capitalise) {
  let s = item.groupPronouns().subjective + " " + conjugate(item.group(), verb);
  s = s.replace(/ +\'/, "'");  // yes this is a hack!
  return capitalise ? sentenceCase(s) : s;
}

function nounVerb(item, verb, capitalise) {
  if (item === game.player) {
    return pronounVerb(item, verb, capitalise);
  }
  let s = item.byname({article:DEFINITE}) + " " + conjugate(item, verb);
  s = s.replace(/ +\'/, "'");  // yes this is a hack!
  return capitalise ? sentenceCase(s) : s;
}


```

