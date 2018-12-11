You can change mobs equipment by using the object "equipment".

## Simple Example

This example will make _zombies_ have _between 15% chance_ to spawn with iron or diamond helmet, with iron begin more common than diamond.
```json
{
	"mob_id": "minecraft:zombie",
	"equipment": {
		"head": {
			"chance": 15,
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
        * **enchanted_chance**: (Object) percentage chance to enchant the item by level or with set enchantments. Can be modified by difficulty (world difficulty multiplies the chance by 0.5 in easy, 1.0 in normal and 2.0 in hard, or by local difficulty).
        * **enchantments**: an array of the enchantments that can apply to the item
            * **id**: enchantment id
            * **level**: enchantment level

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