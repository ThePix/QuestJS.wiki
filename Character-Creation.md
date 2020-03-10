So you want a character creation screen...

This is not trivial, and the main complication is that you will need to work with HTML to display all the controls you want. If you are familiar with HTML controls, that will be a big help.

We will do a simple dialog just asking for name, sex and background, but really the sky is the limit here. Just be aware that players may be put off if it is too complicated. Consider when shoe size really matters...

All the work will be done in a function that looks like this: I am not going to get into the intricacies of what that means, just know that it is a function that will only run once, right at the start.

```
$(function() {
}
```

Quest 6 has an HTML element called "dialog" already in place for just this purpose. The first thing we do is grab that. We can then give it a title. Then we turn it into a dialog pane. You should now be able to start you game, and you will see the dialog pane - but it is empty and nothing happens.

```
$(function() {
  const diag = $("#dialog");
  diag.prop("title", "Who are you?");
  diag.dialog({
    width: 400,
    height: 300,
    buttons: [
      {
        text: "OK",
      }
    ]
  });
})
```

We need to prevent the player doing anything else until she has filled in the dialog, we need to disable the close button, and we want the dialog to disappear when "OK" is clicked. Try this:

```
$(function() {
  const diag = $("#dialog");
  diag.prop("title", "Who are you?");
  diag.dialog({
    modal:true,
    dialogClass: "no-close",
    width: 400,
    height: 300,
    buttons: [
      {
        text: "OK",
        click: function() {
          $(this).dialog("close");
        }
      }
    ]
  });
});
```

Now we need some HTML. The JavaScript is easy enough; we have a variable, s, that we add the lines of HTML to, and set the dialog from that. The tricky part is that text, and of course this is where what you want will diverge from what I have here, so you are somewhat on your own!

I have mine set up in three paragraph, represented in HTML by the "p" element. Each has its own control. The first is an "input" of type "text", the second is of type "radio" (in in fact has one "input" for each option), the third is a "select" element (which then has two "option" elements).

Note that I have set a default for every value. This is much easier that testing to see if the box is filled in.

```
$(function() {
  const diag = $("#dialog");
  diag.prop("title", "Who are you?");

  let s;
  s = '<p>Name: <input id="namefield" type="text" value="Zoxx" /></p>';
  s += '<p>Male: <input type="radio" id="male" name="sex" value="male">&nbsp;&nbsp;&nbsp;&nbsp;';
  s += 'Female<input type="radio" id="female" name="sex" value="female" checked></p>';
  s += '<p>Job:<select id="job"><option value="fighter">Fighter</option><option value="wizard">Wizard</option></select></p>';
  diag.html(s);

  diag.dialog({
    modal:true,
    dialogClass: "no-close",
    width: 400,
    height: 300,
    buttons: [
      {
        text: "OK",
        click: function() {
          $(this).dialog("close");
        }
      }
    ]
  });
});
```

Now when you start your game, you can see some controls to fill in. However, they do not doing anything yet. We need to modify the code for the "OK" button to change the player based on the settings of the controls.

While we are at it, we will also move the focus to the command input, and (while testing) output the player character (press F12 to see the console) - that will allow us to check the settings are actually getting set.

```
$(function() {
  const diag = $("#dialog");
  diag.prop("title", "Who are you?");

  let s;
  s = '<p>Name: <input id="namefield" type="text" value="Zoxx" /></p>';
  s += '<p>Male: <input type="radio" id="male" name="sex" value="male">&nbsp;&nbsp;&nbsp;&nbsp;';
  s += 'Female<input type="radio" id="female" name="sex" value="female" checked></p>';
  s += '<p>Job:<select id="job"><option value="fighter">Fighter</option><option value="wizard">Wizard</option></select></p>';
  diag.html(s);

  diag.dialog({
    modal:true,
    dialogClass: "no-close",
    width: 400,
    height: 300,
    buttons: [
      {
        text: "OK",
        click: function() {
          $(this).dialog("close");
          
          const p = game.player;
          p.class = $("#job").val();
          p.isFemale = $("#female").is(':checked');
          p.alias = $("#namefield").val();
          
          $('#textbox').focus();
          console.log(p)
          
        }
      }
    ]
  });
});
```

That is good enough, but we could tweak it a bit. Firstly, it is very useful to have a way to bypass the dialog so whilst you are testing you do not need to fill it in every time. I am using `settings.startingDialogDisabled`; set to true whilst developing the game, and to `false` when released.

I have also put the professions in an array, and given each a bonus. In game I can look at `game.player.job.bonus` to see if she has a bonus to strength, say.


```
settings.startingDialogDisabled = false;

settings.professions = [
  {name:"Farm hand", bonus:"strength"},
  {name:"Scribe", bonus:"intelligence"},
  {name:"Exotic dancer", bonus:"agility"},
  {name:"Merchant", bonus:"charisma"},
];

$(function() {
  if (settings.startingDialogDisabled) {
    const p = game.player;
    p.job = settings.professions[0];
    p.isFemale = true;
    p.alias = "Shaala";
    return; 
  }
  const diag = $("#dialog");
  diag.prop("title", "Who are you?");
  let s;
  s = '<p>Name: <input id="namefield" type="text" value="Zoxx" /></p>';
  s += '<p>Male: <input type="radio" id="male" name="sex" value="male">&nbsp;&nbsp;&nbsp;&nbsp;';
  s += 'Female<input type="radio" id="female" name="sex" value="female" checked></p>';
  s += '<p>Job:<select id="job">'
  for (let profession of settings.professions) {
    s += '<option value="' + profession.name + '">' + profession.name + '</option>';
  }
  s += '</select></p>';
  
  diag.html(s);
  diag.dialog({
    modal:true,
    dialogClass: "no-close",
    width: 400,
    height: 300,
    buttons: [
      {
        text: "OK",
        click: function() {
          $(this).dialog("close");
          const p = game.player;
          const job = $("#job").val();
          p.job = settings.professions.find(function(el) { return el.name === job; });
          p.isFemale = $("#female").is(':checked');
          p.alias = $("#namefield").val();
          if (settings.textInput) { $('#textbox').focus(); }
          console.log(p)
        }
      }
    ]
  });
});
```
