I have adopted the following practices:


# Strict

Every JavaScript page has this at the top:

```
"use strict";
```
This means the JavaScript interpreter will be in strict mode and will object to, for example, variables that are not declared. This is generally regarded as best practice.


# Content Security Policy
```
  <meta http-equiv="Content-Security-Policy" content="
    default-src 'self';
    style-src 'unsafe-inline' 'self' https://fonts.googleapis.com https://ajax.googleapis.com;
    font-src 'self' https://fonts.gstatic.com;
    script-src 'unsafe-inline' 'self' https://ajax.googleapis.com;
    img-src 'self' https://ajax.googleapis.com;"
  >
```

This means no `eval` and no accessing other libraries. Of course, authors can update this if they require.

The trick of linking to images on external sites will not work without modifying the last line.

# Style

I use two space indents. It is what I am used to!

Semi-colons are optional in JavaScript. This seems to be something that a lot of people have strong opinions on one way or another. Lint tools all seem to advocate them, and it is what I am used to, so I have used them (but I acknowledge those are not great reasons).

I generally prefer to use // for comments, and only to use /* and */ when commenting out a block of code temporarily.

Related, if I decide a block of code is not needed, I will block it off first and make sure it really is not used. Ifyou find a commented out block of code, that is probably the reason.