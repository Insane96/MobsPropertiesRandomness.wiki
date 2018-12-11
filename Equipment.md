You can change mobs equipment by using the object "equipment".

## Simple Example

This example will make _zombies_ have _between 15% chance_ to spawn with iron or diamond helmet, with iron begin more common than diamond.
```json
{
	"mob_id": "minecraft:zombie",
	"equipment": {
		"head": {
			"chance": 15%,
            "items": [
                {
                    "id": "minecraft:iron_helmet"
                    "weight": 5
                },
                {
                    "id": "minecraft:diamond_helmet"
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
    * **chance**: percentage chance to set the item to the above slot
    * **chance_with_difficulty**: (Object) percentage chance to set the item to the above slot, modified by difficulty (world difficulty multiplies the chance by 0.5 in easy, 1.0 in normal and 2.0 in hard, or by local difficulty) (if this and _chance_ are present, _chance_ will be ignored).
        * **chance**: percentage chance to set the item to the above slot
        * **is_local_difficulty**: (true/false) if the chance should be multiplied by the [local difficulty](https://minecraft.gamepedia.com/Difficulty#Regional_difficulty), instead of Easy (x0.5), Normal (x1.0) or Hard (x2.0). (_optional_, defaults to false)
        * **multiplier**: multiplier for the difficulty, or local difficulty (_optional_, defaults to 1.0)
    * **items**: An array with all the possible items to apply to the above slot
        * **id**: the item id
        * **weight**: determines how often this item will be chosen out of all the items in the array. Items with higher weights will be used more often (chance is _this item weight⁄total of all considered items' weights_)
        * **enchantments**: 

## Example

This example gives from 0% to 15% more movement speed to Creepers. Plus 20 more health (10 hearts). Plus between 5%/10%/20% 
 and 10%/20%/40% (in Easy/Normal/Hard) more follow range.
```json
{
	"mob_id": "minecraft:creeper",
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