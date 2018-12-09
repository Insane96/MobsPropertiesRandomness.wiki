# What's a JSON file
[_Skip this if you're already a master of JSONs_](https://github.com/Insane-96/MobRandomness/wiki/Getting-Started#jsons-for-the-mod)

JSON is a language-independent data format. Used both from humans for it's readability and machines for easy parsing.
A JSON file consists of multiple key:value pairs wrote as `"key":"value"`. Values can be either a string, a number, an object, an array, a boolean or null.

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

# JSONs for the mod

After installing the mod you'll find a folder in the config folder called mobpropertiesrandomness. In here you'll find the config file (`mobspropertiesrandomness.config`) and a folder called "json". In this folder you're going to put JSONs.

Create a new .json file with whatever name you want, and add the most important key (NOT OPTIONAL): the "mob" key, used to determine which mob will be affected by this JSON file.
As value you must put a valid modid and mob_id value. E.g. `"minecraft:creeper"` or `"primitivemobs:festive_creeper"`.

```json
{
	"mob": "modid:mob_id"
}
```
Now you can add other stuff, such as [Potion Effects](https://github.com/Insane-96/MobRandomness/wiki/Potion-Effects), [Attributes](https://github.com/Insane-96/MobRandomness/wiki/Attributes), etc.