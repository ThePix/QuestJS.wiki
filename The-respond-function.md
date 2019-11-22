Often in a text adventure one action can have numerous outcomes, depending on the exact nature of the action and the situation at the time. The `respond` function is a general way to handle this situation. It takes three parameters. The first, "params", is a dictionary which can be given any name-values relevant, though "actor" and "action" should be amongst them. The second parameter is an array of possible responses. The third is an optional function to run after the response has been handled, and will itself be sent the "params" dictionary, plus the response.

The responses in the array might look like this (which is from the ASK/ABOUT page, as ASK/ABOUT uses this function).

```
  [
    {
      test:function(p) { return p.text.match(/(house|home)/); }, 
      msg:"'I like it,' says Kyle.",
    },
    {
      test:function(p) { return p.text.match(/garden/) && w.garden.fixed; },
      msg:"'Looks much better now,' Kyle says with a grin.",
    },
    {
      test:function(p) { return p.text.match(/garden/) && w.Kyle.needsWorkCount === 0; },
      msg:"'Needs some work,' Kyle says with a sign.",
      script:function(p) { w.Kyle.needsWorkCount++; },
    },
    {
      test:function(p) { return p.text.match(/garden/); },
      msg:"'I'm giving up hope of it ever getting sorted,' Kyle says.",
    },
    {
      msg:"Kyle has no interest in that.",
      failed:true,
    }
  ],
```

Each entry in the array is a dictionary, with these values:

name|type|comments
---|---|---
test|function(p)|Should return `true` if this is a suitable response
msg|string|A message to print if this response is used
script|function(p)|A function to run if this response is used
failed|Boolean|If `true` this indicates this response should be considered a failed command

All are optional, but effectively you need either "msg" or "script", and all but the last need a "test".

### Nested responses

Responses can be nested. In the above example, three responses are matching garden. We could have a single test for that, and give it a "responses" array. Each test in that need only check the specific condition that applies for it; no need to check the text match again. The last entry in the "responses" needs no "test" of its own. These responses could have their own "responses" array, and these can go as deep as you like.

```
  askoptions:[
    {
      test:function(p) { return p.text.match(/house/); }, 
      msg:"'I like it,' says Kyle.",
    },
    {
      test:function(p) { return p.text.match(/garden/) },
      responses:[
        {
          test:function(p) { return w.garden.fixed; },
          msg:"'Looks much better now,' Kyle says with a grin.",
        },
        {
          test:function(p) { return w.Kyle.needsWorkCount === 0; },
          msg:"'Needs some work,' Kyle says with a sign.",
          script:function(p) { w.Kyle.needsWorkCount++; },
        },
        {
          msg:"'I'm giving up hope of it ever getting sorted,' Kyle says.",
        },
      ],
    },
    {
      msg:"Kyle has no interest in that subject.",
      failed:true,
    },
  ],
```

The advantage of nesting is that it may be easier for the creator to see what situations are properly covered. Whether that is helpful to you is for you to decide. There is no difference to the game-play.

Every responses array, including the top level one, which end with an entry with no test, the default catch-all. You can send the list to `util.verifyResponses` to confirm that that is the case.