You can change mobs equipment by using the object "equipment".

## Simple Example

This example will make _zombies_ have _15% chance_ to spawn with iron or diamond helmet, with iron begin more common than diamond.
```json
{
    "mob_id": "minecraft:zombie",
    "equipment": {
        "head": {
            "chance": {
                "amount": 15
            },
            "items": [
                {
                    "id": "minecraft:iron_helmet",
                    "weight": 5
                },
                {
                    "id": "minecraft:diamond_helmet",
                    "weight": 2
                }
            ]
        }
    }
}
```

## Equipment ("equipment")
That's a list of all the keys available for the attribute object, if (_optional_) is not present then the key is REQUIRED.
* **head**/**chest**/**legs**/**feets**/**hand**/**offhand**: the equipment slot
    * [**chance** (Object)](https://github.com/Insane-96/MobsPropertiesRandomness/wiki/Chance): percentage chance to set the item to the above slot.
    * **items**: An array with all the possible items to apply to the above slot
        * **id**: the item id
        * **weight**: determines how often this item will be chosen out of all the items in the array. Items with higher weights will be used more often (chance is _this item weight ⁄ total of all considered items' weights_)
        * **enchantments**: an array of the enchantments that will apply to the item
            * [**chance** (Object)](https://github.com/Insane-96/MobsPropertiesRandomness/wiki/Chance): chance to apply this enchantment.
            * **id**: enchantment id
            * **level**: enchantment min and max level
                * **min**: minimum level of the enchantment
                * **max**: maximum level of the enchantment (optional, if omitted will be equal to _min_)

## Example

This example gives .
```json
{
	"mob_id": "minecraft:zombie",
	"attributes": [
		{
			"id": "generic.movementSpeed",
			"modifier": {
                "min": 0,
                "max": 15
            }
		},
		{
			"id": "generic.maxHealth",
			"modifier": {
                "min": 20,
                "max": 20
            },
            "is_flat": true
		},
		{
			"id": "generic.followRange",
			"modifier": {
                "min": 10,
                "max": 20
            },
            "affected_by_difficulty": true
		}
	]
}
```