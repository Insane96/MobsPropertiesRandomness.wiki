You can change mobs attributes by using the object array "attributes".

## Simple Example

This example will make _creepers_ have _between 15% and 30% more health_ on spawn.
```json
{
    "mob_id": "minecraft:creeper",
    "attributes": [
        {
            "id": "generic.maxHealth",
            "modifier": {
                "min": 15,
                "max": 30
            }
        }
    ]
}
```

## Attribute ("attributes")
That's a list of all the keys available for the attribute object, if (_optional_) is not present then the key is REQUIRED.
* **id**: id of the attribute, [those are available as vanilla minecraft](https://minecraft.gamepedia.com/Attribute#Attributes_available_on_all_living_entities)
* **modifier**: (Object) min and max values for the increase / decrease of the attribute
    * **min**: minimum percentage of increase / decrease of the attribute value
    * **max**: maximum percentage of increase / decrease of the attribute value (optional, if omitted will be equal to min)
* **is_flat**: True if _min_ and _max_ values will be treated as flat values to set as new attribute and not percentages (_optional_, defaults to false)
* **affected_by_difficulty**: true if _min_ and _max_ values should be multiplied by difficulty (0.5 in easy, 1.0 in normal and 2.0 in hard) or local difficulty (_optional_, defaults to false if _difficulty_ is not present, true otherwise)
* **difficulty**: (Object) tags to change how the difficulty behaves on the values. (_optional_)
    * **affects_max_only**: If true, only the _max_ value will be affected by the difficulty (_optional_, defaults to false)
    * **is_local_difficulty**: (true/false) if the chance should be multiplied by the [local difficulty](https://minecraft.gamepedia.com/Difficulty#Regional_difficulty), instead of Easy (x0.5), Normal (x1.0) or Hard (x2.0) (by default, those multiplicative values can be changed globally in the config). (_optional_, defaults to false)
    * **multiplier**: multiplier for the difficulty, or local difficulty (_optional_, defaults to 1.0)
* **dimensions**: a list of dimensions ids (0 = overworld, -1 = nether, 1 = end) where this attribute modifier should be applied. (_optional_, if omitted the attribute modifier will be applied no matter in what dimension)

## Example

This example gives from 0% to 15% more movement speed to Creepers. Sets his health to 40 (20 hearts). Plus between 5%/10%/20% 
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
                "min": 40,
                "max": 40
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