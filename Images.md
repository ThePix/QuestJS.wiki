There are two ways to show images, either as part of the text or in their own separate pane. You can readily do both in the same game.

### In the text

This is the easy way. The images will get appended to the text, and will remain until the screen is cleared.

Just use the `picture` function. This takes the filename or URL, and optionally the width and height. If width is given, but not height, it will be shown proportionally. If the filename includes a slash, `/`, it will be used as is - and could be the URL of an image on another web site (though you may run afoul of the page security). Otherwise it will have the image folder name prepended. 

```
picture('clock.png', 100)
```

### In its own pane

The alternative is a specific part of the screen, a pane, dedicated to images. When you draw an image there, the previous image is removed.

The first step is to include the library. Paste this into your setting.js file:

```
settings.libraries.push('image-pane')
```

You can optionally add a `settings.imageStyle` to set up the pane how you want it.

```
settings.imageStyle = {
  right:'0',
  top:'400px',
  width:'400px',
  height:'400px',
  'background-color':'#ddd', 
  border:'3px black solid',
}
```

Once the pane is set up, you can draw images to it just as you would in the text, but using the `image` function instead.

```
image('clock.png', 100)
```
