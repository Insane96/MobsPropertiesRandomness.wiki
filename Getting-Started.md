Scroll down for a brief explanation of what are JSONs
# JSONs for the mod

After installing the mod you'll find a folder in the config folder called MobsPropertiesRandomness. In here you'll find the config file (`MobsPropertiesRandomness.cfg`) and a folder called "json" (if the folder doesn't exist, create it). In this folder you're going to put JSONs.

Create a new .json file with whatever name you want (names starting with \_ will be ignored), and add the most important key (NOT OPTIONAL): the "mob_id" key, used to determine which mob will be affected by this JSON file. You can even use an asterisk to target all the mobs of a single mod.
As value you must put a valid modid and mob_id value. E.g. `"minecraft:creeper"` or `"primitivemobs:festive_creeper"`.

```json
{
	"mob_id": "modid:mob_id"
}
```
Or, if you want to target every mob of a mod (or minecraft)
```json
{
    "mob_id": "modid:*"
}
```
Or you can use [Groups](https://github.com/Insane-96/MobRandomness/wiki/Groups)
```json
{
    "group": "hostiles"
}
```
Now you can add other stuff, such as [Potion Effects](https://github.com/Insane-96/MobRandomness/wiki/Potion-Effects), [Attributes](https://github.com/Insane-96/MobRandomness/wiki/Attributes), etc.

# Reload JSONs
You can reload JSONs directly from in-game by running the command `/mpr:reloadjson`

# What's a JSON file

JSON is a language-independent data format. Used both from humans for it's readability and machines for easy parsing.
A JSON file consists of multiple key:value pairs wrote as `"key":"value"`. Values can be either a string, a number, an object, an array, a boolean or null (don't use this).

A sample JSON file should be structred like this

```json
{
    "key":"value",
    "object": {
         "key_in_object": "value"
    },
    "array": [
         "value1"
         "value2"
    ],
    "object_array": [
        {
            "key_in_object_in_array": 62.5
        },
        {
            "key_in_object_in_array": false
        }
    ]
}
```
