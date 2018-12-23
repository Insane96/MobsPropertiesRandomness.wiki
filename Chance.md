The chance object is used to set the percentage chance from something to happen, e.g. enchant an item or apply a potion effect.

## Chance
* **chance**: (Object) percentage chance to do something. Can be modified by difficulty (world difficulty multiplies the chance by 0.5 in easy, 1.0 in normal and 2.0 in hard, or by local difficulty).
    * **amount**: percentage chance to do something.
    * **affected_by_difficulty**: if the chance should be affected by difficulty or local difficulty (_optional_, defaults to false, but if is_local_difficulty is true and this is omitted, this will default to true)
    * **is_local_difficulty**: (true/false) if the chance should be multiplied by the [local difficulty](https://minecraft.gamepedia.com/Difficulty#Regional_difficulty), instead of Easy (x0.5), Normal (x1.0) or Hard (x2.0) (by default, those values can be changed globally in the config). (_optional_, defaults to false)
    * **multiplier**: multiplier for the difficulty, or local difficulty (_optional_, defaults to 1.0)

## Example
```json
{
	"mob_id": "minecraft:zombie",
	"potion_effects": [
		{
			"id": "minecraft:fire_resistance",
			"chance": {
				"amount": 30.0,
                "affected_by_difficulty": true,
				"is_local_difficulty": true,
				"multiplier": 1.5
			},
			"amplifier": 0
		}
	]
}
```