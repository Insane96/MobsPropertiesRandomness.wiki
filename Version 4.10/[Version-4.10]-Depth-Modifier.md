## Depth Modifier (Inherits from [[Modifier|[Version-4.10]-Modifier]])
* **`amount_per_step`**: ([[Modifiable Value Object|[Version-4.10]-Modifiable-Value]]) Each `step` blocks below `starting_y` will increase the value to modify by this value.
* **`step`**: ([[Modifiable Value Object|[Version-4.10]-Modifiable-Value]])
* **`starting_y`**: ([[Modifiable Value Object|[Version-4.10]-Modifiable-Value]])

## Notes
If `operation` is "multiply" the result is treated as a percentage increase, the formula is  
`value * (1 + (distance_below_starting_y / step) * amount_per_step)`  
Else if `operation` is "add" the result is added to the value, the formula is  
`value + ((distance_below_starting_y / step) * amount_per_step)`

## Example
With this example, Creepers have 10% chance to spawn with Speed I, increased by 2% flat every 16 blocks below y=64. So if a creeper spawns at y=16, the chance for Speed I to apply will be 0.10 + ((48 / 16) * 0.02) = 0.10 + 0.06 = 16%
```json
{
    "mob_id": "minecraft:creeper",
    "potion_effects": [
        {
            "id": "minecraft:speed",
            "chance": {
                "value": 0.10,
                "depth_modifier": {
                    "operation": "add",
                    "amount_per_step": 0.02,
                    "step": 16,
                    "starting_y": 64
                }
            }
        }
    ]
}
```
Here instead, the amount of bonus health the creeper gets is 10 plus 20% more every 16 blocks below y=16. So if a creeper spawns at y=16, the bonus health applied will be 10 * (1 + (48 / 16) * 0.20) = 0.10 * 1.6 = 16
```json
{
    "mob_id": "minecraft:creeper",
    "attributes": [
        {
            "id": "minecraft:generic.max_health",
            "modifier_name": "More Health for Spiders",
            "amount": {
                "value": {
                    "value": 0.15,
                    "depth_modifier": {
                        "operation": "add",
                        "amount_per_step": 0.20,
                        "step": 100,
                        "starting_y": 64
                    }
                }
            },
            "operation": "multiply_base"
        }
    ]
}
```
