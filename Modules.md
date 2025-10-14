Examples of how to use modules from mods we use.

## Chapter Title (21st)
A halo style "chapter title" screen with black bars and text. The text and duration can both be edited. The duration is how many seconds the title is visible for and defaults to 8 seconds.

### Eden
The eden module is activated by a trigger. By default, only players within the module's area will have the effect shown. There are a couple configurations that people might want, so here's how to set them up.

1. Show to everyone in the module's area when any player enters
    - Default, no changes needed.
    - Be aware this can play the effect multiple times if *another* player activates the trigger while in the module's area.
2. Show to everyone when any player enters
    - Enable "Run Globally" on the module.
    - Enable "Server Only" on the trigger.

![](https://github.com/21stNC-Mod-Development-Team/Mission-Support-Git/blob/main/wiki/showcases/chapterTitle_eden.gif)

### Zeus
The zeus module will display to all players on the server.

![](https://github.com/21stNC-Mod-Development-Team/Mission-Support-Git/blob/main/wiki/showcases/chapterTitle_zeus.gif)

## Area Heal (Legion Core)
***Not yet implemented, will be in next LS update***

Eden module that fully heals players when they enter the area. Useful for (de)briefing areas.

## No Freefall Zone (Legion Battlefields)
Eden module that disables freefalling within the module's area.