Shield generator type scripts, deletes specific objects when another object is killed. You can change the `shield1`, `shield2`, and `shield3` to the variable name(s) of objects you want to delete.

**These can be placed into an object's init box.**

## Basic
Author: DartRuffian

Deletes specific objects when a single object is killed.

```sqf
if (local this) then {
    private _code = { deleteVehicle [shield1, shield2, shield3]; };
    this addEventHandler ["Killed", _code];
    this addEventHandler ["Deleted", _code];
};
```

## Multiple Shield Generators
Author: DartRuffian

**This script uses a trigger, not an Eden init box.**

Uses multiple generators, requires all the generators to be destroyed before the shields go down. **This should be placed into a trigger**. Remember to set the interval to ~5 seconds and **enable the Server Only** option.

### Condition
```sqf
({ alive _x } count [shield_generator1, shield_generator2]) == 0;
```

### On Activation
```sqf
deleteVehicle [shield1, shield2, shield3];
```