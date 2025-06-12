Properties can be applied to mobs on spawn or with events.

Each property is an object, defining the property type, the relative options and a list of conditions if the property should be applied.

```json
{
    "property": "namespace:property",
    "property_option": true,
    "conditions": [
        
    ]
}
```

Each property is in the mpr namespace which can be omitted when writing them  
`"property": "potion_effect"` is the same as `"property": "mpr:potion_effect"`

# Available properties
All the keys are required unless default values are specified

* [[Potion Effect|#mpr:potion_effect]]

## mpr:potion_effect
* **`effect`**: (Resource location) id of the potion effect
* **`amplifier`**: ([[Range Object|[Version-5]-Range]]) representing the min and max possible levels that the potion effect can have. Remember that levels start from 0, so amplifier 0 is potion effect level I, amplifier 1 = potion level II, etc. Defaults to I
* **`duration`**: ([[Range Object|[Version-5]-Range]]) representing the duration (in seconds) of the potion effect. Mostly used for mostly useful for events. Defaults to infinite duration
* **`stack_duration`**: (Boolean) If true the duration will be added to the current duration. Defaults to false
* **`ambient`**: (Boolean) If true particles will be like the ones from Beacons, partially transparent. Defaults to false
* **`hide_particles`**: (Boolean) If true particles will be hidden. Defaults to false

This examples gives to the target a random level between I and II of speed with hidden particles
```json
{
    "property": "potion_effect",
    "effect": "minecraft:speed",
    "amplifier": {
        "min": 0,
        "max": 1
    },
    "hide_particles": true
}
```

## mpr:attribute_modifier
* **`attribute`**: (Resource location) id of the attribute, [here's the ones available in vanilla minecraft](https://minecraft.wiki/w/Attribute).
* **`uuid`**: (String) uuid of the modifier. Multiple modifiers with the same UUID and attribute don't stack. Defaults to a random UUID.
* **`modifier_name`**: (String) The name to identify the modifier
* **`amount`**: ([[Range Object|[Version-5]-Range]]) representing the min and max possible modifier value of the attribute
* **`operation`**: The modifier attribute as vanilla minecraft defines. Valid values are "addition", "multiply_base", "multiply_total"

This example gives to the target between +0% and +100% more health
```json
{
    "property": "attribute_modifier",
    "attribute": "minecraft:generic.max_health",
    "modifier_name": "More health to target",
    "amount": {
        "min": 0,
        "max": 1
    },
    "operation": "multiply_base"
}
```

## mpr:custom_name
* **`overrides`**: (String list) of custom names to apply to the mob.
* **`prefixes`**: (String list) of prefixes to prepend to the mob's name. Works with `override`.
* **`suffixes`**: (String list) of suffixes to append to the mob's name. Works with `override`.

This example gives to the target the name "Creature" with the prefixes "Cool" or "Epic" (so "Cool Creature" or "Epic Creature")
```json
{
    "property": "custom_name",
    "overrides": "Creature",
    "prefixes": ["Cool", "Epic"]
}
```

## mpr:silent

This example gives to the target a 50% chance of being silent on spawn
```json
{
    "property": "silent",
    "conditions": [
        {
            "condition": "chance",
            "chance": 0.5
        }
    ]
}
```

## mpr:experience_multiplier
* **`multiplier`**: ([[Range Object|[Version-5]-Range]]) multiplier for experience dropped by the target. Multiple multipliers will overwrite each-other

This example makes the target drop between 100% and 150% experience (+0% ~ +50%)
```json
{
    "property": "experience_multiplier",
    "multiplier": {
        "min": 1,
        "max": 1.5
    }
}
```

## mpr: