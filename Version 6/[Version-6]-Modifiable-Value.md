Most of the values you set in properties are modifiable values, meaning they have the base value and modifiers can be applied to them.

Modifiable values can be either a simple numeric value or an object with the following keys:
* **`value`**: the value
* **`round`**: the decimal places to round "value" to after applying modifiers. Won't round if omitted
* **`modifiers`**: A list of modifiers

For simple numbers, the object can be omitted:
```json
{
    "modifiable_value": 10
}
```
equals to:
```json
{
    "modifiable_value": {
        "value": 10
    }
}
```

Simple round example. This will round the value to _8.3_:
```json
{
    "modifiable_value": {
        "value": 8.25,
        "round": 1
    }
}
```

# Modifiers
Each integrated modifier is in the `mobspropertiesrandomness` namespace which can be omitted when writing them  
`"modifier": "difficulty"` is the same as `"modifier": "mobspropertiesrandomness:difficulty"`

All modifiers have the following keys:
* **`operation`**: If the modifier should be additive or multiplicative on the value. Valid values are "add", "multiply"
* **`conditions`**: ([[Conditions List|[Version-6]-Conditions]])

Available modifiers:
* [Difficulty](#difficulty)
* [Deepness](#deepness)
* [Time played](#time_played)
* [Distance from spawn](#distance_from_spawn)
* [Condition](#condition)

## difficulty
Change value based on world difficulty
* **`easy`**: ([[Range Object|[Version-6]-Range]]) the modifier for easy difficulty. Can be omitted
* **`normal`**: ([[Range Object|[Version-6]-Range]]) the modifier for normal difficulty. Can be omitted
* **`hard`**: ([[Range Object|[Version-6]-Range]]) the modifier for hard difficulty. Can be omitted

This examples gives the target the level I potion effect in easy and normal, level II in hard
```json
{
    "property": "potion_effect",
    "effect": "minecraft:speed",
    "amplifier": {
        "value": 0,
        "modifiers": [
            {
                "modifier": "difficulty",
                "operation": "add",
                "hard": 1
            }
        ]
    }
}
```

## deepness
Change the value based on the y position of the target
* **`starting_amount`**: ([[Modifiable Value|[Version-6]-Modifiable-Value]]) flat value to add to the modifier. Defaults to 0 with `add` and 1 with `multiply` (so the value is unchanged above `starting_y`)
* **`amount_per_step`**: ([[Range Object|[Version-6]-Range]]) Each `step` blocks below `starting_y` will increase the value to modify by this value.
* **`step`**: ([[Modifiable Value|[Version-6]-Modifiable-Value]])
* **`starting_y`**: ([[Modifiable Value|[Version-6]-Modifiable-Value]])

This examples gives the target 10% chance to get effect, increased by 5% every 16 blocks below y=64 
```json
{
    "property": "potion_effect",
    "effect": "minecraft:speed",
    "amplifier": {
        "value": 0.1,
        "modifiers": [
            {
                "modifier": "deepness",
                "operation": "add",
                "amount_per_step": 0.05,
                "step": 16,
                "starting_y": 64
            }
        ]
    }
}
```

## time_played
Change the value based on the time played
* **`amount_per_hours`**: ([[Range Object|[Version-6]-Range]]) Each `hours` played will increase the value to modify by this value
* **`hours`**: ([[Modifiable Value|[Version-6]-Modifiable-Value]]) decimals are allowed (e.g. 0.25 for 15 minutes)
* **`cap`**: ([[Modifiable Value|[Version-6]-Modifiable-Value]]) The maximum value this modifier can reach. Can be omitted. With `multiply`, it limits only the increase (e.g. `cap: 0.5` = up to +50%)
* **`mode`**: (average|sum|nearest) average will make an average of the time played of the nearby players (in a 128 blocks radius), sum will sum them all, nearest will take into account only the time played of the nearest player

With `multiply` the value becomes `value * (1 + increase)`.

Before 6.2.0.0 this modifier used minutes (`amount_per_minutes` and `minutes`), now they're `amount_per_hours` and `hours`.

This examples gives the target 10% chance to get effect, increased by 1% every hour played of the average of the nearby players
```json
{
    "property": "potion_effect",
    "effect": "minecraft:speed",
    "amplifier": {
        "value": 0.1,
        "modifiers": [
            {
                "modifier": "time_played",
                "operation": "add",
                "amount_per_hours": 0.01,
                "hours": 1,
                "mode": "average"
            }
        ]
    }
}
```

## distance_from_spawn
Change the value based on the distance from spawn
* **`amount_per_blocks`**: ([[Range Object|[Version-6]-Range]]) Each `blocks` blocks from spawn will increase the value to modify by this value.
* **`blocks`**: ([[Modifiable Value Object|[Version-6]-Modifiable-Value]])
* **`shift`**: ([[Modifiable Value Object|[Version-6]-Modifiable-Value]]) Shifts the distance from spawn by this value. Defaults to 0
* **`cap`**: ([[Modifiable Value Object|[Version-6]-Modifiable-Value]]) The maximum value this modifier can reach. Can be omitted

With `multiply` the value becomes `value * (1 + increase)`. E.g. a chance of 0.5 with `amount_per_blocks: 1` and `blocks: 100`, 150 blocks from spawn, becomes `0.5 * (1 + 1.5)` = 1.25. At world spawn the value is unchanged.

This examples gives the target 10% chance to get effect, increased by 1% every 100 blocks from spawn
```json
{
    "property": "potion_effect",
    "effect": "minecraft:speed",
    "amplifier": {
        "value": 0.1,
        "modifiers": [
            {
                "modifier": "distance_from_spawn",
                "operation": "add",
                "amount_per_blocks": 0.01,
                "blocks": 100
            }
        ]
    }
}
```

## condition
Change the value based on conditions. Uses the `conditions` list mentioned in [modifier conditions](#modifiers)
* **`value`**: ([[Range Object|[Version-6]-Range]]) the modifier to apply if the conditions are met

This examples gives the target 10% chance to get effect, increased to 20% if it's day time
```json
{
    "property": "potion_effect",
    "effect": "minecraft:speed",
    "amplifier": {
        "value": 0.1,
        "modifiers": [
            {
                "modifier": "condition",
                "operation": "add",
                "value": 0.1,
                "conditions": [
                    {
                        "condition": "day_time",
                        "day_time": {
                            "min": 0,
                            "max": 12000 
                        }
                    }
                ]
            }
        ]
    }
}
```