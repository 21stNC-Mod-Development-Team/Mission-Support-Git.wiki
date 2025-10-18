## Preparation steps
Before using this script you have to:
* Create images for:
    * Main image
    * Small box image
    * Author picture
* Images above have to be edited to be in dimensions that are **power of two**, my recomendation is **1024x512**, you can either resize them or cut them to size

> [!WARNING]  
> For next step to succeed image has to have dimensions in powers of two.

* Images have to be converted to PAA format, i recomend [using this converter online](https://paa.gruppe-adler.de/) or installing Arma 3 Tools from [steam](https://store.steampowered.com/app/233800/Arma_3_Tools/) that include PAA converter
* In your mission folder add folder "pictures" and put the PAA files there, in script its assumed they are called: main.paa, box.paa and author.paa respectively, if you opted for diffrent names you will need to change it in script


## Preparing the script

Paste following script into notepad file:

```sqf
this addAction ["Read News Board (a few weeks old)", {[
 [
  ["title","21st is bunch of nerds"],
  ["meta",['WO4 KS',[2025,1,2,4,38],"pm EST"]],
  ["textbold","Look at this man looking at code!"],
  ["image",["pictures\main.paa","Image by CT Bober"]],
  ["box",["pictures\box.paa","Problem with senator cutting budget? Blackguard has this one simple trick!"]],
  ["text","
  Last night at 12PM bunch of people decided to view this code to check if it might be usefull for them.
  <br />
  <br />
  Maybe they will find use for it
  "],
  ["textlocked",['"But KS" I hear you say. "How will this affect me, the trooper? Will I still be able to serve the Republic?" Probably, i mean they check this to make an op for you trooper! But you can read more below...',"SUBSCRIBE - starting at 25 CREDITS a month"]],
  ["author",["pictures\author.paa","KS is one of main nerds in the unit."]]
 ]
] call BIS_fnc_showAANArticle;}];
```

In the script change values in tags to reflect your article

as example to change title change line:
```sqf
["title","21st is bunch of nerds"],
```
to
```sqf
["title","Or are they?"],
```

> [!WARNING]  
> Be mindfull of the formatting, especially when crossing multiple lines in main body.

If you want to use quotation marks in your text replace " with ' at start of line, you can see example of that in textlocked section above.

After you setup the article paste the script into objects init field to turn it into article host object

### Formatting tips
The article text like most text boxes in arma supports a large ammount of text formatting options from HTML language. 

You can find HTML quick reference [here](https://www.simplehtmlguide.com/cheatsheet.php)

Most important tag for average person is ``<br />`` which adds a linebreak, doing two in row will put blank line between lines of text.


## Final mission structure
Your final mission structure, assuming you added all required scripts from assets package should look somewhat like this:
```
.
└── Mission Folder/
    └── pictures/
        ├── main.paa
        ├── author.paa
        └── box.paa
    └── sounds/
        └── clear_hanger_area.ogg
    └── mission.sqm
    └── description.ext
    └── ambientsounds.sqf
    └── difficulty_enforcement.sqf
    └── garbage_cleanup.sqf
    └── init.sqf
    └── scaleHandler.sqf
    └── vehicleSpawner_handling.sqf
```
## Preview
![Preview image of article](https://i.imgur.com/YPGWpII.jpeg)