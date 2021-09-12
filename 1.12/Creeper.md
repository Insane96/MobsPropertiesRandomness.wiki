The creeper has some specific tags used only for them. Those _should_ work for other mods' creeper too if they inherited by the vanilla creeper.

## Creeper ("creeper")
That's a list of all the keys available for the creeper object, all the values are optional. The creeper object on a mob that's not a creeper will do nothing.
* **fuse**: min and max values that the creeper fuse (time in ticks to explode) will be set. Vanilla is 30
    * min: Minimum fuse time
    * max: Maximum fuse time (_optional_, if not specified will be equal to _min_)
* **explosion_radius**: min and max values for the creeper explosion power. Vanilla is 3
    * min: Minimum explosion power
    * max: Maximum explosion power (_optional_, if not specified will be equal to _min_)
* [**powered_chance** (Object)](https://github.com/Insane-96/MobsPropertiesRandomness/wiki/Chance): percentage chance to the creeper begin powered on spawn. Can be modified by difficulty (world difficulty multiplies the chance by 0.5 in easy, 1.0 in normal and 2.0 in hard, or by local difficulty)

## Example

This example make creeper explode between 1 _(20 ticks)_ and 2 _(40)_ seconds, instead of normal 1.5 _(30)_. Have between 2 and 4 explosion power and have 5% chance to spawn powered.
```json
{
	"mob_id": "minecraft:creeper",
	"creeper": {
		"fuse": {
            "min": 20,
            "max": 40
        },
        "explosion_radius": {
            "min": 2,
            "max": 4
        },
        "powered_chance": {
            "amount": 5
        }
	}
}
```