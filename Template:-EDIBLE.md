The EDIBLE template takes a flag indicating if the object is a liquid (so should use "drink"). You can optionally give the object an "onIngesting" function.

```
createItem("sandwich",  EDIBLE(false), {
  loc:"lounge",
  examine:"A tasty looking thing.",
  onIngesting:function() { msg("That was Great!"); },
});
```