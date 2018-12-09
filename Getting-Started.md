After installing the mod you'll find a folder in the config folder called mobpropertiesrandomness. In here you'll find the config file and a folder called "json". In this folder you're going to put JSONs.

An empty JSON file should be structred like this

```json
{
}
```

In there you can add all the keys needed to make the mod work.

The first key NOT OPTIONAL is the "mob" key, used to determine which mob will be affected by this JSON file.
As value you must put a valid modid and mob_id value. E.g. `"minecraft:creeper"`

```json
{
	"mob": "modid:mob_id"
}
```
Now you can add other stuff, such as [Potion Effects](https://github.com/Insane-96/MobRandomness/wiki/potion_effects), [Attributes](https://github.com/Insane-96/MobRandomness/wiki/attributes), etc.