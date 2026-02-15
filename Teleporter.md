## Basic

Thes scripts add an action to an object to teleport players to a different position. Change `door_exit` to the variable name of whatever object players should be teleported to. You can change the `"Teleport"` text to whatever makes sense, like "Open Door" or "Use Elevator", etc. To change which way the player is facing, rotate whatever object you're using as the exit.

**These can be placed into an object's init box.**

```sqf
this addAction ["Teleport", {
    params ["", "_caller"];
    _caller setPosASL (getPosASL door_exit);
    _caller setDir (getDir door_exit);
}, nil, 1.5, true, true, "", "true", 5];
```

## Fade In/Out with Sound
Author: DartRuffian

Blacks out the player's screen and plays a door sound effect.

```sqf
this addAction ["Teleport", {
    params ["_door", "_caller"];

    titleText ["", "BLACK OUT"];
    playSound3D ["\ls\core\addons\sounds\props\door_open.wss", _door];

    [{
        params ["_caller", "_target"];
        _caller setDir (getDir _target);
        _caller setPosASL (getPosASL _target);

        [{
            titleText ["", "BLACK IN"];
            playSound3D ["\ls\core\addons\sounds\props\door_close.wss", _this];
        }, _caller, 1] call CBA_fnc_waitAndExecute;
    }, [_caller, door_exit], 1] call CBA_fnc_waitAndExecute;
}, nil, 1.5, true, true, "", "true", 5];
```