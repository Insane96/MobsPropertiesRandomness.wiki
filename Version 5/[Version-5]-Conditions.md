Conditions can be applied to almost anything, from properties to events to condition modifier.

Each condition is an object, defining the condition type, and the relative options and if the check it's inverted.
* **`condition`**: (String) the condition type
* **`inverted`**: (Boolean) if true, the check is inverted
* ... any other condition options

```json
{
    "condition": "namespace:condition",
    "inverted": true,
    "condition_option": 25
}
```

Each integrated condition is in the `mpr` namespace which can be omitted when writing them  
`"condition": "chance"` is the same as `"condition": "mpr:chance"`

# Available conditions
All the keys are required unless default values are specified

* [Advancements](#mpradvancement)
* [Biomes](#mprbiome)
* [Block On](#mprblock_on)
* [Block In](#mprblock_in)
* [Chance](#mprchance)
* [Day Time](#mprday_time)
* [Deepness](#mprdeepness)
* [Difficulty](#mprdifficulty)
* [Dimensions](#mprdimension)
* [Distance From Spawn](#mprdistance_from_spawn)
* [Effect](#mpreffect)
* [Equipment](#mprequipment)
* [Game Stages](#mprgame_stage)
* [Hardcore](#mprhardcore)
* [Has Target](#mprhas_target)
* [Health](#mprhealth)
* [Is baby](#mpris_baby)
* [Light Level](#mprlight_level)
* [Mod Loaded](#mprmod_loaded)
* [Moon Phase](#mprmoon_phase)
* [NBT](#mprnbt)
* [Or](#mpror)
* [Score](#mprscore)
* [Season](#mprseason)
* [Spawn type](#mprspawn_type)
* [Structures](#mprstructure)
* [Tag](#mprtag)
* [Temperature](#mprtemperature)
* [Time Played](#mprtime_played)
* [Weather](#mprweather)
* [Enhanced AI Data](#enhancedaidata)

## mpr:or
Condition matches if at least one of the conditions is true

This examples gives the target the potion effect if is NOT a baby or has been spawned by a spawner
```json
{
    "property": "potion_effect",
    "effect": "minecraft:speed",
    "conditions": [
        {
            "condition": "or",
            "conditions": [
                {
                    "condition": "is_baby",
                    "inverted": true
                },
                {
                    "condition": "spawn_type",
                    "spawn_types": ["spawner"]
                }
            ]
        }
    ]
}
```

## mpr:chance
Condition matches with a 0~1 (0%~100%) chance.
* **`chance`**: ([[Modifiable Value Object|[Version-5]-Modifiable-Value]]) representing the percentage chance (between 0 and 1) to apply the condition

This examples gives the target the potion effect with 20% chance
```json
{
    "property": "potion_effect",
    "effect": "minecraft:speed",
    "conditions": [
        {
            "condition": "chance",
            "chance": 0.2
        }
    ]
}
```

## mpr:block_on
Condition matches if the target is on one of the `blocks` specified.
* **`blocks`**: (Resource Location list) of block IDs or block tags (prefixed with #)

This examples gives the target the potion effect if on stone
```json
{
    "property": "potion_effect",
    "effect": "minecraft:speed",
    "conditions": [
        {
            "condition": "block_on",
            "blocks": [ "minecraft:stone" ]
        }
    ]
}
```

## mpr:block_in
Condition matches if the target's bounding box is inside one of the `blocks` specified.
* **`blocks`**: (Resource Location list) of block IDs or block tags (prefixed with #)

This examples gives the target the potion effect if inside sand
```json
{
    "property": "potion_effect",
    "effect": "minecraft:speed",
    "conditions": [
        {
            "condition": "block_in",
            "blocks": [ "minecraft:sand" ]
        }
    ]
}
```

## mpr:is_baby
Condition matches if the mob is a baby

## mpr:spawn_type
Condition matches if the mob has been spawned with the specified spawn type(s)
* **`spawn_types`**: (String list) of spawn types. Valid values are: natural, chunk_generation, spawner, structure, breeding, mob_summoned, jockey, event, conversion, reinforcement, triggered, bucket, spawn_egg, command, dispenser, patrol.

This examples gives the target the potion effect if was spawned from a spawner or from a structure
```json
{
    "property": "potion_effect",
    "effect": "minecraft:speed",
    "conditions": [
        {
            "condition": "spawn_type",
            "spawn_types": ["spawner", "structure"]
        }
    ]
}
```

## mpr:moon_phase
Condition matches during the specified moon phase(s)
* **`phases`**: (String list) of phases. Valid values are: full_moon, waning_gibbous, last_quarter, waning_crescent, new_moon, waxing_crescent, first_quarter, waxing_gibbous

This examples gives the target the potion effect during a full moon
```json
{
    "property": "potion_effect",
    "effect": "minecraft:speed",
    "conditions": [
        {
            "condition": "moon_phase",
            "phases": ["full_moon"]
        }
    ]
}
```

## mpr:score
Condition matches if the score on the scoreboard of the target (or `player` if specificed) matches `value`
* **`objective`**: (String) Objective name
* **`value`**: ([[Range Object|[Version-5]-Range]]) min and max to match the score
* **`player`**: (String) player name (if using scoreboard for variables). If omitted the score will be checked on the target

This examples gives the target the potion effect if the "dummy" objective's score for the target is at least 10
```json
{
    "property": "potion_effect",
    "effect": "minecraft:speed",
    "conditions": [
        {
            "condition": "score",
            "objective": "dummy",
            "value": {
                "min": 10,
                "max": 99999999
            }
        }
    ]
}
```

## mpr:day_time
Condition matches during the specified day time range
* **`day_time`**: ([[Range Object|[Version-5]-Range]]) representing the min and max day time

This examples gives the target the potion effect during the day
```json
{
    "property": "potion_effect",
    "effect": "minecraft:speed",
    "conditions": [
        {
            "condition": "day_time",
            "day_time": {
                "min": 0,
                "max": 12000
            }
        }
    ]
}
```

## mpr:time_played
Condition matches if the target is near a player has the specified time played
* **`minutes_played`**: ([[Range Object|[Version-5]-Range]]) representing the min and max time played in minutes
* **`player`**: ("nearest"|"any") If nearest, the check is done for the nearest player. If any, the check is done for any player in a 128 blocks radius. Defaults to "nearest"

This examples gives the target the potion effect near a player who played at least 2 hours (and less than 20 years)
```json
{
    "property": "potion_effect",
    "effect": "minecraft:speed",
    "conditions": [
        {
            "condition": "time_played",
            "minutes_played": {
                "min": 120,
                "max": 9999999
            },
            "player": "nearest"
        }
    ]
}
```

## mpr:dimension
Condition matches if the target is in the specified dimension(s)
* **`dimensions`**: (Resource location list) of dimensions. Valid values are: overworld, the_nether, the_end

This examples gives the target the potion effect if in the overworld
```json
{
    "property": "potion_effect",
    "effect": "minecraft:speed",
    "conditions": [
        {
            "condition": "dimension",
            "dimensions": ["overworld"]
        }
    ]
}
```

## mpr:biome
Condition matches if the target is in the specified biome(s)
* **`biomes`**: (Resource location list) of biome IDs or biome tags (prefixed with #)

This examples gives the target the potion effect if in a forest
```json
{
    "property": "potion_effect",
    "effect": "minecraft:speed",
    "conditions": [
        {
            "condition": "biome",
            "biomes": ["minecraft:forest"]
        }
    ]
}
```

## mpr:structure
Condition matches if the target is in the specified structure(s)
* **`structures`**: (Resource location list) of structure IDs

This examples gives the target the potion effect if in a village
```json
{
    "property": "potion_effect",
    "effect": "minecraft:speed",
    "conditions": [
        {
            "condition": "structure",
            "structures": ["minecraft:village"]
        }
    ]
}
```

## mpr:deepness
Condition matches if the target is in the specified deepness range
* **`y`**: ([[Range Object|[Version-5]-Range]]) representing the min and max Y level
* **`sea_level_relative`**: (Boolean) if true, the `y` range is relative to the sea level

This examples gives the target the potion effect if above sea level
```json
{
    "property": "potion_effect",
    "effect": "minecraft:speed",
    "conditions": [
        {
            "condition": "deepness",
            "y": {
                "min": 0,
                "max": 999
            },
            "sea_level_relative": true
        }
    ]
}
```

## mpr:distance_from_spawn
Condition matches if the target is in the specified range from world spawn
* **`distance`**: ([[Range Object|[Version-5]-Range]]) representing the min and max distance from world spawn in blocks. Can be omitted

This examples gives the target the potion effect if at least 1000 blocks from world spawn
```json
{
    "property": "potion_effect",
    "effect": "minecraft:speed",
    "conditions": [
        {
            "condition": "distance_from_spawn",
            "distance": {
                "min": 1000,
                "max": 30000000
            }
        }
    ]
}
```

## mpr:advancement
Condition matches if the target is near a player with the specified advancement(s)
* **`advancements`**: (Resource location list) of advancements that must be completed by the player
* **`player`**: ("nearest"|"any") If nearest, the check is done for the nearest player. If any, the check is done for any player in a 128 blocks radius. Defaults to "nearest"

This examples gives the target the potion effect if near a player who has defeated the Ender Dragon and has made a beacon
```json
{
    "property": "potion_effect",
    "effect": "minecraft:speed",
    "conditions": [
        {
            "condition": "advancement",
            "advancements": ["minecraft:end/kill_dragon", "minecraft:nether/create_beacon"]
        }
    ]
}
```

## mpr:effect
Condition matches if the target has the specified effect and amplifier
* **`effect`**: (Resource location) id of the potion effect
* **`amplifier`**: ([[Range Object|[Version-5]-Range]]) representing the min and max levels that the potion effect must have. Remember that levels start from 0, so amplifier 0 is potion effect level I, amplifier 1 = potion level II, etc. Defaults to any amplifier

This examples gives the target the potion effect if it has the slowness effect at least III
```json
{
	"property": "potion_effect",
	"effect": "minecraft:speed",
	"conditions": [
		{
			"condition": "effect",
			"effect": "slowness",
			"amplifier": {
				"min": 2,
				"max": 255
			}
		}
	]
}
```

## mpr:difficulty
Condition matches if the current difficulty is in the specified difficulties
* **`difficulties`**: (String list) of difficulties. Valid values are: peaceful, easy, normal, hard

This examples gives the target the potion effect if the current difficulty is hard
```json
{
    "property": "potion_effect",
    "effect": "minecraft:speed",
    "conditions": [
        {
            "condition": "difficulty",
            "difficulties": ["hard"]
        }
    ]
}
```

## mpr:equipment
Condition matches if one of the specified items is in the specified slot
* **`slot`**: (String) the equipment slot. Valid values are "head", "chest", "legs", "feet", "mainhand", "offhand"
* **`items`**: (Item id, Item tag or list of item ids) that will be checked against the `slot`

This examples gives the target a diamond chestplate if spawns with a crossbow
```json
{
	"property": "equipment",
	"slot": "chest",
	"items": [
		{
			"item": "minecraft:diamond_chestplate"
		}
	],
	"conditions": [
		{
			"condition": "equipment",
			"slot": "mainhand",
			"items": "minecraft:crossbow"
		}
	]
}
```

This examples if spawns with any axe
```json
{
    "condition": "equipment",
    "slot": "mainhand",
    "items": "#minecraft:axes"
}
```

This examples if spawns with an iron sword or shovel. Lists don't support item tags
```json
{
    "condition": "equipment",
    "slot": "mainhand",
    "items": [
        "minecraft:iron_sword",
        "minecraft:iron_shovel"
    ]
}
```

## mpr:temperature
Condition matches if the target is in the specified biome temperature range
* **`temperature`**: ([[Range Object|[Version-5]-Range]]) representing the min and max temperature. A temperature above 0.15 means it can rain, otherwise it's snow. Temperatures are affected by height too. Vanilla temperatures go between -0.7 in peaks and 2 in deserts.

This examples gives the target the potion effect if in a biome where doesn't snow
```json
{
    "property": "potion_effect",
    "effect": "minecraft:speed",
    "conditions": [
        {
            "condition": "temperature",
            "temperature": {
                "min": 0.15,
                "max": 2
            }
        }
    ]
}
```

## mpr:has_target
Condition matches if the target has an attack target
* **`distance`**: ([[Range Object|[Version-5]-Range]]) representing the min and max distance from the target

## mpr:health
Condition matches if the target's percentage health is between min and max
* **`health`**: ([[Range Object|[Version-5]-Range]]) representing the min and max percentage health of the target (0~1)

## mpr:hardcore
Condition matches if the world is in Hardcore mode

## mpr:light_level
Condition matches if the target is in the specified light level range
* **`light_level`**: ([[Range Object|[Version-5]-Range]]) representing the min and max light level between 0 and 15
* **`type`**: ("sky", "block") The type of light level to check.

This examples gives the target the potion effect if in a dark area
```json
{
    "property": "potion_effect",
    "effect": "minecraft:speed",
    "conditions": [
        {
            "condition": "light_level",
            "light_level": {
                "min": 0,
                "max": 5
            }
        }
    ]
}
```

## mpr:weather
Condition matches if the current weather is in the specified weather type
* **`weather`**: (String) Valid values are: clear, rain, thunder

This examples gives the target the potion effect during a thunderstorm
```json
{
    "property": "potion_effect",
    "effect": "minecraft:speed",
    "conditions": [
        {
            "condition": "weather",
            "weather": "thunder"
        }
    ]
}
```

## mpr:tag
Condition matches if the target has all the tags listed. (From the `/tag` command)
* **`tags`**: (String list) of tag. All must match

This examples gives the target the potion effect if the mob has the 'tag1' and 'tag2' tags.
```json
{
    "property": "potion_effect",
    "effect": "minecraft:speed",
    "conditions": [
        {
            "condition": "tag",
            "tags": [ "tag1", "tag2" ]
        }
    ]
}
```

## mpr:nbt
Condition matches if the target has the specified NBT tag
* **`path`**: (String) path to the nbt tag, same as [/data command](https://minecraft.wiki/w/NBT_path) (e.g. `ForgeData.mpr.processed` will check `{ForgeData:{mpr:{processed:1b}}}`)
* **`type`**: (String) type of the nbt tag. Valid values are "double", "integer", "boolean", "string"
* **`value`**: ([[Range Object|[Version-5]-Range]]) representing the min and max possible value of the nbt tag for "double" and "integer" types, 0 (false) or 1 (true) for "boolean" types
* **`string_value`**: (String) representing the value of the nbt tag for "string" type

This example gives the target the potion effect if has absorption
```json
{
    "property": "potion_effect",
    "effect": "minecraft:speed",
    "conditions": [
        {
            "condition": "nbt",
            "path": "AbsorptionAmount",
            "type": "double",
            "value": {
                "min": 0,
                "max": 999999
            }
        }
    ]
}
```

This example gives the target the potion effect if has the NBT matches `{ForgeData:{custom_string:"weak"}}`
```json
{
    "property": "potion_effect",
    "effect": "minecraft:speed",
    "conditions": [
        {
            "condition": "nbt",
            "path": "ForgeData.custom_string",
            "type": "string",
            "string_value": "weak"
        }
    ]
}
```

## mpr:mod_loaded
Condition matches if the the specified mod is present
* **`mod_id`**: (String) the mod id 

This examples gives the target the potion effect if Atmospheric mod is present
```json
{
    "property": "potion_effect",
    "effect": "atmospheric:worsening",
    "conditions": [
        {
            "condition": "mod_loaded",
            "mod_id": "atmospheric"
        }
    ]
}
```

## mpr:season
Condition matches if the target's dimension's season matches one of the specified ones. Requires Serene Seasons mod
* **`seasons`**: (String list) of sub seasons (e.g. early_spring, mid_winter, late_summer)

This examples gives the target the potion effect if it's summer
```json
{
    "property": "potion_effect",
    "effect": "minecraft:speed",
    "conditions": [
        {
            "condition": "season",
            "seasons": ["early_summer", "mid_summer", "late_summer"]
        }
    ]
}
```

## mpr:game_stage
Condition matches if the player's is in the specified game stages. Requires GameStages mod
* **`game_stages`**: (String list) of game stages. All must match
* **`player_mode`**: ("nearest"|"any") If nearest, the check is done for the nearest player. If any, the check is done for any player in a 128 blocks radius. Defaults to "nearest"

This examples gives the target the potion effect if any player in a 128 blocks radius has the game stage "iron_age"
```json
{
    "property": "potion_effect",
    "effect": "minecraft:speed",
    "conditions": [
        {
            "condition": "game_stage",
            "game_stages": ["iron_age"],
            "player_mode": "any"
        }
    ]
}
```

## enhancedai:data
Requires Enhanced AI 3.3.0+
Check a Data Key of the target.
* **`data`**: (Resource Location) The data key. Get them on the EAI wiki
* **`string_value`**: (String) The string value to check the data key value
* **`value`**: ([[Range Object|[Version-5]-Range]]) The value to check the data key value. 0 and 1 for false and true.

This example makes target get the potion effect if the `falling_shockwave/knockup_strength_ratio` data key value is between 0 and 0.25
```json
{
    "property": "event",
    "event": "tick",
    "id": "enhancedai:test_tick_data_condition",
    "update_interval": 1,
    "apply_properties": [
        {
            "property": "potion_effect",
            "effect": "minecraft:speed",
            "duration": 1
        }
    ],
    "conditions": [
        {
            "condition": "enhancedai:data",
            "data": "enhancedai:falling_shockwave/knockup_strength_ratio",
            "value": {
                "min": 0,
                "max": 0.25
            }
        }
    ]
}
```