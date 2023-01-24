Creepers have some specific modifiable properties, like charged chance or fuse duration.  
Those _should_ work for other mods' creepers too if they inherit the vanilla creeper.

## Creeper
That's a list of all the keys available for the `creeper` object, all the values are optional. The creeper object on a mob that's not a creeper will do nothing.
* **`creeper`**
    * **`fuse`**: [Range Object](https://github.com/Insane96/MobsPropertiesRandomness/wiki/[Version-4.0]-Range) that changes creepers' fuse (time in ticks to explode). Vanilla is 30.
    * **`explosion_radius`**: [Range Object](https://github.com/Insane96/MobsPropertiesRandomness/wiki/[Version-4.0]-Range) that changes creepers' explosion power. Vanilla is 3.
    * **`powered_chance`**: [Modifiable Value Object](https://github.com/Insane96/MobsPropertiesRandomness/wiki/[Version-4.0]-Modifiable-Value) percentage chance (between 0 and 1) for the creeper being charged on spawn.
    * **`fire_chance`**: [Modifiable Value Object](https://github.com/Insane96/MobsPropertiesRandomness/wiki/[Version-4.0]-Modifiable-Value) percentage chance (between 0 and 1) for the creeper to generate fire on explosion
    
## Example
This example makes creeper:
* Explode between 1 and 2 seconds _(20 and 40 ticks)_ or between 15 and 35 ticks in hard, instead of normal 1.5 secs _(30 ticks)_.  
* Have between 2 and 4 explosion power.  
* Have 5% chance to spawn charged and 5% chance for the explosion to generate fire.

```json
{
    "mob_id": "minecraft:creeper",
    "creeper": {
        "fuse": {
            "min": 20,
            "max": 40,
            "difficulty_modifier": {
                "operation": "add",
                "hard": -5
            }
        },
        "explosion_radius": {
            "min": 2,
            "max": 4
        },
        "powered_chance": 0.05,
        "fire_chance": 0.05
    }
}
```