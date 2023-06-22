You can add potion effects by using the object array `potion_effects`.

## Potion Effect
* **`id`**: (Resource location) id of the potion effect. This is mandatory.
* **`amplifier`**: ([[Range Object|[Version-4.4]-Range]]) representing the min and max possible levels that the potion effect can have. Remember that levels start from 0, so amplifier 0 is potion effect level I, amplifier 1 = potion level II, etc. If omitted the effect will be level I
* **`chance`**: [Modifiable Value Object](https://github.com/Insane96/MobsPropertiesRandomness/wiki/[Version-4.4]-Modifiable-Value) rapresenting the percentage chance (between 0 and 1) to apply the effect. If omitted the effect will always be applied.
* **`duration`**: ([[Range Object|[Version-4.4]-Range]]) representing the duration (in seconds) of the potion effect. Mostly used for [[events|[Version-4.4]-Events]], if omitted will default to infinite duration
* **`ambient`**: (Boolean) If true particles will be like the ones from Beacons, barely visible. 
* **`hide_particles`**: (Boolean) If true particles will be hidden.
* **`conditions`**: ([[Conditions Object|[Version-4.4]-Conditions]])

## Notes
Potion effects with duration higher than 30 minutes on creepers will not generate a cloud on explosion

## Examples
Creepers have 15% chance to get Resistance I on spawn. (amplifier is omitted and defaults to I)
```json
{
    "mob_id": "minecraft:creeper",
    "potion_effects": [
        {
            "id": "minecraft:resistance",
            "chance": 0.15
        }
    ]
}
```

This example on endermen have:
* 15% chance to give Regeneration I to II, while particles are translucent (like the ones from Beacon effects). 
* 15% chance to give them Resistance I with hidden particles.
* 7.5%/15%/30% (in Easy/Normal/Hard) chance to get Speed I. 
* 30% chance to get Fire Resistance if the enderman spawns in the Nether.
```json
{
    "mob_id": "minecraft:enderman",
    "potion_effects": [
        {
            "id": "minecraft:regeneration",
            "chance": 0.15,
            "amplifier": {
                "min": 0,
                "max": 1
            },
            "ambient": true
        },
        {
            "id": "minecraft:resistance",
            "chance": 0.15,
            "hide_particles": true
        },
        {
            "id": "minecraft:speed",
            "chance": {
                "value": 0.15,
                "difficulty_modifier": {
                    "operation": "add",
                    "easy": -0.075,
                    "normal": 0,
                    "hard": 0.15
                }
            }
        },
        {
            "id": "minecraft:fire_resistance",
            "chance": 0.3,
            "amplifier": 0,
            "conditions": {
                "world": {
                    "dimensions": [
                        "minecraft:the_nether"
                    ]
                }
            }
        }
    ]
}
```