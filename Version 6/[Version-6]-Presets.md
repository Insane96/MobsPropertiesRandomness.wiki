Presets are a special json file that can be used to apply the same modifiers/conditions/item functions to multiple objects.

For the sake of this wiki, all the namespaces will use `mprwiki`.

These presets are placed in the `presets/modifiers`, `presets/conditions` and `presets/functions` folders. The preset json is simply a list of modifiers/conditions/functions.

For events there are event presets too, check [[Events|[Version-6]-Events#event-presets]].

`data/mprwiki/mobs_properties_randomness/presets/modifiers/difficulty_and_time_played.json`
```json
[
	{ 
        "modifier": "difficulty", 
        "operation": "multiply", 
        "easy": 0.75,
        "hard": 1.5
    },
	{
		"modifier": "time_played",
		"operation": "add",
		"amount_per_hours": 0.01,
		"hours": 1,
		"mode": "average"
	}
]
```

You can then simply call these presets in the relative objects with "preset" string. As you can see, I didn't have to copy-paste the same modifiers for both.

A preset reference can't have other fields (e.g. `inverted`, `target`), otherwise it fails to load. Put them in the preset's conditions/modifiers/functions instead.
```json
[
    {
        "property": "attribute_modifier",
        "attribute": "minecraft:generic.max_health",
        "id": "mprwiki:bonus_health",
        "amount": {
            "value": 1,
            "modifiers": [
                { "preset": "mprwiki:difficulty_and_time_played" }
            ]
        },
        "operation": "add_multiplied_base"
    },
    {
        "property": "attribute_modifier",
        "attribute": "minecraft:generic.movement_speed",
        "id": "mprwiki:movement_speed",
        "amount": {
            "value": 0.10,
            "modifiers": [
                { "preset": "mprwiki:difficulty_and_time_played" }
            ]
        },
        "operation": "add_multiplied_base"
    }
]
```