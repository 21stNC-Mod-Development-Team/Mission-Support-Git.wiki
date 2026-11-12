Scripts relating to displaying text and playing sound effects.

## Play Sound with Subtitles
This will play a given sound from `CfgSounds` (either defined in a mod or the mission), and also display subtitles with it. Vanilla has this functionality but the timing is inconsistent and changing later text will affect text before it, so we've made our own version to fix the logic.

### Config
There's two required parts, first off the sound config. You can read more on CfgSounds on the Arma 3 Wiki https://community.bistudio.com/wiki/Description.ext#CfgSounds.

The script also supports Structured Text, which allows for additional formatting such as text size, text color, images, etc. See https://community.bistudio.com/wiki/Structured_Text for more information
```cpp
class CfgSounds {
    class MySound {
        name = "My Sound Effect"; // Display name
        sound[] = { "path\to\sound.ogg", 1, 1, 100 }; // File, Volume (1-5), Pitch, Max distance (meters)
        titles[] = {}; // Vanilla subtitles, MUST be empty if using our script
        titlesStructured = 1; // Treat titles as Structured Text (1) or not (0) - Allows extra formatting
        NCA_titles[] = { // Custom subtitles, must be in format of {time1, text1, time2, text2}
            0, "Displayed immediately",
            5, "Displayed after 5 seconds",
            6, "" // Hides the text after 1 second
        };
    };
};
```

### Script
The second part is the script itself, you'd simply replace your call to `playSound` with this function.

**The function must be called from the server!** If not called from the server, the script will log an error message to your RPT (log file) and do nothing. This is to prevent mission makers accidentally playing sounds over top of each other by accidentally playing it once *for each* player. You can easily do this from a trigger marked "Server Only".
```sqf
"MySound" call NCA_core_fnc_playSoundWithTitles
```