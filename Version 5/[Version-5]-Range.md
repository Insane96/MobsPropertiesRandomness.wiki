An extension of [[Modifiable Value|[Version-5]-Modifiable-Value]] that has a min and max value.

* **`min`**: (Number) minimum value. `value` is an alias
* **`max`**: (Number) maximum value. Can be omitted and will be equal to min
* **`bias`** ("min", "max", "middle") if the number generated should be biased to min, max or the middle of the range
* **`round`**: the decimal places to round "value" to after applying modifiers. Won't round if omitted
* **`modifiers`**: A list of modifiers
* **`modifiers_behaviour`**: (String) Defines how modifiers behave:
    * "both" (default): Modifiers will affect both min and max
    * "min_only"
    * "max_only"

So, this:
```json
"range": 10
```
equals to:
```json
"range": {
    "value": 10
}
```
which equals to:
```json
"range": {
    "min": 10,
    "max": 10
}
```

Refer to [[Modifiable Value|[Version-5]-Modifiable-Value]] for modifiers

This examples gives the target potion effect between I and II, increased to III ~ IV if it's day time
```json
{
    "property": "potion_effect",
    "effect": "minecraft:speed",
    "amplifier": {
        "min": 0,
        "max": 1,
        "modifiers": [
            {
                "modifier": "condition",
                "operation": "add",
                "value": 2,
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