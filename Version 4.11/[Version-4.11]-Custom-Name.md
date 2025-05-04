## Custom Name
* **`chance`**: ([[Modifiable Value Object|[Version-4.11]-Modifiable-Value]]) percentage chance (between 0 and 1) for mob to get a name from the lists on spawn
* **`overrides`**: (String list) of custom names to apply to the mob.
* **`prefixes`**: (String list) of prefixes to prepend to the mob's name. Works with `override`.
* **`suffixes`**: (String list) of suffixes to append to the mob's name. Works with `override`.

## Example
Makes a Phantom spawn as really big with the "Super Phantom" name
```json
{
    "target": "Phantom",
    "set_nbt": [
        {
            "nbt_tag": "Size",
            "type": "integer",
            "value": 10
        }
    ]
    "custom_name": {
        "prefixes": [
            "Super "
        ]
    }
}
```