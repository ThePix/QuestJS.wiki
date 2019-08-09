A template is a set of default attributes that make it easy to set your object to be a certain type of thing. If your object is an item of clothing, give it the WEARABLE template, and you have already done most of the work.

When creating an object, you pass to the `createItem` or `createRoom` the name and any number of dictionaries (a set of name-value pairs). This would typically be each template, followed by a unique dictionary for the specific object.

This example has four dictionaries, three of which are from templates:

```
createItem("jewellery_box",
  TAKEABLE(),
  CONTAINER(true),
  LOCKED_WITH("jewellery_box_key"),
  {
    loc:"glass_cabinet",
    examine:"A nice box."
  },
);
```

Each template is actually a function that returns a dictionary, which allows them to take parameters, as is seen with CONTAINER and LOCKED_WITH above, and allows you to extend them in your custom templates.