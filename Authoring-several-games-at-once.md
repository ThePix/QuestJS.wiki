I have a problem that I have a lot of ideas for different games, and end up with several games in development at the same time. What is the best way to handle that?

Keep the page.html file and game folder as a blank game, and make a copy of them when you start a new game. Call them whatever you like, but keep them in the same folder.

Open up your copy of page.html, and go to line 21; it should look like this:

```
    const FOLDER = "game";
```

You can probably guess where this is going. Change the bit in double quotes to the name of the folder you created. You should now be able to open your copy of page.html in a browser, and it will load the files from your new folder.

### Images

You might want to have images in a separate folder. Just point the "imagesFolder" attribute of the `settings` object to the folder inside settings.js (the copied version!). For example:

```
settings.imagesFolder = 'myimages'
```

### Packaging

When you come to upload your game you need:

* Your copy of page.html
* Your copy of the game folder
* The lib folder
* The lang folder
* Your image folder


### Shared custom libraries

If you have your own libraries that you want shared between all your games, you can them in their own folder. Use `settings.customLibraries` to tell quest to load them in your settings.js file. You can select which files you want to include. this example includes three library files:

```
settings.customLibraries.push({folder:'mylib', files:["myutils", "descriptions", "calculus"]})
```

Obviously you will need to add that folder to your game package when uploading.