Properties can be applied to mobs or with events.

Each property is an object, defining the property type, the relative options and a list of conditions if the property should be applied.
* **`property`**: (String) the property type
* **`conditions`**: (([[Conditions|[Version-5]-Conditions]]) list)
* ... any other property options

```json
{
    "property": "namespace:property",
    "property_option": true,
    "conditions": [
        
    ]
}
```

Each integrated property is in the `mpr` namespace which can be omitted when writing them  
`"property": "potion_effect"` is the same as `"property": "mpr:potion_effect"`

# Available properties
All the keys are required unless default values are specified

* [Potion Effect](#mprpotion_effect) 
* [Attribute Modifier](#mprattribute_modifier)
* [Custom Name](#mprcustom_name)
* [Silent](#mprsilent)
* [Experience Multiplier](#mprexperience_multiplier)
* [Loot Table](#mprloot_table)
* [Effect Immunity](#mpreffect_immunity)
* [Team](#mprteam)
* [Set NBT](#mprset_nbt)
* [Set Raw NBT](#mprset_raw_nbt)
* [Equipment](#mprequipment)
* [Boss Bar](#mprboss_bar)
* [Play Sound](#mprplay_sound)
* [Fire](#mprfire)
* [Freeze](#mprfreeze)
* [Heal](#mprheal)
* [Scale](#mprscale)
* [Event](#mprevent)
* [Presets](#mprpresets)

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
* **`overrides`**: (String list) of custom names to apply to the mob. Optional
* **`prefixes`**: (String list) of prefixes to prepend to the mob's name. Works with `override`. Optional
* **`suffixes`**: (String list) of suffixes to append to the mob's name. Works with `override`. Optional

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

## mpr:loot_table
* **`loot_tables`**: (Resource Location list with weight)
  * One Weighted Loot Table
    * **`loot_table`**: (Resource Location) of the loot table to apply to the target
    * **`weight`**: ([[Modifiable Value Object|[Version-5]-Modifiable-Value]]) weight of the loot table. Defaults to 1

This example makes the target get either the zombie (25% chance) or skeleton (75% chance) loot table
```json
{
    "property": "loot_table",
    "loot_tables": [
        {
            "loot_table": "minecraft:entities/zombie",
            "weight": 1
        },
        {
            "loot_table": "minecraft:entities/skeleton",
            "weight": 3
        }
    ]
}
```

## mpr:effect_immunity
* **`effects`**: (Resource Location List) of effects that the target should be immune to

This example makes the target immune to the poison effect
```json
{
    "property": "effect_immunity",
    "effects": ["minecraft:poison"]
}
```

## mpr:team
* **`team`**: (String) the scoreboard team where to add the target

This example makes the target join the team "red"
```json
{
    "property": "team",
    "team": "red"
}
```

## mpr:set_nbt
* **`path`**: (String) path to the nbt tag
* **`type`**: (String) type of the nbt tag. Valid values are "double", "integer", "boolean"
* **`value`**: ([[Range Object|[Version-5]-Range]]) representing the min and max possible value of the nbt tag for "double" and "integer" types, a chance to be true for "boolean" types

This example makes sets the target absorption between 10 and 20
```json
{
    "property": "set_nbt",
    "path": "AbsorptionAmount",
    "type": "double",
    "value": {
        "min": 10,
        "max": 20
    }
}
```

## mpr:set_raw_nbt
* **`nbt`**: (String) representing the raw nbt of the target. Will be applied to the target on spawn

This example makes the target have 20 absorption
```json
{
    "property": "set_raw_nbt",
    "nbt": "{AbsorptionAmount:20}"
}
```

## mpr:equipment
* **`slot`**: (String) the equipment slot. Valid values are "head", "chest", "legs", "feet", "mainhand", "offhand"
* **`items`**: (Items List) that can be applied to the target on spawn
  * One Item
    * **`item`** (Resource Location) item id
    * **`weight`**: ([[Modifiable Value Object|[Version-5]-Modifiable-Value]]) weight of the item. Defaults to 1
    * **`functions`**: ([[Functions|[Version-5]-Functions]] list) to apply to the chosen item
* **`loot_tables`**: (Resource Location list with weight) to pick an item from if items is empty or no item from `items` can be applied
    * One Weighted Loot Table
        * **`loot_table`**: (Resource Location) of the loot table to apply to the target
        * **`weight`**: ([[Modifiable Value Object|[Version-5]-Modifiable-Value]]) weight of the loot table. Defaults to 1
* **`functions`**: ([[Functions|[Version-5]-Functions]] list) to apply to the chosen item

This example makes the target have an iron helmet with a random level I enchantment
```json
{
    "property": "equipment",
    "slot": "head",
    "items": [
        {
            "item": "minecraft:iron_helmet",
            "functions": [
                {
                    "function": "enchant",
                    "type": "random",
                    "lvl": 1
                }
            ]
        }
    ]
}
```

## mpr:boss_bar
* **`color`**: (String) The color of the boss bar. Defaults to "white"
* **`type`**: (String) The style of boss bar. Defaults to "progress"
* **`darken_screen`**: (Boolean) If true, the boss bar will darken the screen (like vanilla Wither Boss). Defaults to false
* **`range`**: (Integer) The range from the mob at which the boss bar will be visible. Defaults to 48

Refer to https://minecraft.wiki/w/Commands/bossbar#Syntax for colors, and styles.

This example makes the target have a yellow boss bar with the notched_10 style
```json
{
    "property": "boss_bar",
    "color": "yellow",
    "type": "notched_10"
}
```

## mpr:play_sound
* **`sound`**: (Resource Location) of the sound to play
* **`volume`**: ([[Range Object|[Version-5]-Range]]) volume of the sound. Defaults to 1
* **`pitch`**: ([[Range Object|[Version-5]-Range]]) pitch of the sound. Defaults to 1

This example makes the target play the anvil land sound with a random pitch
```json
{
    "property": "play_sound",
    "sound": "minecraft:block.anvil.land",
    "volume": 2,
    "pitch": {
        "min": 1,
        "max": 2 
    }
}
```

### mpr:fire
* **`seconds_on_fire`**: ([[Range Object|[Version-5]-Range]]) seconds the target should be set on fire for
* **`additive`**: (Boolean) if true, `seconds_on_fire` will accumulate each property apply. Defaults to false

This example makes the target on fire for 5 seconds
```json
{
    "property": "fire",
    "seconds_on_fire": 5
}
```

### mpr:freeze
* **`seconds_frozen`**: ([[Range Object|[Version-5]-Range]]) seconds the target should be frozen for
* **`additive`**: (Boolean) if true, `seconds_frozen` will accumulate each property apply. Defaults to false

This example makes the target frozen for 5 seconds (actually less due to how freeze works)
```json
{
    "property": "freeze",
    "seconds_frozen": 5
}
```

### mpr:heal
* **`amount`**: ([[Range Object|[Version-5]-Range]]) amount of healing for the target

This example makes the target heal 5 health
```json
{
    "property": "heal",
    "amount": 5
}
```

### mpr:scale
Requires Pehkui mod
* **`scale`**: ([[Range Object|[Version-5]-Range]]) scale to apply to the defined scale types
* **`scale_types`**: (String list) list of resource locations containing the scale types to change. All the scale types in the list will have the same `scale` applied to them
* **`operation`**: (String) operation to apply to the scale. Valid values are "set" and "add" and "multiply"

This example makes the target be 50% bigger
```json
{
    "property": "scale",
    "scale": 1.5,
    "scale_types": [
        "pehkui:base"
    ],
    "operation": "set"
}
```


### mpr:event
Special Property, check [[Events|[Version-5]-Events]]

### mpr:presets
Special Property, check [[Presets|[Version-5]-Presets]]