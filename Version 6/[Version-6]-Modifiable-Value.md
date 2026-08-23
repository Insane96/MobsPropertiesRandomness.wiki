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
* [Difficulty](#mprdifficulty)
* [Deepness](#mprdeepness)
* [Time played](#mprtime_played)
* [Distance from spawn](#mprdistance_from_spawn)
* [Condition](#mprcondition)

## mpr:difficulty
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

## mpr:deepness
Change the value based on the y position of the target
* **`starting_amount`**: ([[Modifiable Value|[Version-6]-Modifiable-Value]]) flat value to add to the modifier. Can be omitted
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

## mpr:time_played
Change the value based on the time played
* **`amount_per_minutes`**: ([[Range Object|[Version-6]-Range]]) Each `minutes` played will increase the value to modify by this value
* **`minutes`**: ([[Modifiable Value|[Version-6]-Modifiable-Value]])
* **`cap`**: ([[Modifiable Value|[Version-6]-Modifiable-Value]]) The maximum value this modifier can reach. Can be omitted
* **`mode`**: (average|sum|nearest) average will make an average of the time played of the nearby players, sum will sum them all, nearest will take into account only the time played of the nearest player

This examples gives the target 10% chance to get effect, increased by 1% every 15 minutes played of the average of the nearby players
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
                "amount_per_minutes": 0.01,
                "minutes": 15,
                "mode": "average"
            }
        ]
    }
}
```

## mpr:distance_from_spawn
Change the value based on the distance from spawn
* **`amount_per_step`**: ([[Range Object|[Version-6]-Range]]) Each `step` blocks from spawn will increase the value to modify by this value.
* **`step`**: ([[Modifiable Value Object|[Version-6]-Modifiable-Value]])
* **`shift`**: ([[Modifiable Value Object|[Version-6]-Modifiable-Value]]) Shifts the distance from spawn by this value
* **`cap`**: ([[Modifiable Value Object|[Version-6]-Modifiable-Value]]) The maximum value this modifier can reach. Can be omitted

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
                "amount_per_step": 0.01,
                "step": 100
            }
        ]
    }
}
```

## mpr:condition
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