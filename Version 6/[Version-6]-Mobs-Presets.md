Mobs Presets are a special property that applies a list of preset properties to the target. Useful for creating e.g. bosses.

For the sake of this wiki, all the namespaces will use `mprwiki`.

Presets are placed in the `presets\mobs` folder (check [[Mobs|[Version-6]-Mobs]] on how to get started). The preset json is simply a list of properties.

```json
{
    "properties": [
        
    ]
}
```

You can apply presets to mobs with the presets property.
* **`apply_all`**: (Boolean) If true, all the presets are applied, not just a random one chosen via weight. Defaults to false
* **`presets`**: (Weighted list of presets) List of presets to apply

This example makes 5% of zombies that spawn like ghosts (only if on the surface during night time), or a really resistant zombies
`data/mprwiki/mobs_properties_randomness/presets/mobs/ghost_zombie.json`
```json
{
    "properties": [
        {
            "property": "effect",
            "effect": "minecraft:invisibility",
            "hide_particles": true
        },
        {
            "property": "effect",
            "effect": "minecraft:glowing",
            "hide_particles": true
        },
        {
            "property": "custom_name",
            "overrides": [ "Ghost" ]
        },
        {
            "property": "silent"
        }
    ]
}
```
`data/mprwiki/mobs_properties_randomness/presets/mobs/bulky_zombie.json`
```json
{
    "properties": [
        {
            "property": "effect",
            "effect": "minecraft:resistance",
            "hide_particles": true,
            "amplifier": 3
        },
        {
            "property": "custom_name",
            "prefix": [ "Bulky " ]
        }
    ]
}
```
`data/mprwiki/mobs_properties_randomness/mobs/zombies.json`
```json
{
    "target": "minecraft:zombie",
    "properties": [
        {
            "property": "presets",
            "presets": [
                {
                    "preset": "mprwiki:ghost_zombie",
                    "weight": 1,
                    "conditions": [
                        {
                            "condition": "day_time",
                            "day_time": {
                                "min": 12000,
                                "max": 24000
                            }
                        },
                        {
                            "condition": "light_level",
                            "light_level": {
                                "min": 10,
                                "max": 15
                            },
                            "type": "sky"
                        }
                    ]
                },
                {
                    "preset": "mprwiki:bulky_zombie",
                    "weight": 1
                }
            ],
            "conditions": [
                {
                    "condition": "chance",
                    "chance": 0.05
                }
            ]
        }
    ]
}
```