The World Whitelist object is used to make properties apply only in certain dimensions / biomes.

## World Whitelist
* **`dimensions`**: (Resource Location list) of dimensions where the condition is fulfilled
* **`biomes`**: (Resource Location list) of biomes where the condition is fulfilled
* **`deepness`**: ([[Range Object|[Version-4.5]-Range]]) representing the min and max Y level where the condition is fulfilled
* **`moon_phases`**: (String list) Of moon phases where the condition is fulfilled
    * Valid values: "full_moon", "waning_gibbous", "last_quarter", "waning_crescent", "new_moon", "waxing_crescent", "first_quarter", "waxing_gibbous"

## Example
This example makes creeper that spawn in Deserts have Speed II and creepers that spawn in the Nether have Fire Resistance. Also creepers that spawn during full moons have resistance

```json
{
    "mob_id": "minecraft:creeper",
    "potion_effects": [
        {
            "id": "minecraft:speed",
            "amplifier": {
                "min": 1
            },
            "conditions": {
                "world": {
                    "biomes": [
                        "minecraft:desert"
                    ]
                }
            }
        },
        {
            "id": "minecraft:fire_resistance",
            "conditions": {
                "world": {
                    "dimensions": [
                        "minecraft:the_nether"
                    ]
                }
            }
        },
        {
            "id": "minecraft:resistance",
            "conditions": {
                "world": {
                    "moon_phases": [
                        "full_moon"
                    ]
                }
            }
        }
    ]
}
```