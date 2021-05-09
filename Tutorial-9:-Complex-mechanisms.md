... Continued from [Commands](https://github.com/ThePix/QuestJS/wiki/Tutorial-8:-Commands).

Let us suppose the charger is made up of two sub-components, a compartment and a button. To charge the torch, the player needs to put the torch in the compartment and then press the button.

We can use the COMPONENT template to create a component. We will do the compartment first, as it is easiest. It is a container, so needs that template too. The description uses the text processor to show its state:

```javascript
createItem("charger_compartment", COMPONENT("charger"), CONTAINER(false), {
  alias:"compartment",
  examine:"The compartment is just the right size for the torch. It is {if:charger_compartment:closed:closed:open}.",
});
```

The button is more complicated as we need to give is a "push" attribute, which will fire when the player pushes it. This checks that the torch is in place and the compartment is closed. If so, the torch is charged.

```javascript
createItem("charger_button", COMPONENT("charger"), {
  examine:"A big red button.",
  alias:"button",
  push:function(isMultiple, char) {
    if (!w.charger_compartment.closed || w.flashlight.loc !== "charger_compartment") {
      msg(pronounVerb(char, "push", true) + " the button, but nothing happens.");
      return false;
    }
    else {
      msg(pronounVerb(char, "push", true) + " the button. There is a brief hum of power, and a flash.");
      w.flashlight.power = 20;;
      return true;
    }
  }
});
```

That should now work.

> it is worth noting here that the "push" function above has two parameters, "isMultiple" and "char". Parameters are how we pass information to a function so it knows the current situation. In this case we are telling the function whether this item is one of many, and which character is doing the pushing. It is important that these are in the correct order, as it is the order that determines which is which, rather than the name - in fact, the name is arbitrary, as long as it is consistent within the function; there is no reason for it to be the same as the name of the variable passed.

We can add a couple of improvements. Firstly, we will only allow the player to put a single item in the compartment. You can have a container restrict what goes into it by giving it a "testPutInRestrictions" function. This will get sent the object that is to go in the container. You could use it to stop specific items going in. We want to restrict the number, so we get the current contents with the "getContents" attribute, and if the length of that list is more than one, we give a message and return false.

```javascript
createItem("charger_compartment", COMPONENT("charger"), CONTAINER(false), {
  alias:"compartment",
  examine:"The compartment is just the right size for the torch. It is {if:charger_compartment:closed:closed:open}.", 
  testPutInRestrictions:function(char, item) {
    const contents = w.charger_compartment.getContents();
    if (contents.length > 0) {
      msg("The compartment is full.");
      return false;
    }
    return true;
  },
});
```

We can also have the charger description include the state of the compartment. There are various ways to do that, the most obvious being to have the "examine" attribute a function. Instead, we will create a new text processor command. This is really to show how it is done; it is overkill in this situation.

Here is the code, it can go in the data.js file, I suggest just after the charger components, or in code.js.

```javascript
tp.addDirective("charger_state", function() {
  if (w.charger_compartment.closed) {
    return "The compartment is closed";
  }
  const contents = w.charger_compartment.getContents();
  if (contents.length === 0) {
    return "The compartment is empty";
  }
  return "The compartment contains " + formatList(contents, {def:"a"});
});
```

What is does is call a function `tp.addDirective`, sending it two things; the name and the function (which must return a string). We can then access it in any string:

```javascript
createItem("charger", {
  loc:"garage",
  examine: "A device bigger than a washing machine to charge a torch? It has a compartment and a button. {charger_state}.", 
});
```

### Responses

A better way to handle interacting devices is to have the one the player interacts with response to the player, which then interacts with the other object, which responses in turn. I.e., rather than have the charger handle what happens to the torch. We can then have other items that can be put in the charge, and will respond in a unique way.

We need to update the "push" attribute of the button, to check if the item has the "chargeResponse" attribute, and to use it if it has.

```javascript
createItem("charger_button", COMPONENT("charger"), {
  examine:"A big red button.",
  alias:"button",
  push:function(isMultiple, participant) {
    const contents = w.charger_compartment.getContents()[0];
    if (!w.charger_compartment.closed || !contents) {
      msg(pronounVerb(participant, "push", true) + " the button, but nothing happens.");
      return false;
    }
    else if (!contents.chargeResponse) {
      msg(pronounVerb(participant, "push", true) + " the button. There is a brief hum of power, but nothing happens.");
      return false;
    }
    else {
      return contents.chargeResponse(participant);
    }
  }
});
```

The torch then needs a "chargeResponse" function that looks like this (just showing the end of its code; note that this replaces the "charge" function, which is no longer needed):

```javascript
  power:1,
  chargeResponse:function(participant) {
    msg(pronounVerb(participant, "push", true) + " the button. There is a brief hum of power, and a flash.");
    w.flashlight.power = 20;;
    return true;
  },
    
});
```

... Concludes in [Uploading](https://github.com/ThePix/QuestJS/wiki/Tutorial-%CE%A9:-Uploading)