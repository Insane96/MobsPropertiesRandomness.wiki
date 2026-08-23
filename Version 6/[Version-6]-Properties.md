Properties can be applied to mobs or with events.

For the sake of this wiki, all the namespaces will use `mprwiki`.

Each property is an object, defining the property type, the relative options and a list of conditions if the property should be applied.
* **`property`**: (String) the property type
* **`conditions`**: (([[Conditions|[Version-6]-Conditions]]) list)
* ... any other property options

```json
{
    "property": "namespace:property",
    "property_option": true,
    "conditions": [
        
    ]
}
```

Each integrated property is in the `mobspropertiesrandomness` namespace which can be omitted when writing them  
`"property": "potion_effect"` is the same as `"property": "mobspropertiesrandomness:potion_effect"`

# Available properties
All the keys are required unless default values are specified

* [Attribute Modifier](#mprattribute_modifier)
* [Boss Bar](#mprboss_bar)
* [Custom Name](#mprcustom_name)
* [Damage](#mprdamage)
* [Damage Immunity](#mprdamage_immunity)
* [Despawn](#mprdespawn)
* [Effect Immunity](#mpreffect_immunity)
* [Equipment](#mprequipment)
  * [Set Count](#mprset_count)
  * [Set Drop Chance](#mprset_drop_chance)
  * [Set Component](#mprset_component)
  * [Add Attribute Modifier](#mpradd_attribute_modifier)
  * [Enchant](#mprenchant)
* [Event](#mprevent)
* [Experience Multiplier](#mprexperience_multiplier)
* [Fire](#mprfire)
* [Freeze](#mprfreeze)
* [Function](#mprfunction)
* [Heal](#mprheal)
* [Loot Table](#mprloot_table)
* [NBT](#mprnbt)
* [Play Sound](#mprplay_sound)
* [Potion Effect](#mprpotion_effect) 
* [Presets](#mprpresets)
* [Raw NBT](#mprraw_nbt)
* [Remove Attribute Modifiers](#mprremove_attribute_modifiers)
* [Remove Potion Effects](#mprremove_potion_effects)
* [Silent](#mprsilent)
* [Team](#mprteam)
* [Enhanced AI Change Data](#enhancedaichange_data)

## mpr:despawn
Useful if you want to prevent a mob from spawning or despawn it with an event

```json
{
    "property": "despawn"
}
```

## mpr:function
Runs an mcfunction as the `target` and at the `target` position
* **`function`**: (Resource Location) mcfunction executed 

This examples executes the data/mprwiki/function/spawn_particle.mcfunction
```json
{
    "property": "function",
    "function": "mprwiki:spawn_particle"
}
```

## mpr:damage
* **`amount`**: ([[Range Object|[Version-6]-Range]]) the amount of damage to apply
* **`damage_type`**: (Resource Location) the damage type for the damage. If omitted will be "minecraft:generic"

This examples damages the target for 2 fall damage
```json
{
    "property": "damage",
    "amount": 2,
    "damage_type": "minecraft:fall"
}
```

## mpr:potion_effect
* **`effect`**: (Resource location) id of the potion effect
* **`amplifier`**: ([Stackable Object](#stackable-object)) representing the min and max possible levels that the potion effect can have. Defaults to 1
* **`duration`**: ([Stackable Object](#stackable-object)) representing the duration (in seconds) of the potion effect. Mostly used for mostly useful for events. Defaults to infinite duration
* **`ambient`**: (Boolean) If true particles will be like the ones from Beacons, partially transparent. Defaults to false
* **`show_particles`**: (Boolean) If true particles will be hidden. Defaults to true

### Stackable Object
* **`value`**: ([[Range Object|[Version-6]-Range]])
* **`stack`**: (Boolean) If true the value will be summed to the current one. Defaults to false
* **`cap`**: ([[Range Object|[Version-6]-Range]]) min and max value that the `value` can reach. If the value exceeds the cap, it will be set to the cap. If omitted, the value can reach any value. Useless if `stack` is false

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
* **`id`**: (Resource location) Custom id of the modifier
* **`amount`**: ([[Range Object|[Version-6]-Range]]) representing the min and max possible modifier value of the attribute
* **`operation`**: The modifier attribute as vanilla minecraft defines. Valid values are "add_value", "add_multiplied_base", "add_multiplied_total"

This example gives to the target between +0% and +100% more health
```json
{
    "property": "attribute_modifier",
    "id": "mprwiki:more_health_to_target",
    "amount": {
        "min": 0,
        "max": 1
    },
    "operation": "add_multiplied_base"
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
* **`multiplier`**: ([[Range Object|[Version-6]-Range]]) multiplier for experience dropped by the target. Multiple multipliers will overwrite each-other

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
    * **`weight`**: ([[Modifiable Value Object|[Version-6]-Modifiable-Value]]) weight of the loot table. Defaults to 1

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
* **`remove`** (Boolean) use true to remove the immunity, useful for events

This example makes the target immune to the poison effect
```json
{
    "property": "effect_immunity",
    "effects": ["minecraft:poison"]
}
```

## mpr:damage_immunity
* **`damage_types`**: (Resource Location List) of damage types that the target will be immune to
* **`damage_type_tag`** (Resource Location) damage type tag that the target will be immune to
* **`remove`** (Boolean) use true to remove the immunity, useful for events

This example makes the target immune to explosions
```json
{
    "property": "damage_immunity",
    "damage_type_tag": "minecraft:is_explosion"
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

## mpr:nbt
* **`path`**: (String) path to the nbt tag, same as [/data command](https://minecraft.wiki/w/NBT_path) (e.g. `ForgeData.mpr.processed` will set `{ForgeData:{mpr:{processed:"value"}}}`).
* **`type`**: (String) type of the nbt tag. Valid values are "double", "integer", "boolean", "string"
* **`value`**: ([[Range Object|[Version-6]-Range]]) representing the min and max possible value of the nbt tag for "double" and "integer" types, 0 (false) or 1 (true) for "boolean" types
* **`string_value`**: (String) representing the value of the nbt tag for "string" type

This example makes sets the target absorption between 10 and 20
```json
{
    "property": "nbt",
    "path": "AbsorptionAmount",
    "type": "double",
    "value": {
        "min": 10,
        "max": 20
    }
}
```

To target nested NBT tags, use a dot to separate the tags. E.g., for the following NBT `{ForgeData:{anothermod:{somenbt:11b}}}`
```json
{
    "property": "nbt",
    "path": "ForgeData.anothermod.somenbt",
    "type": "double",
    "value": {
        "min": 10,
        "max": 20
    }
}
```

## mpr:raw_nbt
* **`nbt`**: (String) representing the raw nbt of the target. Will be applied to the target on spawn

This example makes the target have 20 absorption
```json
{
    "property": "raw_nbt",
    "nbt": "{AbsorptionAmount:20}"
}
```

## mpr:remove_attribute_modifiers
* **`attribute`**: (Resource location) id of the attribute to remove the modifiers from
* **`modifier_ids`**: (Resource Location list) ids of the modifiers to remove from the attribute

This example removes the "mprwiki:more_health_to_target" modifier from the max health attribute
```json
{
    "property": "remove_attribute_modifiers",
    "attribute": "minecraft:generic.max_health",
    "modifier_ids": ["mprwiki:more_health_to_target"]
}
```

## mpr:remove_potion_effects
* **`effects`**: (Resource Location list) ids of the potion effects to remove. If omitted or empty, all potion effects on the target will be removed

This example removes poison and wither from the target
```json
{
    "property": "remove_potion_effects",
    "effects": ["minecraft:poison", "minecraft:wither"]
}
```

This example removes all potion effects from the target
```json
{
    "property": "remove_potion_effects"
}
```

## mpr:equipment
* **`slot`**: (String) the equipment slot. Valid values are "head", "chest", "legs", "feet", "mainhand", "offhand"
* **`items`**: (Items List) that can be applied to the target on spawn
  * One Item
    * **`item`** (Resource Location) item id
    * **`weight`**: ([[Modifiable Value Object|[Version-6]-Modifiable-Value]]) weight of the item. Defaults to 1
    * **`functions`**: (Item functions list) to apply to this item if chosen
    * **`conditions`**: ([[Conditions|[Version-6]-Conditions]] list). Optional
* **`loot_tables`**: (Resource Location list with weight) to pick an item from if items is empty or no item from `items` can be applied
    * One Weighted Loot Table
        * **`loot_table`**: (Resource Location) of the loot table to apply to the target
        * **`weight`**: ([[Modifiable Value Object|[Version-6]-Modifiable-Value]]) weight of the loot table. Defaults to 1
* **`functions`**: (Item functions list) to apply to the chosen item, or, if there's no item and loot table to pick from, these functions will be applied to the currently equipped item. Optional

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

### Item functions
Item functions are functions that can be applied to an item, work similar to properties so have a similar structure
* **`function`**: (String) the function type, check below
* **`conditions`**: ([[Conditions|[Version-6]-Conditions]] list). Optional

Available item functions
* [Set Count](#mprset_count)
* [Set Drop Chance](#mprset_drop_chance)
* [Add Attribute Modifier](#mpradd_attribute_modifier)
* [Enchant](#mprenchant)

### mpr:set_count
* **`count`**: ([[Range Object|[Version-6]-Range]]) representing the amount of the item to set

This example makes the target get 5 Ender Eearls
```json
{
    "property": "equipment",
    "slot": "mainhand",
    "items": [
        {
            "item": "minecraft:ender_pearl",
            "functions": [
                {
                    "function": "set_count",
                    "count": 5
                }
            ]
        }
    ]
}
```

### mpr:set_drop_chance
* **`drop_chance`**: ([[Range Object|[Version-6]-Range]]) representing the chance of the item to drop. Please note that looting enchantment increases the drop chance by 1% per level

This example makes the target always drop ender pearls
```json
{
    "property": "equipment",
    "slot": "mainhand",
    "items": [
        {
            "item": "minecraft:ender_pearl",
            "functions": [
                {
                    "function": "set_drop_chance",
                    "drop_chance": 1
                }
            ]
        }
    ]
}
```

### mpr:set_component
Sets item data components to the item.
* Values are expressed in JSON using the same format as vanilla minecraft:set_components loot table function [Item Data Components](https://minecraft.wiki/w/Data_component_format#List_of_components)  
  Numeric values can be replaced with #range to generate random values with ([[Range Object|[Version-6]-Range]]).

This example makes the target equip an iron ingot that can be eaten and used as a pickaxe.
```json
{
  "property": "equipment",
  "slot": "offhand",
  "items": [
    {
      "item": "minecraft:iron_ingot",
      "functions": [
        {
          "function": "set_component",
          "components": {
            "minecraft:food": {
              "nutrition": {"#range": {"min": 2, "max": 6}},
              "saturation": {"#range": 0.5}
            },
            "minecraft:tool": {
              "rules": [
                {
                  "blocks": "#mineable/pickaxe",
                  "speed": 6,
                  "correct_for_drops": true
                }
              ]
            },
            "minecraft:max_damage": 453,
            "minecraft:damage": 0
          }
        },
        {
          "function": "set_drop_chance",
          "drop_chance": 2
        }
      ]
    }
  ]
}
```

### mpr:add_attribute_modifier
Same fields as [Attribute Modifier](#mprattribute_modifier), plus:
* **`slot`**: (String) slot group to apply the modifier to. If omitted, the modifier will be applied to the slot specified in the `slot` field of the `equipment` property. Valid values: "any", "mainhand", "offhand", "hand", "feet", "legs", "chest", "head", "armor", "body"

This example makes the target get a stick with 10 attack damage
```json
{
    "property": "equipment",
    "slot": "mainhand",
    "items": [
        {
            "item": "minecraft:stick",
            "functions": [
                {
                    "function": "add_attribute_modifier",
                    "attribute": "minecraft:generic.attack_damage",
                    "id": "mprwiki:bonus_attack_damage",
                    "operation": "add_value",
                    "amount": 10
                }
            ]
        }
    ]
}
```

### mpr:enchant
* **`type`**: (single|random|with_levels) the type of enchantment.

* "single" type
  * **`enchantment`**: (String) the enchantment id
  * **`lvl`**: ([[Range Object|[Version-6]-Range]]) the level of the enchantment. if omitted will get a random level between the minimum and maximum level of the enchantment.
* "random" type
  * **`enchantments`**: (String list) a list of enchantments to choose from. If omitted, a random enchantment out of all the possible ones for the item will be chosen
  * **`allow_curses`**: (Boolean) When false, curses will not be chosen. Defaults to true
  * **`allow_treasure`**: (Boolean) When false, treasure enchantments will not be chosen. Defaults to true
  * **`lvl`**: ([[Range Object|[Version-6]-Range]]) the level of the enchantment. if omitted will get a random level between the minimum and maximum level of the enchantment.
* "with_levels" type
  * **`allow_curses`**: (Boolean) When false, curses will not be chosen. Defaults to true
  * **`allow_treasure`**: (Boolean) When false, treasure enchantments will not be chosen. Defaults to true
  * **`lvl`**: ([[Range Object|[Version-6]-Range]]) enchants the items with this amount of levels, like an enchanting table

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
* **`volume`**: ([[Range Object|[Version-6]-Range]]) volume of the sound. Defaults to 1
* **`pitch`**: ([[Range Object|[Version-6]-Range]]) pitch of the sound. Defaults to 1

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

## mpr:fire
* **`seconds_on_fire`**: ([[Range Object|[Version-6]-Range]]) seconds the target should be set on fire for
* **`additive`**: (Boolean) if true, `seconds_on_fire` will accumulate each property apply. Defaults to false

This example makes the target on fire for 5 seconds
```json
{
    "property": "fire",
    "seconds_on_fire": 5
}
```

## mpr:freeze
* **`seconds_frozen`**: ([[Range Object|[Version-6]-Range]]) seconds the target should be frozen for
* **`additive`**: (Boolean) if true, `seconds_frozen` will accumulate each property apply. Defaults to false

This example makes the target frozen for 5 seconds (actually less due to how freeze works)
```json
{
    "property": "freeze",
    "seconds_frozen": 5
}
```

## mpr:heal
* **`amount`**: ([[Range Object|[Version-6]-Range]]) amount of healing for the target

This example makes the target heal 5 health
```json
{
    "property": "heal",
    "amount": 5
}
```

## mpr:event
Special Property, check [[Events|[Version-6]-Events]]

## mpr:presets
Special Property, check [[Presets|[Version-6]-Mobs-Presets]]

## enhancedai:change_data
Requires Enhanced AI 3.3.0+

Change a [Data Key](https://github.com/Insane96/EnhancedAI/wiki/%5BVersion-3%5D-Data-Keys) of the target.
* **`data`**: (Resource Location) The data key. Get them on the EAI wiki
* **`string_value`**: (String) The string value to set the data key to
* **`value`**: ([[Range Object|[Version-5]-Range]]) The value to set the data key to. 0 and 1 for false and true.

This example makes target emit a falling shockwave on fall
```json
[
    {
        "property": "enhancedai:change_data",
        "data": "enhancedai:falling_shockwave/damage_per_block",
        "value": 1
    },
    {
        "property": "enhancedai:change_data",
        "data": "enhancedai:falling_shockwave/horizontal_range_per_block",
        "value": 1
    },
    {
        "property": "enhancedai:change_data",
        "data": "enhancedai:falling_shockwave/vertical_range_per_block",
        "value": 0.5
    },
    {
        "property": "enhancedai:change_data",
        "data": "enhancedai:falling_shockwave/knockup_strength_ratio",
        "value": 0.2
    }
]
```