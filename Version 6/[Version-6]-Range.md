An extension of [[Modifiable Value|[Version-6]-Modifiable-Value]] that has a min and max value.

* **`min`**: ([[Modifiable Value|[Version-6]-Modifiable-Value]]) minimum value. `value` is an alias
* **`max`**: ([[Modifiable Value|[Version-6]-Modifiable-Value]]) maximum value. Can be omitted and will be equal to min
* **`bias`** ("min", "max", "middle") if the number generated should be biased to min, max or the middle of the range
* **`round`**: the decimal places to round the final random value to (after applying modifiers). Every possible rounded value has the same chance. Won't round if omitted
* **`modifiers`**: A list of modifiers

For simple numbers, the object can be omitted:
```json
{
    "range": 10
}
```
equals to:
```json
{
    "range": {
        "value": 10
    }
}
```
which equals to:
```json
{
    "range": {
        "min": 10,
        "max": 10
    }
}
```

This example gives a random integer between 1 and 5 (1, 2, 3, 4 or 5)
```json
{
    "range": {
        "min": 1,
        "max": 5,
        "round": 0
    }
}
```

Integer values (e.g. `potion_effect` `amplifier`, `set_count`, `nbt` with `integer`/`boolean` type) can roll any integer between `min` and `max`, both included.

Refer to [[Modifiable Value|[Version-6]-Modifiable-Value]] for modifiers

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