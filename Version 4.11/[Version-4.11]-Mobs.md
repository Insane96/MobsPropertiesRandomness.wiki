After installing the mod you'll be able to create a folder called `mobs_properties_randomness` in a data pack and add stuff there.  
This folder can contain two folders `presets` and `mobs`.
So the data pack structure should look something like `data/<namespace>/mobs_properties_randomness/presets` and `data/<namespace>/mobs_properties_randomness/mobs`.  
If you don't know how a Data Pack works: https://minecraft.wiki/wiki/Data_pack

Create a new .json file in the `mobs` folder with whatever name you want (names starting with an \_underscore and .comma will be ignored), and add the main key: the `target` key, used to determine which mob(s) will be affected by this JSON file.  
As value you must put a valid resource location (modid:mob_id) value. E.g. `minecraft:creeper` or `#minecraft:raiders`.

This should be the resulting json. This will target all creepers.
```json
{
    "target": "minecraft:creeper"
}
```
Or you can use [Entity Type Tags](https://minecraft.wiki/wiki/Tag#Entity_type_tags)
```json
{
    "target": "#minecraft:raiders"
}
```

### **If you want multiple properties to apply to a target (e.g. a Boss mob), use [[Presets|[Version-4.11]-Presets]].**

### These are the available keys for each "mob" file:
* **`target`**: (Resource Location) id of the mob or the entity tag
* **`conditions`**: ([[Conditions Object|[Version-4.11]-Conditions]])
* **`potion_effects`**: ([[Range Object|[Version-4.11]-Range]])
* **`attributes`**: ([[Attribute Objects|[Version-4.11]-Attribute]] list)
* **`equipment`**: ([[Equipment Object|[Version-4.11]-Equipment]])
* **`events`**: ([[Events Object|[Version-4.11]-Events]])
* **`custom_name`**: ([[Custom Name Object|[Version-4.11]-Custom-Name]])
* **`silent`**: ([[Modifiable Value Object|[Version-4.11]-Modifiable-Value]]) percentage chance (between 0 and 1) for target to be silent on spawn
* **`experience_multiplier`**: ([[Modifiable Value Object|[Version-4.11]-Modifiable-Value]]) multiplier for experience dropped by the target. Please note that multiple multipliers will overwrite each-other 
* **`loot_table`**: (Resource Location) of the loot table to apply to the target. Useful for presets
* **`effect_immunity`**: (Resource Location List) of effects that the target should be immune to
* **`set_nbt`**: ([[Nbt Objects|[Version-4.11]-NBT]] List)
* **`boss_bar`**: ([[Boss Bar Object|[Version-4.11]-Boss-Bar]]) (Presets only)
* **`team`**: (String) the scoreboard team where to add the target
* **`set_raw_nbt`**: (String) representing the raw nbt of the target. Will be applied to the target on spawn
* **`scale_pehkui`**: ([[Scale Pehkui Objects|[Version-4.11]-Scale-Pehkui]] list)
* **`priority`**: An integer value representing the order at which Mobs are applied. Higher priorities are applied first. Please note that before 4.7.1 the order is reversed, so lower priorities are applied first.
* **`presets`**: ([[Presets Object|[Version-4.11]-Presets]])

# Reload JSONs
Just reload data packs with `/reload`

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
