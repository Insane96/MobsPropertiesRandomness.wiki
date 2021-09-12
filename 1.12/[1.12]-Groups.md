With groups you can apply properties to multiple mobs without having to write tons of JSONs

### The folder
In the mod config folder there should be a `groups` folder, in there you'll put .jsons for groups

### Json Structure
It's pretty simple, the jsons have a name to set the group name and a list of mob IDs

* **name**: the group name
* **mobs**: a list of mob ids, the '*' can still be used for mod IDs

```json
{
    "name": "hostiles",
    "mobs": [
        "minecraft:zombie",
        "minecraft:skeleton",
        "minecraft:spider",
        "minecraft:creeper"
    ]
}
```

Then you can use the group name into a mob json

```json
{
    "group": "hostiles",
    "attributes": {
        "..."
    }
}
```