An achievement in this context means the user has done something, and furthermore that the list of things done is tracked across multiple play throughs. If you use Steam, this will be a very familiar concept. It is not suitable to all games, but it can help to make your game replayable - the first time the user plays it one way, the second time another way hoping to additional achievements.

_Achievements are stored in the browser's "localStorage". They will get reset if the user clears the browser history. It would be a bad idea to rely on achievements been maintained._

There are three functions to support achievements.

Use `saveLoad.setAchievement(s)` to set an achievement when the use has done something. You should pass it a string describing what it is. If that string is already in the system, nothing happens. If it is new, a message will be displayed and the achievement saved.

Use `saveLoad.listAchievements()` to list the achievements that have been accomplished.

Use `saveLoad.resetAchievements()` to clear the list.

You can customise the messages too. These examples hopefully show how.

```
  lang.ach_none_yet = "No achievements yet!"
  lang.ach_list_intro = "You got {if:count:1:this single, solitary achievement:these achievements}!"
  lang.ach_list_outro = "Keep going!"
  lang.ach_list_item = "{show:text} ({date:date})"
  lang.ach_got_one = "You got an achievement!|{show:text}"
```

