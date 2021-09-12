The Item Attribute object is used to add attribute modifiers to mobs equipped items.

## Item Attribute
That's a list of all the keys available for the item attribute object, if (optional) is not present then the key is REQUIRED.
* **modifier**: the modifier name, modifiers with the same name do not stack (e.g. if I have a chestplate with the modifier "moreHealth" that gives 10 more health and leggings with the modifier "moreHealth" that give 15 more health, I'll not have 25 more health since the same is the same, I'll only have one of the two, so only 10 more health or 15 more health ... don't remember the order on which are applied, so who has the priority)
* **attribute_name**: the attribute to modify. [Those are the vanilla ones](https://minecraft.gamepedia.com/Attribute#Attributes_available_on_all_living_entities)
* **operation**: how the modifier will affect the attribute. Valid values are `addition`, `multiply_base`, `multiply_total`
* **amount**: min and max value possible for the modifier
    * **min**: minimum modifier value
    * **max**: maximum modifier value, (_optional_, if omitted will be equal to min)
* **id**: UUID of the modifier, (_optional_, if omitted a new random one will be generated)
* **slot**: slot to apply the modifier. Valid values are `MAINHAND`, `OFFHAND`, `HEAD`, `CHEST`, `LEGS`, `FEET`. (_optional_, if omitted will be set to the current Equipment slot) 

## Example
```json
{
	"mob_id": "minecraft:zombie",
	"equipment": {
        "head": {
            "chance": {
                "amount": 10
            },
            "items": [
                {
                    "id": "minecraft:leather_helmet",
                    "weight": 1,
                    "attributes": [
                        {
                            "modifier": "healtyHelmet",
                            "attribute_name": "generic.maxHealth",
                            "amount": {
                                "min": 10
                            },
                            "operation": "additive"
                        }
                    ]
                }
            ]
        }
    }
}
```