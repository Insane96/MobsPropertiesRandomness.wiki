Properties can be applied to mobs or with events.

For the sake of this wiki, all the examples' namespaces will use `mprwiki`.

Each property is an object, defining the property type, the relative options and a list of conditions if the property should be applied.
* **`property`**: (String) the property type
* **`conditions`**: (([[Conditions|[Version-6]-Conditions]]) list)
* **`target`**: (this|other) only meaningful inside an event's `apply_properties` (see [[Events|[Version-6]-Events]]). Overrides which entity (the event owner or its counterpart) this specific property is applied to, instead of the event's own `target`. Defaults to inheriting the event's `target`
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

* [Attribute Modifier](#attribute_modifier)
* [Boss Bar](#boss_bar)
* [Custom Name](#custom_name)
* [Damage](#damage)
* [Damage Immunity](#damage_immunity)
* [Despawn](#despawn)
* [Effect Immunity](#effect_immunity)
* [Equipment](#equipment)
  * [Set Count](#set_count)
  * [Set Drop Chance](#set_drop_chance)
  * [Set Component](#set_component)
  * [Add Attribute Modifier](#add_attribute_modifier)
  * [Enchant](#enchant)
  * [Armor Trim](#armor_trim)
* [Event](#event)
* [Experience Multiplier](#experience_multiplier)
* [Fire](#fire)
* [Freeze](#freeze)
* [Function](#function)
* [Heal](#heal)
* [Loot Table](#loot_table)
* [NBT](#nbt)
* [Play Sound](#play_sound)
* [Potion Effect](#potion_effect) 
* [Presets](#presets)
* [Raw NBT](#raw_nbt)
* [Remove Attribute Modifiers](#remove_attribute_modifiers)
* [Remove Potion Effects](#remove_potion_effects)
* [Silent](#silent)
* [Team](#team)
* [Wetness](#wetness)
* [Enhanced AI Change Data](#enhancedaichange_data)

## despawn
Useful if you want to prevent a mob from spawning or despawn it with an event

```json
{
    "property": "despawn"
}
```

## function
Runs an mcfunction as the `target` and at the `target` position
* **`function`**: (Resource Location) mcfunction executed 

This examples executes the data/mprwiki/function/spawn_particle.mcfunction
```json
{
    "property": "function",
    "function": "mprwiki:spawn_particle"
}
```

## damage
* **`amount`**: ([[Range Object|[Version-6]-Range]]) the amount of damage to apply
* **`damage_type`**: (Resource Location) the damage type for the damage. If omitted will be "minecraft:generic_kill"

This examples damages the target for 2 fall damage
```json
{
    "property": "damage",
    "amount": 2,
    "damage_type": "minecraft:fall"
}
```

## potion_effect
* **`effect`**: (Resource location) id of the potion effect
* **`amplifier`**: ([Stackable Object](#stackable-object)) representing the min and max possible levels that the potion effect can have. Defaults to 1
* **`duration`**: ([Stackable Object](#stackable-object)) representing the duration (in seconds) of the potion effect. Mostly used for mostly useful for events. Defaults to infinite duration
* **`ambient`**: (Boolean) If true particles will be like the ones from Beacons, partially transparent. Defaults to false
* **`show_particles`**: (Boolean) If false particles will be hidden. Defaults to true
* **`show_icon`**: (Boolean) If false the effect icon will be hidden from the HUD. Defaults to true

### Stackable Object
* **`value`**: ([[Range Object|[Version-6]-Range]])
* **`stack`**: (Boolean) If true the value will be summed to the current one (e.g. 10 seconds left + 5 seconds = 15 seconds). Stacking on an infinite effect keeps it infinite. Defaults to false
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
    "show_particles": false
}
```

## attribute_modifier
* **`attribute`**: (Resource location) id of the attribute, [here's the ones available in vanilla minecraft](https://minecraft.wiki/w/Attribute).
* **`id`**: (Resource location) Custom id of the modifier
* **`amount`**: ([[Range Object|[Version-6]-Range]]) representing the min and max possible modifier value of the attribute
* **`operation`**: The modifier attribute as vanilla minecraft defines. Valid values are "add_value", "add_multiplied_base", "add_multiplied_total"

When applied to `minecraft:generic.max_health`, the mob keeps its health percentage (e.g. a mob at full health stays at full health, a mob at half health stays at half health). This also applies when the property is applied by events. Mobs whose max health isn't changed keep their health (e.g. the `Health` set by `/summon` or spawners).

This example gives to the target between +0% and +100% more health
```json
{
    "property": "attribute_modifier",
    "attribute": "minecraft:generic.max_health",
    "id": "mprwiki:more_health_to_target",
    "amount": {
        "min": 0,
        "max": 1
    },
    "operation": "add_multiplied_base"
}
```

## custom_name
* **`overrides`**: (String list) of custom names to apply to the mob. Optional
* **`prefixes`**: (String list) of prefixes to prepend to the mob's name. Works with `override`. Optional
* **`suffixes`**: (String list) of suffixes to append to the mob's name. Works with `override`. Optional

At least one of `overrides`, `prefixes` or `suffixes` must be specified, otherwise the property will fail to load.

This example gives to the target the name "Creature" with the prefixes "Cool" or "Epic" (so "Cool Creature" or "Epic Creature")
```json
{
    "property": "custom_name",
    "overrides": "Creature",
    "prefixes": ["Cool", "Epic"]
}
```

## silent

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

## experience_multiplier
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

## loot_table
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

## effect_immunity
* **`effects`**: (Resource Location List) of effects that the target should be immune to
* **`remove`** (Boolean) use true to remove the immunity, useful for events

This example makes the target immune to the poison effect
```json
{
    "property": "effect_immunity",
    "effects": ["minecraft:poison"]
}
```

## damage_immunity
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

## team
* **`team`**: (String) the scoreboard team where to add the target

This example makes the target join the team "red"
```json
{
    "property": "team",
    "team": "red"
}
```

## nbt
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

## raw_nbt
* **`nbt`**: (String) representing the raw nbt of the target. Will be applied to the target on spawn. Required

This example makes the target have 20 absorption
```json
{
    "property": "raw_nbt",
    "nbt": "{AbsorptionAmount:20}"
}
```

## remove_attribute_modifiers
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

## remove_potion_effects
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

## equipment
* **`slot`**: (String) the equipment slot. Valid values are "head", "chest", "legs", "feet", "mainhand", "offhand"
* **`items`**: (Items List) that can be applied to the target on spawn
  * One Item
    * **`item`** (Resource Location) item id
    * **`weight`**: ([[Modifiable Value Object|[Version-6]-Modifiable-Value]]) weight of the item. Items with a weight of 0 or less are never picked. Defaults to 1
    * **`functions`**: (Item functions list) to apply to this item if chosen
    * **`conditions`**: ([[Conditions|[Version-6]-Conditions]] list). Optional
* **`loot_tables`**: (Resource Location list with weight) to pick an item from if items is empty or no item from `items` can be applied
    * One Weighted Loot Table
        * **`loot_table`**: (Resource Location) of the loot table to apply to the target
        * **`weight`**: ([[Modifiable Value Object|[Version-6]-Modifiable-Value]]) weight of the loot table. Defaults to 1
* **`functions`**: (Item functions list) to apply to the chosen item, or, if there's no item and loot table to pick from, these functions will be applied to the currently equipped item. Optional

Use `minecraft:air` as item to clear the slot. If an item is emptied by its functions (e.g. `set_count` to 0), the currently equipped item is kept instead.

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
* [Set Count](#set_count)
* [Set Drop Chance](#set_drop_chance)
* [Set Component](#set_component)
* [Add Attribute Modifier](#add_attribute_modifier)
* [Enchant](#enchant)
* [Armor Trim](#armor_trim)

Item functions can also reference a function preset with `{"preset": "namespace:path"}`, check [[Presets|[Version-6]-Presets]]

### set_count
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

### set_drop_chance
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

### set_component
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

### add_attribute_modifier
Same fields as [Attribute Modifier](#attribute_modifier), plus:
* **`slots`**: (String) slot group to apply the modifier to. If omitted, the modifier will be applied to the slot specified in the `slot` field of the `equipment` property. Valid values: "any", "mainhand", "offhand", "hand", "feet", "legs", "chest", "head", "armor", "body" (uppercase values still work)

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

### enchant
* **`type`**: (single|random|with_levels) the type of enchantment.
* **`allow_incompatible`**: (Boolean) When true, the enchantment(s) will be applied even if incompatible with the ones already on the item (or stored in an enchanted book). Defaults to false. Works with all types below.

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
  * **`lvl`**: ([[Range Object|[Version-6]-Range]]) enchants the items with this amount of levels, like an enchanting table. Required
  * Curses and treasure enchantments (if disabled) are excluded before picking the enchantments, so they don't reduce the amount of enchantments obtained

### armor_trim
Added in 6.2.1.0. Applies an armor trim to the item. Only works on trimmable armor (items in the `minecraft:trimmable_armor` tag), on any other item it does nothing.
* **`materials`**: (String list) trim materials to choose from. If omitted or empty, a random one out of all the registered trim materials (including data pack and mod ones) will be chosen. Optional
* **`patterns`**: (String list) trim patterns to choose from. If omitted or empty, a random one out of all the registered trim patterns (including data pack and mod ones) will be chosen. Optional
* **`show_in_tooltip`**: (Boolean) When false, the trim is hidden from the item tooltip. Defaults to true

This example makes the target get an iron chestplate with a diamond or emerald trim and a random pattern
```json
{
    "property": "equipment",
    "slot": "chest",
    "items": [
        {
            "item": "minecraft:iron_chestplate",
            "functions": [
                {
                    "function": "armor_trim",
                    "materials": ["minecraft:diamond", "minecraft:emerald"]
                }
            ]
        }
    ]
}
```

## boss_bar
* **`color`**: (String) The color of the boss bar.
* **`type`**: (String) The style of boss bar.
* **`darken_screen`**: (Boolean) If true, the boss bar will darken the screen (like vanilla Wither Boss). Defaults to false
* **`range`**: (Integer) The range from the mob at which the boss bar will be visible. Defaults to 48

Refer to https://minecraft.wiki/w/Commands/bossbar#Syntax for colors, and styles.

The boss bar persists when the mob is unloaded and loaded again (e.g. chunk unload, server restart, dimension change).

This example makes the target have a yellow boss bar with the notched_10 style
```json
{
    "property": "boss_bar",
    "color": "yellow",
    "type": "notched_10"
}
```

## play_sound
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

## fire
* **`seconds_on_fire`**: ([[Range Object|[Version-6]-Range]]) seconds the target should be set on fire for
* **`additive`**: (Boolean) if true, `seconds_on_fire` will accumulate each property apply. Defaults to false

This example makes the target on fire for 5 seconds
```json
{
    "property": "fire",
    "seconds_on_fire": 5
}
```

## freeze
* **`seconds_frozen`**: ([[Range Object|[Version-6]-Range]]) seconds the target should be frozen for
* **`additive`**: (Boolean) if true, `seconds_frozen` will accumulate each property apply. Defaults to false

This example makes the target frozen for 5 seconds (actually less due to how freeze works)
```json
{
    "property": "freeze",
    "seconds_frozen": 5
}
```

## wetness
Added in 6.2.2.0. Makes the target wet, see the [`wet` condition](https://github.com/Insane96/MobsPropertiesRandomness/wiki/%5BVersion-6%5D-Conditions#wet). Being wet does nothing on its own, but other mods and data packs can use it (e.g. in Insane's Survival Overhaul it puts out fire)
* **`seconds_wet`**: ([[Range Object|[Version-6]-Range]]) seconds the target should be wet for. 0 dries the target. Defaults to the duration in InsaneLib's config
* **`additive`**: (Boolean) if true, `seconds_wet` will accumulate each property apply. Defaults to false

This example makes the target wet for 10 seconds
```json
{
    "property": "wetness",
    "seconds_wet": 10
}
```

## heal
* **`amount`**: ([[Range Object|[Version-6]-Range]]) amount of healing for the target

This example makes the target heal 5 health
```json
{
    "property": "heal",
    "amount": 5
}
```

## event
Special Property, check [[Events|[Version-6]-Events]]

## presets
Special Property, check [[Mobs Presets|[Version-6]-Mobs-Presets]]. Can also be used inside other properties (e.g. in events' `apply_properties`)

## enhancedai:change_data
Requires Enhanced AI 3.3.0+

Change a [Data Key](https://github.com/Insane96/EnhancedAI/wiki/%5BVersion-3%5D-Data-Keys) of the target.
* **`data`**: (Resource Location) The data key. Get them on the EAI wiki
* **`string_value`**: (String) The string value to set the data key to
* **`value`**: ([[Range Object|[Version-6]-Range]]) The value to set the data key to. 0 and 1 for false and true.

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