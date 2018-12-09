You can add potion effects by using the object array "potion_effects".

## Simple Example

This example will make _creepers_ have _15% chance_ to get _Resistance I_ on spawn.
```json
{
	"mob_id": "minecraft:creeper",
	"potion_effects": [
		{
			"mob_id": "minecraft:resistance",
			"chance": 15.0,
			"amplifier": {
                "min": 0,
                "max": 0
            }
		}
	]
}
```

## Potion Effect ("potion_effects")
That's a list of all the keys available for the potion_effect object, if (optional) is not present then the key is REQUIRED.
* **id**: id of the potion effect
* **chance**: percentage chance to apply the potion effect
* **chance_with_difficulty**: (Object) percentage chance to apply the potion effect, modified by difficulty (world difficulty multiplies the chance by 0.5 in easy, 1.0 in normal and 2.0 in hard, or by local difficulty) (if this and _chance_ are present, _chance_ will be ignored.
    * **chance**: percentage chance to apply the potion effect (**required**)
    * **is_local_difficulty**: (true/false) if the chance should be multiplied by the [local difficulty](https://minecraft.gamepedia.com/Difficulty#Regional_difficulty), instead of Easy (x0.5), Normal (x1.0) or Hard (x2.0). (_optional_, defaults to false)
    * **multiplier**: multiplier for the difficulty, or local difficulty (_optional_, defaults to 1.0)
* **amplifier**: min and max values for the potion effect level. Remember that levels start from 0, so amplifier 0 is potion effect level 1, amplifier 1 = potion level 2, etc. (
    * **min**: min potion level 
    * **max**: max potion level, inclusive (can be equal to _min_)
* **ambient**: (true/false) should particles be barely visible, like the ones you get from the beacon effects (_optional_, defaults to false)
* **hide_particles**: (true/false) should particles be hidden? (_optional_, defaults to false)

## Example

This example gives Regeneration from I to II to Creepers, while particles are barely visible. Plus 15% chance to give them Resistance I while particles will not be visible. Plus 7.5%/15%/30% (in Easy/Normal/Hard) chance to get Speed I. Plus 30% multiplied by local difficulty, multiplied by 2, chance to get Fire Resistance.
```json
{
	"mob_id": "minecraft:creeper",
	"potion_effects": [
		{
			"id": "minecraft:regeneration",
			"chance": 100.0,
			"amplifier": {
				"min": 0,
				"max": 1
			},
			"ambient": true
		},
		{
			"id": "minecraft:resistance",
			"chance": 15.0,
			"amplifier": 0,
			"hide_particles": false
		},
		{
			"id": "minecraft:speed",
			"chance_with_difficulty": {
				"chance": 15.0
			},
			"amplifier": 0
		},
		{
			"id": "minecraft:fire_resistance",
			"chance_with_difficulty": {
				"chance": 30.0,
				"is_local_difficulty": true,
				"multiplier": 2.0
			},
			"amplifier": 0
		}
	]
}
```