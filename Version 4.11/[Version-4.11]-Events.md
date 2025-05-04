You can execute stuff when certain actions happen by using the object `events`.

## Event
A generic event which all the events inherith from, contains the following common properties
* **`chance`**: ([[Modifiable Value Object|[Version-4.11]-Modifiable-Value]]) representing the percentage chance (between 0 and 1) for the event to trigger. If omitted the effect will always be applied.
* **`play_sound`**: (Object) Sound to play as the event triggers. Can be either a simple string with the resource location of the sound or an object as described below
    * **`sound`**: (Resource Location) the sound id
    * **`volume`**: (Number) the volume of the sound played. Defaults to 1
    * **`pitch`**: (Number) the pitch of the sound played. Defaults to 1
* **`function`**: (Resource Location) an mcfunction executed when the event triggers. The function is executed as the mob and at the mob's position (unless specified otherwise by specific events)
* **`scale_pehkui`**: ([[Scale Pehkui Objects|[Version-4.11]-Scale-Pehkui]] list) Scales applied when the event is triggered

## Events
* **`on_attack`**: (Object) Triggered when the mob attacks
    * OnHit Object
        * **`target`**: (String) This is also the executioner of the mcfunction
            * "this": targets the mob targeted by the json
            * "other": targets the attacked entity
        * **`direct_indirect`**: (Enum) "direct" or "indirect" for direct damage (basically melee damage) or indirect damage (e.g. projectiles). If omitted the damage type will be any
        * **`damage_type`**: (Damage Type or Tag) defining the damage type or tag at which the event can trigger (e.g. `minecraft:trident` or `#minecraft:is_projectile`)
        * **`damage_amount`**: ([[Range Object|[Version-4.11]-Range]]) defining the damage range at which the event should trigger (defaults to 0~Infinite)
        * **`potion_effects`**: ([[Range Object|[Version-4.11]-Range]]) potion effects to apply on event trigger
        * **`set_fire`**: ([[Range Object|[Version-4.11]-Range]]) set the target on fire for this amount of seconds
        * **`additive_fire`**: (boolean) if true, `set_fire` will accumulate each trigger
        * **`set_freeze`**: ([[Range Object|[Version-4.11]-Range]]) set the target to freeze for this amount of seconds
        * **`additive_freeze`**: (boolean) if true, `set_freeze` will accumulate each trigger
        * **`damage_modifier`**: ([[Modifiable Value Object|[Version-4.11]-Modifiable-Value]]) Modifier that applies to the damage dealt
        * **`damage_modifier_operation`**: (String) (allowed values: "add", "multiply") representing if the modifier should affect the damage additively or multiplicatively
* **`on_damaged`**: (Object) Triggered when the mob is attacked
    * Same as OnHit Object except for: 
        * **`target`**: (String) This is also the executioner of the mcfunction
            * "this": targets the mob targeted by the json
            * "other": targets the entity that attacked the mob (**if present**)
        * **`health_left`**: ([[Range Object|[Version-4.11]-Range]]) The effects will apply only if the mob has percentage health between min and max. PLEASE NOTE that you must specify both min and max, otherwise something like `"health_left": 0.9` means that the trigger will happen when the mob reaches exactly 90% health, which is almost impossible
* **`on_death`**: (Object) Triggered when the mob dies
    * OnDeath Object
        * **`damage_type`**: (String) if omitted the damage is applied with any damage type
            * "direct": effects will apply only if the damage source is direct (basically melee damage)
            * "indirect": effects will apply only if the damage source is indirect (e.g. projectiles)
        * **`target`**: (String) This is also the executioner of the mcfunction
            * "this": targets the mob targeted by the json
            * "other": targets the other entity
        * **`set_fire`**: ([[Range Object|[Version-4.11]-Range]]) set the target on fire for this amount of seconds. Only works for "other" target.
        * **`additive_fire`**: (boolean) if true, `set_fire` will accumulate each trigger
        * **`set_freeze`**: ([[Range Object|[Version-4.11]-Range]]) set the target to freeze for this amount of seconds. Only works for "other" target.
        * **`additive_freeze`**: (boolean) if true, `set_freeze` will accumulate each trigger
* **`on_tick`**: (Object) Triggered every second (or a custom time set in `update_speed`)
    * OnTick Object
        * **`update_speed`**: (Integer) Defaults to 20, every how many ticks is the event triggered

## Notes
* In case of `on_attack`, "target": "this" refers to the attacking mob while in `on_attacked`, "target": "this" refers to the attacked mob. Basically "this" always refer to the mob targeted by the json.  
* `health_left` always refers to the json mob and to the health left **after** the hit.


## Examples
This example makes Creeper get Speed V, Regeneration II and Resistance II for 10 secs after begin hit indirectly (e.g. from a projectile) and their health drops below 50%.
```json
{
    "target": "minecraft:creeper",
    "events": {
        "on_damaged": [
            {
                "target": "this",
                "damage_type": "indirect",
                "health_left": {
                    "min": 0,
                    "max": 0.5
                },
                "potion_effects": [
                    {
                        "id": "minecraft:speed",
                        "amplifier": 4,
                        "duration": 10
                    },
                    {
                        "id": "minecraft:regeneration",
                        "amplifier": 1,
                        "duration": 10
                    },
                    {
                        "id": "minecraft:resistance",
                        "amplifier": 1,
                        "duration": 10
                    }
                ]
            }
        ]
    }
}
```