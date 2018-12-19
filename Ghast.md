The ghast has some specific tags used only for them. Those _should_ work for other mods' ghasts too if they inherited by the vanilla ghast.

## Ghast ("ghast")
That's a list of all the keys available for the ghast object, all the values are optional. The ghast object on a mob that's not a ghast will do nothing.
* **explosion_power**: min and max values for the ghast fireball explosion power. Vanilla is 1
    * min: Minimum explosion power
    * max: Maximum explosion power (_optional_, if not specified will be equal to _min_)

## Example

This example make ghast fireballs have between explosion power 1 and 2.
```json
{
	"mob_id": "minecraft:ghast",
	"ghast": {
        "explosion_power": {
            "min": 1,
            "max": 2
        }
	}
}
```