## Condition Modifier (Inherits from [[Modifier|[Version-4.11]-Modifier]])
* **`condition`**: ([[Conditions Object|[Version-4.11]-Conditions]]) The condition to be fulfilled
* **`amount`**: ([[Modifiable Value Object|[Version-4.11]-Modifiable-Value]]) The amount to apply if the condition is fulfilled

## Example
With this example, Creepers get Speed I on spawn, if the Ender Dragon has been defeated, they get Speed II.
```json
{
    "target": "minecraft:creeper",
    "potion_effects": [
        {
            "id": "minecraft:speed",
            "amplifier": {
                "value": 0,
                "condition_modifiers": [
                    {
                        "operation": "add",
                        "condition": {
                            "advancements_unlocked": [
                                {
                                    "advancements": [ "minecraft:end/kill_dragon" ],
                                    "player_mode": "any"
                                }
                            ]
                        },
                        "amount": 1
                    }
                ]
            }
        }
    ]
}
```
