Before starting, I recommend learning about data packs first: https://minecraft.wiki/wiki/Data_pack (please note that some infos might be for newer versions)

After installing the mod you'll be able to create a folder called `mobs_properties_randomness` in the namespace under the data folder and add stuff there.  
This folder can contain two folders `presets` and `mobs`.
So the data pack structure should look something like `data/<namespace>/mobs_properties_randomness/presets` and `data/<namespace>/mobs_properties_randomness/mobs`.  

In this page, we'll talk about `mobs`. Create a new .json file in the `mobs` folder with whatever name you want (files starting with an \_underscore will be ignored), and add the main key: the `target` key, used to determine which mob(s) will be affected by this JSON file.  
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

After that you can add
* **`properties`**: List of [[properties|[Version-6]-Properties]]
* **`conditions`**: List of [[conditions|[Version-6]-Conditions]]
* **`priority`**: (Integer) the priority of the mob, lower priority mobs will be processed first, so higher priority mobs are applied later and can override them. Mobs with the same priority are always applied in the same order (sorted by file id)
* **`event_priority`**: (highest, high, normal, low, lowest): neoforge event priority. Setting to "lowest" might fix anything related to other mods changing mobs too soon. Defaults to "low". Uppercase values still work. You can use higher priorities to let other mods mess with the mob after MPR stuff's been applied.

```json
{
    "target": "minecraft:creeper",
    "properties": [
        
    ],
    "conditions": [
        
    ],
    "priority": 0,
    "event_priority": "lowest"
}
```

### **If you want multiple specific properties to apply to a target (e.g. a Boss mob), use [[Mobs Presets|[Version-6]-Mobs-Presets]].**

# Reload JSONs
Just reload data packs with `/reload`, no need to close and reopen the world or restart the game.

# [Example Data Pack](https://github.com/Insane96/MobsPropertiesRandomness/tree/1.21.1/src/main/resources/example_data_pack)