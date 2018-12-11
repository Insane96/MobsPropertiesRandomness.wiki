The creeper has some specific tags used only for them. Those _should_ work for other mods' creeper too if they inherited by the vanilla creeper.

## Creeper ("creeper")
That's a list of all the keys available for the creeper object, all the values are optional. The creeper object on a mob that's not a creeper will do nothing.
* **fuse**: min and max values that the creeper fuse (time in ticks to explode) will be set. Vanilla is 30
    * min: Minimum fuse time
    * max: Maximum fuse time (_optional_, if not specified will be equal to _min_)
* **explosion_radius**: min and max values for the creeper explosion power. Vanilla is 3
    * min: Minimum explosion power
    * max: Maximum explosion power (_optional_, if not specified will be equal to _min_)
* **powered_chance**: percentage chance for the creeper to be charged when spawns
* **powered_chance_with_difficulty**: (Object) percentage chance to apply the potion effect, modified by difficulty (world difficulty multiplies the chance by 0.5 in easy, 1.0 in normal and 2.0 in hard, or by local difficulty) (if this and chance are present, chance will be ignored).
    * **chance**: percentage chance to apply the potion effect
    * **is_local_difficulty**: (true/false) if the chance should be multiplied by the local difficulty, instead of Easy (x0.5), Normal (x1.0) or Hard (x2.0). (optional, defaults to false)
    * **multiplier**: multiplier for the difficulty, or local difficulty (optional, defaults to 1.0)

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
        "powered_chance": 5
	}
}
```