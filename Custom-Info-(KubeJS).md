# KubeJS Integration

Reimagined World Select supports integration with KubeJS, allowing you to display custom information directly inside the world select screen.

The mod supports nearly unlimited count of vars.

_(Note: in RWS 1.1.0 max var count is 6, in 1.0.0 is 3.)_

Each custom line in the config can independently use data from:

- the world
- the current player

---

## Importing the API

Start your KubeJS script with:

    const RWS = Java.loadClass('com.inf2z.reimagined_world_selection.api.WorldSelectionAPI')

Note: In RWS v1.3.1 API file path was changed, it should look like:

    const RWS = Java.loadClass('com.inf2z.reimagined_world_select.api.RWSCustomInfoAPI')

---

## Storage Types

Most methods use a storageType argument.

Available values:

- "world" → saves data for the entire save/world
- "player" → saves data for the current player only

Examples:

    RWS.updateVar(1, "world", "42")
    RWS.updateVar(2, "player", "Mage")

---

## Variable Modes

Every custom line has a mode in the config.

### VALUE

Displays the value exactly as it is stored.

Example:
- stored value: "Knight"
- shown value: Knight

### BOOLEAN

Interprets the value as a number:
- value <= 0 → False
- value >= 1 → True

Example:
- stored value: "1" → True
- stored value: "0" → False

### ON_OFF

Interprets the value as a number:
- value <= 0 → OFF
- value >= 1 → ON

Example:
- stored value: "1" → ON
- stored value: "0" → OFF

---

## Available Methods

### RWS.updateVar(lineNumber, storageType, value)

Sets a variable to a specific value.

Example:

    RWS.updateVar(1, "world", "125")
    RWS.updateVar(2, "player", "Wizard")

### RWS.addValue(lineNumber, storageType, amount)

Adds a numeric value to the current variable.

If the current variable is not a valid number, it is treated as 0.

Example:

    RWS.addValue(1, "world", 5)
    RWS.addValue(2, "player", 1)

### RWS.resetVar(lineNumber, storageType)

Resets the variable to 0.

Example:

    RWS.resetVar(1, "world")
    RWS.resetVar(2, "player")

### RWS.getString(lineNumber, storageType)

Returns the variable as a string.

Example:

    let text = RWS.getString(2, "player")

### RWS.getNumber(lineNumber, storageType)

Returns the variable as a number.

If the stored value is not numeric, it returns 0.

Example:

    let count = RWS.getNumber(1, "world")

### RWS.freeze(lineNumber, storageType)

Freezes the variable.

A frozen variable ignores updates until it is unfrozen.

Example:

    RWS.freeze(1, "world")
    RWS.freeze(2, "player")

### RWS.unfreeze(lineNumber, storageType)

Unfreezes the variable.

Example:

    RWS.unfreeze(1, "world")
    RWS.unfreeze(2, "player")

### RWS.saveCurrentTo(storageType, var1, var2, var3, var4, var5, var6)

Saves multiple values at once.

Example:

    RWS.saveCurrentTo("world", "10", "20", "30", "40", "50", "60")
    RWS.saveCurrentTo("player", "Mage", "12", "1", "", "", "")

---

## Legacy Methods

Older world-based methods are still supported.

### RWS.saveCurrent(var1, var2, var3)

Saves the first 3 variables to "world" storage.

Example:

    RWS.saveCurrent("1", "2", "3")

### RWS.saveCurrentExtended(var1, var2, var3, var4, var5, var6)

Saves all 6 variables to "world" storage.

Example:

    RWS.saveCurrentExtended("1", "2", "3", "4", "5", "6")

---

## Config Setup

Each custom line has the following config options:

- Label → the text shown before the value
- Format → how the value is inserted
- Mode → VALUE / BOOLEAN / ON_OFF
- Source → WORLD / PLAYER

Example:

- Label: Kills
- Format: %var% mobs
- Mode: VALUE
- Source: WORLD

Displayed result:

    Kills: 27 mobs

---

## Example: World Kill Counter

Example KubeJS code:

    const RWS = Java.loadClass('com.inf2z.reimagined_world_selection.api.WorldSelectionAPI')
    RWS.addValue(1, "world", 1)

Config:
- Custom Line 1 Label: Kills
- Custom Line 1 Format: %var% mobs
- Custom Line 1 Mode: VALUE
- Custom Line 1 Source: WORLD

---

## Example: Player Class

Example KubeJS code:

    const RWS = Java.loadClass('com.inf2z.reimagined_world_selection.api.WorldSelectionAPI')
    RWS.updateVar(2, "player", "Paladin")

Config:
- Custom Line 2 Label: Class
- Custom Line 2 Format: %var%
- Custom Line 2 Mode: VALUE
- Custom Line 2 Source: PLAYER

Displayed result:

    Class: Paladin

---

## Example: BOOLEAN / ON_OFF

Example KubeJS code:

    const RWS = Java.loadClass('com.inf2z.reimagined_world_selection.api.WorldSelectionAPI')
    RWS.updateVar(3, "player", "1")
    RWS.updateVar(4, "player", "0")

Config examples:

Line 3:
- Label: Hardcore Challenge
- Format: %var%
- Mode: BOOLEAN
- Source: PLAYER

Result:

    Hardcore Challenge: True

Line 4:
- Label: Quest Active
- Format: %var%
- Mode: ON_OFF
- Source: PLAYER

Result:

    Quest Active: OFF

---

## Where Data Is Stored

### World storage

    saves/<world>/reimagined_vars.json

### Player storage

    saves/<world>/reimagined_player_vars/<player-uuid>.json

---

## Important Notes

- World data is shared for the entire save.
- Player data is unique for the current player.
- Each custom line can choose its own source independently.
- Frozen variables cannot be changed until unfrozen.
- If a numeric method reads text, it will treat it as 0.