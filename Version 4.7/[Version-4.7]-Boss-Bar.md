## Boss Bar
* **`color`**: (String) Defaults to "white". The color of the boss bar (#notes)
* **`type`**: (String) Defaults to "progress". The style of boss bar (#notes)
* **`darken_screen`**: (Boolean) If true, the boss bar will darken the screen (like vanilla Wither Boss)
* **`range`**: (Number) Defaults to 40. The range from the mob at which the boss bar will be visible

## Notes
Refer to https://minecraft.fandom.com/wiki/Commands/bossbar for colors, and styles.  
Boss bars can only be used in presets.

## Example
```json
{
    "potion_effects": [
        {
            "id": "minecraft:speed",
            "amplifier": {
                "value": 2
            }
        }
    ],
    "custom_name": {
        "overrides": [
            "Fast Creeper"
        ]
    },
    "boss_bar": {
        "color": "green",
        "type": "notched_20"
    }
}
```
