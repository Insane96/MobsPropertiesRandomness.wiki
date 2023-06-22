After installing the mod you'll be able to create a folder called `mobs_properties_randomness` in a data pack and add stuff there.  
This folder can contain two folders `presets` and `mobs`.
So the data pack structure should look something like `data/<namespace>/mobs_properties_randomness/presets` and `data/<namespace>/mobs_properties_randomness/mobs`.  
If you don't know how a Data Pack works: https://minecraft.fandom.com/wiki/Data_pack

Create a new .json file in the `mobs` folder with whatever name you want (names starting with an \_underscore and .comma will be ignored), and add the main key: the `target` key, used to determine which mob(s) will be affected by this JSON file.  
As value you must put a valid resource location (modid:mob_id) value. E.g. `minecraft:creeper` or `#minecraft:raiders`.

This should be the resulting json. This will target all creepers.
```json
{
    "target": "minecraft:creeper"
}
```
Or you can use [Entity Type Tags](https://minecraft.fandom.com/wiki/Tag#Entity_type_tags)
```json
{
    "target": "#minecraft:raiders"
}
```

### These are the available keys for each "mob" file:
* **`target`**: (Resource Location) id of the mob or the entity tag
* **`conditions`**: ([Conditions Object](https://github.com/Insane96/MobsPropertiesRandomness/wiki/[Version-4.4]-Conditions))
* **`potion_effects`**: ([Potion Effect Objects](https://github.com/Insane96/MobsPropertiesRandomness/wiki/[Version-4.4]-Potion-Effects) list)
* **`attributes`**: ([Attribute Objects](https://github.com/Insane96/MobsPropertiesRandomness/wiki/[Version-4.4]-Attributes) list)
* **`equipment`**: ([Equipment Object](https://github.com/Insane96/MobsPropertiesRandomness/wiki/[Version-4.4]-Equipment))
* **`events`**: ([Events Object](https://github.com/Insane96/MobsPropertiesRandomness/wiki/[Version-4.4]-Events))
<!-- TODO Move to page -->
* **`custom_name`**: [Custom Name Object](https://github.com/Insane96/MobsPropertiesRandomness/wiki/[Version-4.4]-Custom-Name)
    * **`chance`**: ([Modifiable Value Object](https://github.com/Insane96/MobsPropertiesRandomness/wiki/[Version-4.4]-Modifiable-Value)) percentage chance (between 0 and 1) for mob to get a name from the list on spawn
    * **`overrides`**: (String list) of custom names to apply to the mob.
    * **`prefixes`**: (String list) of prefixes to prepend to the mob's name. Works with `override`.
    * **`suffixes`**: (String list) of suffixes to append to the mob's name. Works with `override`.
* **`silent`**: ([Modifiable Value Object](https://github.com/Insane96/MobsPropertiesRandomness/wiki/[Version-4.4]-Modifiable-Value)) percentage chance (between 0 and 1) for mob to be silent on spawn
* **`experience_multiplier`**: ([Modifiable Value Object](https://github.com/Insane96/MobsPropertiesRandomness/wiki/[Version-4.4]-Modifiable-Value)) multiplier for experience dropped by the mob 
* **`loot_table`**: (Resource Location) of the loot table to apply to the mob. Useful for presets
* **`set_nbt`**: ([Nbt Objects](https://github.com/Insane96/MobsPropertiesRandomness/wiki/[Version-4.4]-NBT) List)
* **`set_raw_nbt`**: (String) representing the raw nbt of the mob. Will be applied to the mob on spawn
<!-- TODO Move to page -->
* **`scale_pehkui`**: (ScalePehkui objects list) 
    * A single ScalePehkui object
        * **`scale`**: ([Range Object](https://github.com/Insane96/MobsPropertiesRandomness/wiki/[Version-4.4]-Range)) for the scale amount
        * **`scale_types`**: (Resource Locations list) containing the scale types to change. All the scale types in the list will have the same scale
* **`priority`**: An integer value representing the order at which Mobs are applied. Higher priorities are applied first.
<!-- TODO Move to page -->
* **`presets`**: ([Presets Object](https://github.com/Insane96/MobsPropertiesRandomness/wiki/[Version-4.4]-Presets))
    * **`mode`**: How will the preset behave with the other properties in the file.  
    "exclusive": when the preset is chosen the other properties will not apply. This is the default behaviour  
    "before": the preset properties are applied before the mob properties. Note that equipment from mob properties will only apply with "override" set to true  
    "after": the preset properties are applied after the mob properties. Note that equipment from the preset will only apply with "override" set to true
    * **`chance`**: [Modifiable Value Object](https://github.com/Insane96/MobsPropertiesRandomness/wiki/[Version-4.4]-Modifiable-Value) percentage chance (between 0 and 1) for mob to get a preset applied
    * **`list`**: a [Weighted Presets](https://github.com/Insane96/MobsPropertiesRandomness/wiki/[Version-4.4]-Presets#Weighted-Preset) list
* **`creeper`**: [Creeper Object](https://github.com/Insane96/MobsPropertiesRandomness/wiki/[Version-4.4]-Creeper)
* **`ghast`**: [Ghast Object](https://github.com/Insane96/MobsPropertiesRandomness/wiki/[Version-4.4]-Ghast)
* **`phantom`**: [Phantom Object](https://github.com/Insane96/MobsPropertiesRandomness/wiki/[Version-4.4]-Phantom)

# Reload JSONs
Just reload data packs with `/reload`

# Logs and errors
If the json seems to not work then check the `MobsPropertiesRandomness.log` file in the `logs` folder for any error. The errors are printed each time you `/reload`

# JSON is a nutshell
Brief explanation:  
JSON is a language-independent data format. Used both from humans for it's readability and machines for easy parsing.
A JSON file consists of multiple key:value pairs wrote as `"key":"value"`. Values can be either a string, a number, an object, an array or a boolean.

A sample JSON file should be structred like this

```json
{
    "key": "value",
    "object": {
         "key_in_object": "value"
    },
    "array": [
         12.5,
         69.6
    ],
    "object_array": [
        {
            "key_in_object_in_array": true
        },
        {
            "key_in_object_in_array": false
        }
    ]
}
```
